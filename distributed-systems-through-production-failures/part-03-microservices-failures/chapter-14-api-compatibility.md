# Chapter 14 — A New API Version Broke Existing Consumers

*Distributed Systems Through Production Failures · Part 3 — Microservices Failures*  
**Bhawani Shanker**

At 06:12, the payments team receives an unusually polite message from a merchant.

“Thank you for sending the file early. Could you also send the other 9,800 payments?”

The overnight export contains exactly 200 lines. The merchant normally receives about 10,000. The job dashboard shows a green check mark. The API dashboard shows a single successful request. The last row in the file looks perfectly ordinary.

The support engineer asks the exporter team why the job stopped after one page. Their answer is precise. “The API told us we had reached the end.”

The API team opens the response. The next-page cursor is right there.

This fictional incident concerns a versioned payments API and three of its consumers. The payloads, timings and control totals are illustrative. The two labs reproduce a silent compatibility failure and build a release check that catches it.

## 1. One provider, three release calendars

The marketplace exposes a payments feed. A finance team runs a nightly exporter. The merchant portal loads a page at a time. A third-party accounting package imports the same records into a local reconciliation tool.

```mermaid
flowchart TD
    F[Finance exporter] --> V1[Payments v1]
    A[Partner accounting client] --> V1
    M[Merchant portal] --> V2[Payments v2]
    V1 --> S[Shared page service]
    V2 --> S
    S --> L[(Payment ledger)]
    F --> O[Daily settlement file]
```

The exporter receives fixes every few weeks. The web portal can deploy several times a day. Partners distribute desktop software to customers who schedule upgrades themselves. The provider team can deploy a new API in minutes, but it cannot upgrade all the software that relies on it.

In v1 each page contains a list of settled payments and an optional field named `next_cursor`. An absent field means that this is the last page. A nonempty cursor is opaque. The client passes it back unchanged to continue the same export snapshot.

```json
{
  "payments": [
    {"id": "P-201", "amount_minor": 75000, "currency": "INR"}
  ],
  "next_cursor": "s7-p2"
}
```

Version 2 groups pagination metadata under a dedicated object. It uses the same monetary representation. A terminal page carries a null continuation value.

```json
{
  "payments": [
    {"id": "P-201", "amount_minor": 75000, "currency": "INR"}
  ],
  "page": {"next": "s7-p2"}
}
```

The new format is reasonable for new consumers. The provider introduces a shared response serializer to avoid maintaining two copies of its mapping logic. During a refactor, both route handlers start using the v2 pagination envelope.

The exporter ignores unknown fields, as its integration guide recommends. Its deserializer maps the absent v1 cursor to the normal end-of-feed condition. The release changes the meaning of a response that the old client can still parse.

**For this consumer, a successful API call means that a complete export can be assembled. Valid JSON is only the first step.**

## 2. Follow the missing pages

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 01:10 | Shared serializer reaches production | Verify both routes return 200 for a test merchant |
| 02:00 | Nightly exporter requests the first page for each account | Jobs finish unusually early |
| 02:15 | Scheduler publishes completed files | Delivery monitor confirms file availability |
| 05:45 | A partner reports a single page in its accounting client | Capture the requested version and client release |
| 06:12 | Merchant identifies 9,800 missing rows | Pause downstream ingestion of the affected files |
| 06:20 | Operations compares file counts with ledger snapshot totals | Separate complete one-page exports from truncated exports |
| 06:27 | Provider restores the v1 response adapter | Verify a multi-page traversal with the deployed exporter |
| 06:50 | Finance publishes a corrected revision for the reporting window | Confirm each recipient’s replacement or adjustment procedure |

The payment processor and the ledger continued to accept payments. The fault affected reporting. A merchant who sees only a fraction of its settled purchases may still delay fulfilment or initiate unnecessary support cases. The team tells recipients that a file may be incomplete and asks them to retain the original revision for reconciliation.

### The clue inside an apparently successful job

```text
job=J-778 version=v1 snapshot=S7 page_size=200
http_status=200 decoded_rows=200 has_next=false
pages_read=1 rows_emitted=200 file_status=published
duration_ms=481 previous_run_duration_ms=18421
```

A drop in duration usually looks like a performance improvement. Here the job took less time because it did less work. The previous release emitted a request for each page. For a fixed snapshot with 10,000 records and a full page size of 200, that is 50 successful calls. The missing 49 requests never reached the provider.

A page containing exactly 200 records is a useful clue. It is insufficient proof. A merchant with exactly 200 payments legitimately finishes on a full page. The recovery team requires a control total from outside the pagination path.

## 3. Reproduce the consumer’s decision

The on-call engineer obtains a redacted recording of the v1 response from a controlled account and runs it through the released exporter. At the same time, the provider team tests its latest SDK against the same bytes. Both clients parse the list of payments. They make different decisions about what to do next.

```mermaid
sequenceDiagram
    participant E as Released exporter
    participant P as Payments v1
    participant S as Shared serializer
    participant F as File store
    E->>P: Request snapshot S7
    P->>S: Encode 200 rows and continuation
    S-->>P: New page envelope
    P-->>E: HTTP 200 with page.next
    Note over E: next_cursor absent means finished
    E->>F: Publish 200 rows
    Note over P: No second request arrives
```

### Step 1 — Establish the effective contract

Record the method, route, query string, negotiated media type, relevant headers, client build and gateway route. Capture only approved synthetic or redacted examples. Confirm what actually left the gateway. A provider-side object dump can look correct before gateway transformations, response caching or field filtering.

In this incident the path is `/v1/payments`. The request carries neither a version override nor a new media type. Both old and new responses contain the same first 200 IDs. The v1 client has never read `page.next`.

### Step 2 — Find the smallest differentiating fixture

With a page size of two, one payment exercises the final-page path. Two payments still fit on a single page. The first fixture that forces the consumer to read a continuation contains three payments.

| Fixture | Correct requests | Calls after the regression | Observable result |
|---|---:|---:|---|
| Empty snapshot | 1 | 1 | Empty export |
| One payment | 1 | 1 | Correct |
| Two payments | 1 | 1 | Correct |
| Three payments | 2 | 1 | Third payment missing |
| Five payments | 3 | 1 | Last three payments missing |

The provider’s original smoke test used one payment. Its response schema described `next_cursor` as optional and allowed unknown fields. That schema accepted the defective payload. Requiring a cursor on every page would break valid terminal pages. The missing assertion is conditional on the provider’s state.

### Step 3 — Eliminate other causes

The team compares the ledger snapshot used by the exporter with the independent processing manifest. They verify the business date, timezone, currency, tenant and inclusion rules. A new cutoff policy could also reduce the count. A missing entitlement could legitimately hide records. A moving dataset could make live counts diverge from a frozen export.

They then query the page service directly in the reproduction environment. It returns a nonempty continuation. The defect sits between the service result and the v1 wire response. The commit that merged the response adapters becomes a strong candidate. Reversing that mapping restores the third payment in the minimal fixture.

## 4. Decide which files require repair

The incident affects recipients differently. A client that rejects unknown fields might have stopped before writing anything. A permissive client may have already loaded 200 rows. Another client using v2 may be entirely healthy. Reissuing the same file to everyone could create fresh duplicates.

| Recipient state | Safe starting action |
|---|---|
| File generated but still held internally | Replace the unpublished output after validation |
| Recipient downloaded but has not imported | Withdraw the old revision by agreement and supply a corrected replacement |
| Recipient imported the first page | Establish a replace or adjustment procedure using stable payment IDs |
| Import status unknown | Contact the integration owner and hold automatic redelivery |
| v2 client completed all pages | Verify the control totals and avoid unnecessary replay |

### Rebuild from the original snapshot

The exporter records an immutable snapshot reference for every reporting window. The repair job uses that reference, the original filters and the corrected v1 adapter. Using the current ledger would mix late settlements and reversals into an older reporting period. A new file could then disagree with both the original and the recipient’s accounting policy.

Suppose snapshot S7 contains 10,000 payments totalling ₹8,400,000. The truncated file contains 200 payments totalling ₹165,000. If those 200 records match the snapshot exactly and there are no duplicates or unexpected records, the outstanding difference is 9,800 payments totalling ₹8,235,000.

The arithmetic identifies a control difference. To approve a repair, compare each payment ID and its relevant fields. Two opposite amount errors can cancel in a sum. Group controls by currency. Include negative adjustments under the same sign convention as the source.

### Publish a revision that recipients can identify

The finance team assigns a new revision to the same reporting window. The manifest records the old and new checksums, the source snapshot, the superseded revision, the output row count and per-currency totals. The delivery system tracks acknowledgements by recipient and revision.

If the recipient can atomically replace a reporting period, a full corrected file may be simplest. If it can append only, deliver a reviewed difference and resolve any changed or unexpected rows explicitly. A second complete file sent into an append-only importer would duplicate its original 200 rows.

## 5. Define compatibility by what consumers do

A contract can break at three distinct layers. A generated client may no longer compile against a changed method signature. Existing binaries may reject an incompatible wire format. Even a client that compiles and decodes successfully can produce an incorrect business result.

| Proposed change | Example failure | Required test |
|---|---|---|
| Optional response field added | Strict decoder rejects unknown properties | Deserialize using deployed client builds |
| New response enum member | A switch treats an unknown status as success | Exercise an unfamiliar status through the business decision |
| Missing amount defaults to zero | A reporting system records a zero-value payment | Test absence, null and an explicit zero separately |
| Integer minor units become decimal major units | A parser accepts a number at the wrong scale | Compare actual monetary value and currency |
| Default ordering changes | A cursor based on the earlier order skips records | Traverse a snapshot with equal timestamps and several pages |
| HTTP 200 becomes 202 | A client presents a pending request as complete | Verify the resulting state visible to a user |

Additive changes are easiest to adopt when consumers tolerate extra fields. A field that moves, disappears or changes meaning deserves a distinct migration plan. Security-sensitive clients should have a deliberate policy for unknown values. Mapping an unfamiliar approval state to “approved” is a dangerous default.

### Keep version-specific adapters at the edge

```mermaid
flowchart TD
    C[Consumer request] --> R{Explicit API version}
    R -->|v1| A1[Legacy request adapter]
    R -->|v2| A2[New request adapter]
    A1 --> S[Shared snapshot reader]
    A2 --> S
    S --> P[Rows and continuation]
    P --> V1[v1 encoder for v1 calls]
    P --> V2[v2 encoder for v2 calls]
    V1 --> E[Released exporter]
    V2 --> W[Current web portal]
```

The shared service owns the stable domain meaning of a page. Version-specific code owns its representation. A request carries its selected version all the way to the encoder. In the actual implementation the service returns one domain page to the caller’s adapter. It does not broadcast rows to both clients.

Opaque continuation tokens also have a lifetime and a scope. A rolling upgrade may generate a cursor on one instance and consume it on another. Either version must be able to honor the outstanding token under the agreed contract, or the consumer needs an explicit restart procedure from the same snapshot. Bind continuation to the correct tenant and query. Recheck authorization on every page.

### Test both sides of the exchange

A consumer-driven contract describes an interaction the consumer expects. In the exporter test, the provider state is “snapshot S7 has three rows and a page size of two.” The consumer test exercises the real client against a controlled response and verifies that it issues a second request with the received token. Provider verification creates that state and checks the provider’s response against the published interaction.

A successful interaction test does not prove that following ten cursors returns the right set of IDs. Add a stateful traversal test against a controlled provider. A schema check, an interaction test and an end-to-end reconciliation test answer different questions.

```mermaid
flowchart TD
    A[Released consumer builds] --> B[Publish expected interactions]
    B --> C[Verify candidate provider]
    D[Versioned API schemas] --> E[Compare structure]
    C --> F[Traverse known multi-page snapshot]
    E --> F
    F --> G{IDs and amounts match?}
    G -->|No| H[Block release and inspect mismatch]
    G -->|Yes| I[Canary with consumer outcome checks]
```

## 6. Plan the migration before deprecating v1

The API team inventories consumer owners and captures usage by supported version and release family. It tests the current provider and the candidate against the versions that still make real requests. A test suite that regenerates every client from the latest definition can miss the oldest customer integration.

The first rollout restores v1 in full and adds monitoring for pages requested per nonempty export. The next rollout enables v2 for a test merchant whose export spans multiple pages. The comparison runs against a frozen dataset and writes only to a test destination. A second production delivery would defeat the point of a shadow comparison.

The provider keeps v1 until owners have a documented migration path, release dates and an agreed retirement policy. The HTTP `Deprecation` response field can advertise that a resource is deprecated. The `Sunset` field signals when it is expected to become unavailable. Neither reaches an operator who never inspects response headers. Publish a migration guide, contact owners and monitor adoption.

Keeping two versions costs engineering time. Every supported adapter needs fixes and tests. Removing a version too soon transfers that cost to merchants who discover the break only when they close their books.

## 7. Hands-on lab A — A valid response loses three payments

Save the block as `page_contract.py` and run `python3 page_contract.py`. The provider and consumer exchange JSON in memory. The strings used as cursors are deliberately simple. Only the provider interprets them.

```python
import json

snapshot = [
    {"id": f"P-{i}", "amount_minor": 100 * i, "currency": "INR"}
    for i in range(1, 6)
]

def provide(version, cursor, broken):
    start = 0 if cursor is None else int(cursor[1:])
    rows = snapshot[start:start + 2]
    token = f"c{start + 2}" if start + 2 < len(snapshot) else None
    body = {"payments": rows}
    if version == 2 or broken:
        body["page"] = {"next": token}
    elif token is not None:
        body["next_cursor"] = token
    return 200, json.dumps(body)

def export(version, broken):
    cursor = None
    seen = set()
    result = []
    calls = 0
    while True:
        status, raw = provide(version, cursor, broken)
        assert status == 200
        calls += 1
        body = json.loads(raw)
        result.extend(body["payments"])
        if version == 1:
            cursor = body.get("next_cursor")
        else:
            cursor = body["page"]["next"]
        if cursor is None:
            return calls, result
        if cursor in seen:
            raise ValueError("continuation cycle")
        seen.add(cursor)

for version in (1, 2):
    for broken in (False, True):
        calls, rows = export(version, broken)
        print(version, broken, calls, [row["id"] for row in rows])
        if version == 1 and broken:
            assert calls == 1 and rows == snapshot[:2]
        else:
            assert calls == 3 and rows == snapshot
print("PASS")
```

### Read the release matrix

The defective provider still serves the v2 consumer successfully. It also passes the HTTP assertion on every request. The failing combination is the released v1 consumer with the candidate provider. The test deliberately proves that the defect is reproducible. In a release pipeline, require every supported combination to satisfy the complete-snapshot assertion.

Reduce the fixture to two rows and adjust the expected calls. The old client now looks healthy with either provider. This is why a canary containing only small merchants can run for days without exposing the regression.

## 8. Hands-on lab B — Reject a balanced but incorrect file

This independent Python 3 exercise gives a reviewer two files with identical row counts and identical sums. One contains the wrong payment ID. A second case introduces the same payment twice. The control function refuses to construct an index until duplicate IDs are accounted for.

```python
from collections import Counter

expected = [("P-1", "INR", 400), ("P-2", "INR", 400), ("P-3", "INR", 900)]

def review(rows):
    ids = Counter(row[0] for row in rows)
    duplicate = {key for key, count in ids.items() if count > 1}
    if duplicate:
        return {"duplicates": duplicate}
    original = {key: (ccy, amount) for key, ccy, amount in expected}
    actual = {key: (ccy, amount) for key, ccy, amount in rows}
    return {
        "missing": original.keys() - actual.keys(),
        "extra": actual.keys() - original.keys(),
        "changed": {k for k in original.keys() & actual.keys()
                    if original[k] != actual[k]},
    }

wrong_id = [expected[0], ("P-9", "INR", 400), expected[2]]
duplicate = [expected[0], expected[0], expected[2]]
for rows in (expected, wrong_id, duplicate):
    assert len(rows) == 3 and sum(row[2] for row in rows) == 1700
    print(review(rows))
assert not any(review(expected).values())
assert review(wrong_id)["missing"] == {"P-2"}
assert review(wrong_id)["extra"] == {"P-9"}
assert review(duplicate)["duplicates"] == {"P-1"}
print("PASS")
```

This example assumes globally unique payment IDs within one snapshot. An export with several lines per payment needs a composite identity, such as merchant, payment and ledger-line ID. A duplicate test using only payment ID would reject legitimate accounting entries.

### Try three variations

1. **Break continuation without changing the field name.** Have the provider repeat the first nonempty cursor. Verify that the exporter detects a cycle and marks the output incomplete before publication.
2. **Change a monetary unit.** Keep all IDs and change one amount from 400 minor units to 4. Confirm that the control reports a changed payment. Decide whether a decoder should reject the response before reconciliation.
3. **Test a rolling upgrade.** Modify the first exercise to use the old provider for the first call and the candidate for subsequent calls. Then reverse the order. Check every supported caller against both sequences.

## 9. Five interview questions and model answers

### 1. Every API request succeeded. How would you demonstrate a compatibility failure?

I would replay a known multi-page snapshot through the deployed client and compare its emitted IDs with independent expected records. I would capture what the client used as its stopping condition. A correct first response can still terminate the workflow early.

### 2. Does adding a response field always preserve compatibility?

It depends on the supported consumers. Some reject unknown fields. Others parse them successfully but treat an unfamiliar status as a business decision. I would test the actual released decoders and decisions, and explicitly document how consumers should handle extensions.

### 3. Would making the cursor mandatory have prevented the incident?

That would also invalidate correct terminal pages under the v1 contract. I would retain the original terminal representation and exercise a provider state where another page must exist. The continuation obligation depends on the dataset.

### 4. How would you repair a file that the recipient already imported?

First establish its revision and the rows the recipient applied. Compare those rows with the original frozen source. Agree on atomic replacement or an ID-based adjustment, publish a versioned correction and verify the recipient’s resulting ledger.

### 5. What would you require before retiring v1?

I would identify owners and active client versions, publish the migration and retirement schedule, verify compatibility during the overlap and account for infrequent jobs that might miss a short observation window. I would make an explicit decision about any remaining unsupported clients.

## 10. Closing the incident

The merchant receives a corrected revision and confirms the complete period. The release pipeline gains a three-payment fixture. The smallest new test consumes almost no compute and forces an interaction the team’s larger schema suite never exercised.

The support engineer keeps the original question in the post-incident review. “Could you also send the other 9,800 payments?” It measures the interface from the recipient’s side.

**Next chapter — Services Could No Longer Discover Each Other.** An API can satisfy every contract in the test suite and still be unreachable by name.

## Technical references

- [Google AIP-180 — Backwards compatibility](https://google.aip.dev/180)
- [Pact — Consumer interactions and provider verification](https://docs.pact.io/getting_started/how_pact_works)
- [OpenAPI Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)
- [RFC 9745 — The Deprecation HTTP Response Header Field](https://www.rfc-editor.org/rfc/rfc9745.html)
- [RFC 8594 — The Sunset HTTP Header Field](https://www.rfc-editor.org/rfc/rfc8594.html)
