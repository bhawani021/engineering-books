# Chapter 37 — A DNS Misconfiguration Made the Platform Unreachable

*Distributed Systems Through Production Failures · Part 8 — Networking and Configuration Failures*  
**Bhawani Shanker**

At 09:02 the DNS operator restores the missing payment record. The authoritative servers agree. The application is healthy. A fresh checkout from the office succeeds.

At 09:04 a merchant reports that none of its terminals can connect. A mobile user standing beside one of those terminals completes a purchase over a cellular network.

“Has the DNS change propagated yet?”

The team draws a timeline for each resolver. The lines end at different times because the resolvers learned different answers at different moments. One is holding a perfectly fresh copy of a mistake.

This fictional incident uses reserved example names and documentation addresses. All times and traffic figures are illustrative. The local lab models positive and negative cache entries. It needs no external DNS service.

## 1. The record that disappeared

A marketplace exposes its payment API at `pay.shop.example.`. Merchant terminals use corporate recursive resolvers. Mobile clients usually use the resolver selected by their network or application. A regional load balancer accepts connections to the public API.

The platform uses a DNS deployment pipeline. Its desired state comes from a generated list of application routes. A cleanup change removes a deprecated entry for a test merchant. A filter in the generator also drops the production payment name. The deployment engine treats the generated inventory as complete and deletes the omitted record.

```mermaid
flowchart TD
    T[Merchant terminals] --> C[Corporate resolver]
    M[Mobile clients] --> R[Mobile resolver]
    C --> A[Authoritative DNS for shop.example]
    R --> A
    G[Route generator] --> P[DNS deployment pipeline]
    P --> A
    T -->|After resolution| L[Public load balancer]
    M -->|After resolution| L
    L --> S[Payment API]
```

The production name originally had one IPv4 address record. There were no other records or descendants at that name. Once it was removed, an authoritative query returned NXDOMAIN, indicating that the queried name did not exist. The parent zone and the rest of its records remained available.

That detail matters. If an IPv6 record had remained at the name, an IPv4 lookup could instead have returned a successful DNS response with no matching address data. The scope of negative caching would then differ.

### The two lifetimes in this incident

| Data | Configured value | What it controls in this example |
|---|---:|---|
| Payment A record TTL | 60 seconds | How long a positive response may normally remain cached |
| Zone SOA record TTL | 600 seconds | One input to the negative caching lifetime |
| SOA MINIMUM field | 300 seconds | The other input to the negative caching lifetime |

The Start of Authority record, commonly called the SOA, carries administrative information about the zone. Under the negative caching rules used here, the initial negative TTL is the smaller of the SOA record’s TTL and its MINIMUM field. A resolver receiving the authoritative denial can therefore cache it for 300 seconds.

A one-minute positive TTL offered no one-minute recovery guarantee after deletion. The outage changed the type of answer being cached.

## 2. Rebuild the incident from four resolver histories

### Incident timeline

| Time (UTC) | Event | Evidence |
|---|---|---|
| 08:59:50 | Resolver Blue refreshes the working A record | Positive entry valid until 09:00:50 |
| 09:00:00 | Deployment removes the name from the authoritative zone | Change set contains an unexpected deletion |
| 09:00:05 | Resolver Red requests the missing name | NXDOMAIN stored until 09:05:05 |
| 09:00:50 | Blue’s old address expires and a client triggers a refresh | NXDOMAIN stored until 09:05:50 |
| 09:01:59 | Resolver Gold receives a negative answer | NXDOMAIN stored until 09:06:59 |
| 09:02:00 | Operations restores the name on all authoritative servers | Controlled checks return the original address |
| 09:02:01 | Resolver Green makes its first query | Green immediately receives a working address |
| 09:06:59 | Gold’s negative entry reaches expiry | A subsequent query can retrieve the restored address |

These times assume a straightforward cache that honors the advertised TTL, with no intermediate cache, overrides, prefetching or stale-answer extensions. An expired entry becomes eligible for refreshing. It need not be queried at the instant of expiry.

### A five-minute failure after a two-minute deletion

Gold first asks about the name one second before the record returns. At restoration, it has 299 seconds of negative caching left. Red, which first failed almost two minutes earlier, recovers sooner.

The help desk sees clusters of complaints by employer and internet provider. Thousands of terminals can share a resolver. One cached denial therefore affects many users. The number of negative responses observed by the authoritative servers can be small compared with the number of customer requests affected.

```mermaid
sequenceDiagram
    participant T as Terminal
    participant R as Resolver Gold
    participant A as Authoritative server
    T->>R: Ask for payment address at 09:01:59
    R->>A: Query missing name
    A-->>R: NXDOMAIN valid for 300 seconds
    R-->>T: Name missing
    Note over A: Record restored at 09:02:00
    T->>R: Retry at 09:04
    R-->>T: Cached negative answer
    T->>R: Retry at 09:07
    R->>A: Refresh expired entry
    A-->>R: Valid address
    R-->>T: Address available
```

### What the payment dashboards miss

The application’s successful HTTP response rate stays near its usual level. Requests that fail before finding an address never reach the gateway and never enter the denominator. The ingress request rate falls from 3,000 to 1,100 per second while the merchant applications continue recording attempted checkouts.

The decrease of 1,900 requests per second is a warning signal. It cannot be multiplied by an average order value to estimate lost revenue. The missing traffic includes retries and status reads. The finance team compares unique checkout intents with later completed orders and records which customers returned after resolution recovered.

Long-lived connections further complicate the measurement. A terminal with an established connection can continue processing requests without a new lookup. A newly restarted terminal in the same store can fail immediately.

## 3. Determine what each client actually asked

### Step 1 — Collect a minimal failed transaction

Ask for the exact application hostname, query type, timestamp, network context and resolver path. An operating system’s network settings may differ from those used by a browser, VPN or application with a built-in encrypted resolver.

```text
09:04:00 UTC  site=merchant-27  operation=order-71
host=pay.shop.example.  type=A  result=NXDOMAIN
resolver=corporate-gold  connect_started=false
09:04:00 UTC  site=mobile-control  operation=test-88
host=pay.shop.example.  type=A  result=NOERROR
address=192.0.2.80  tls=ok  application=ok
```

The final dot in a fully qualified name makes the intended name explicit. A short name can be expanded by local search rules. A client might be asking for a private variant that looks similar in application logs. Compare the actual question section of the response with the name the service expects.

### Step 2 — Classify the reply before editing records

| Observed result | What it can mean | Next observation |
|---|---|---|
| NXDOMAIN | The queried name was reported absent | Check the denial’s source, authority section and remaining lifetime |
| NOERROR with no requested data | The name may exist without that record type | Examine CNAMEs, the authority section and the other address family |
| SERVFAIL | The resolver could not complete processing | Check delegation, upstream health and validation diagnostics |
| Timeout | No response arrived before the client deadline | Check resolver reachability, transport and packet handling |
| Unexpected address | A cached, split-view or incorrect positive answer | Compare expected routing policy and authoritative records |
| Expected address followed by TLS failure | Resolution succeeded for this request | Verify endpoint identity and the certificate path from Chapter 36 |

A SERVFAIL response does not establish that a name has been deleted. A timeout does not establish that a certificate expired. The incident lead assigns separate investigators when different client groups have genuinely different failures.

### Step 3 — Compare authoritative and recursive answers

The examples use `dig` and documentation addresses. Substitute only the approved resolvers and authoritative servers for a zone you operate. The first command inspects an authoritative response without requesting recursion. The second observes the recursive path serving the impacted client.

```bash
dig @192.0.2.53 pay.shop.example. A +norecurse +noall +comments +answer +authority
dig @192.0.2.54 pay.shop.example. A +noall +comments +answer +authority
dig @192.0.2.54 pay.shop.example. AAAA +noall +comments +answer +authority
dig @192.0.2.53 shop.example. SOA +norecurse +noall +comments +answer
```

Check that the server queried is actually authoritative for the relevant view and that the response carries the appropriate authoritative-answer flag. Compare every relevant authoritative endpoint. A correct response from a single server does not rule out a second server still returning the old zone.

For the recursive path, keep the response status and authority section. A terse tool that prints only addresses turns several distinct failure modes into a blank line. A successful exit from a DNS utility can also mean that a DNS reply arrived, even if the reply reports an absent name.

At 09:04:00, Gold returns an SOA in the authority section with 179 seconds remaining. Its initial negative answer arrived at 09:01:59. The elapsed time is 121 seconds. The arithmetic matches the measured behavior. A second sample later should show a lower remaining lifetime under the simple cache model.

### Step 4 — Check names, aliases and views separately

An application hostname may point through several aliases. A healthy first alias can lead to a deleted target. Each link in the chain can carry its own TTL. Follow the chain to the final address and identify exactly which name was denied.

A private zone can serve an internal address while the public zone serves a public endpoint. An office-only check can survey the wrong zone entirely. Use explicit vantage points for private, public and partner paths. Where DNS responses intentionally vary by region, compare each result against its own expected policy.

The team confirms that the authoritative zone is now correct in all required views. The remaining customer cohorts are receiving cached denials whose timestamps fit the deletion window. Another record edit would introduce a second change without invalidating those cached entries.

## 4. Recover the name without making the outage longer

### Freeze conflicting automation

Pause the faulty publication job and capture the generated inventory, change set and prior authoritative state. Confirm whether another controller manages the same record. A manual repair that is deleted on the next reconciliation cycle will produce a second wave of negative answers.

Restore the last approved address mapping through the responsible change system. Check the hostname, record type, value, routing policy and intended TTL. A rollback to an obsolete load balancer can replace a clear DNS error with a more confusing certificate or routing failure.

```mermaid
flowchart TD
    F[Client reports unknown host] --> A{Authoritative record correct?}
    A -->|No| R[Restore approved zone state]
    R --> V[Verify all authoritative views]
    A -->|Yes| V
    V --> C{Affected resolver still negative?}
    C -->|Yes| T[Track remaining negative lifetime]
    C -->|No| P[Test application resolution and connection]
    T --> P
    P --> E[Verify checkout completion by network]
```

### Manage the remaining caches

For a corporate resolver under the organization’s control, an authorized administrator can use its supported targeted cache invalidation procedure after verifying the source is correct. Clearing everything on every resolver could generate a large burst of misses for unrelated domains.

External recursive resolvers belong to their operators. The application owner cannot globally purge their caches by editing a zone. Communicate the observed recovery window and keep measuring real customer paths. If a resolver continues serving an unexpected answer beyond the observed lifetime, inspect local forwarding, application caches, provider policy and whether any authoritative server still produces the bad answer.

Lowering the positive TTL on the restored record helps only clients that receive the new answer. Lowering the negative TTL after Gold cached its denial cannot retroactively change Gold’s stored expiry.

### Avoid a second outage during the recovery wave

A large merchant network may share one resolver. When the negative entry expires, many terminals can reconnect, complete TLS handshakes and retry pending orders almost together. The platform reserves connection capacity and applies bounded retry delays with jitter.

The app checks the original order identity before resubmitting a payment. A failed DNS lookup on the latest attempt establishes that this connection did not reach the gateway. It says nothing about a prior request that might have reached the processor on an existing connection.

### Consider a fallback endpoint carefully

A supported secondary hostname can help only when the application already knows how to use it and the alternate route satisfies certificate, authentication, cookie, network allowlist and operational requirements. An emergency address sent in a support message cannot safely substitute for a configured payment endpoint.

The team retains the primary identity and waits for the verified caches to expire. Merchant operations receives updates by affected network, the last observed remaining lifetime and the results of controlled checkout tests. The incident stays open while meaningful customer groups remain unable to resolve the name.

## 5. Redesign DNS changes around customer impact

### Protect the generated inventory

The cleanup pipeline compared the new desired state only with the current zone and faithfully applied the difference. The missing check was an independent list of names that must exist. If both the desired state and the protected-name list are generated by the same faulty filter, the safeguard can fail with the release.

The platform introduces a separately maintained contract for critical hostnames, required record families and approved destinations. It also requires an explicit retirement plan for deleting a protected name. An empty output from a failed route generator stops publication.

```mermaid
flowchart TD
    R[Application route inventory] --> D[Proposed DNS change set]
    P[Independent critical-name contract] --> C{Allowed change?}
    D --> C
    C -->|No| H[Hold and review deletions]
    C -->|Yes| A[Publish controlled change]
    A --> V[Verify authoritative views]
    V --> E[Probe recursive paths and checkout]
    E --> M[Compare attempts with gateway arrivals]
```

### Plan a positive address migration

Suppose the current address has a 3,600-second TTL. The team wants a 60-second TTL for a migration at 15:00. Publishing the shorter TTL at 14:59 leaves some resolvers holding the older hour-long answer well into the migration.

A safer sequence is to lower the TTL far enough in advance for prior entries to age out, verify the new duration, provision both destinations, change the mapping and keep the old destination available through the transition. Include connection reuse, local caching and any documented stale-serving behavior in the retirement plan.

The old and new endpoints must both serve the intended identity and compatible application state while clients overlap. A DNS rollback is another caching transition. Some clients will continue using the new address until their cached values expire.

### Choose the trade-off deliberately

| Design choice | Benefit | Cost or boundary |
|---|---|---|
| Short positive TTL | Faster ordinary address changes | More cache misses and stronger dependence on DNS availability |
| Longer positive TTL | Better cache efficiency during stable operation | Longer overlap when destinations move |
| Shorter negative caching window | Quicker recovery after accidental absence | More repeated queries for missing names |
| Resolver stale-answer support | Can preserve reachability during certain upstream failures | Can retain older data beyond ordinary TTL under configured conditions |
| Separate internal and public views | Different routing for different clients | More paths to test and more potential for false confidence |

Stale-answer support is an explicit resolver behavior for particular circumstances. It does not provide a reliable fallback from a fresh authoritative denial. The incident team checks the actual resolver policies rather than assuming that all public caches honor exactly the same boundaries.

## 6. Hands-on lab A — Watch the last affected resolver recover

Save the following program as `negative_cache.py` and run `python3 negative_cache.py`. Time zero is 09:00:00. The name is absent for the interval from second 0 up to, but excluding, second 120. Positive entries last 60 seconds. A negative entry lasts 300 seconds.

The model covers a single name and one record type. Each resolver has an independent cache. There is no prefetch, upstream forwarding, client-side caching or stale serving.

```python
from dataclasses import dataclass

ADDRESS = "192.0.2.80"
MISSING = "NXDOMAIN"
NEGATIVE_TTL = min(600, 300)

@dataclass
class Resolver:
    value: str = ""
    expires: int = -100000
    upstream_calls: int = 0

    def ask(self, second):
        if second >= self.expires:
            self.upstream_calls += 1
            if 0 <= second < 120:
                self.value = MISSING
                self.expires = second + NEGATIVE_TTL
            else:
                self.value = ADDRESS
                self.expires = second + 60
        return self.value, self.expires - second

blue, red, gold, green = [Resolver() for _ in range(4)]
assert blue.ask(-10) == (ADDRESS, 60)
assert red.ask(5) == (MISSING, 300)
assert blue.ask(49) == (ADDRESS, 1)
assert blue.ask(50) == (MISSING, 300)
assert gold.ask(119) == (MISSING, 300)
assert green.ask(121) == (ADDRESS, 60)

for name, resolver in [("Red", red), ("Blue", blue),
                       ("Gold", gold), ("Green", green)]:
    print(name, resolver.ask(240))

assert gold.ask(240) == (MISSING, 179)
assert gold.upstream_calls == 1
assert red.ask(304) == (MISSING, 1)
assert red.ask(305) == (ADDRESS, 60)
assert blue.ask(350) == (ADDRESS, 60)
assert gold.ask(418) == (MISSING, 1)
assert gold.ask(419) == (ADDRESS, 60)
assert gold.upstream_calls == 2
print("PASS")
```

### Read the sample at 09:04

| Resolver | Cached answer at second 240 | Remaining seconds |
|---|---|---:|
| Red | NXDOMAIN | 65 |
| Blue | NXDOMAIN | 110 |
| Gold | NXDOMAIN | 179 |
| Green | 192.0.2.80 | 60 |

Green’s first entry expired at second 181. No client asked again until second 240, so its displayed 60 seconds come from a fresh lookup. Expiry and refresh are separate events in this model.

Gold responds to repeated client requests at second 240 without another upstream query. A user repeatedly tapping Retry can generate many errors at the terminal while authoritative query counters remain still.

### Try three variations

1. Set the negative lifetime to 30 seconds and recalculate the expected expiry checks. A resolver can refresh while the name is still absent and cache another negative answer. Estimate how many such queries a busy resolver will issue.
2. Replace the deletion with an incorrect positive address cached for 60 seconds. Compare the last recovery time with the deleted-name case. Monitor which wrong destination receives the requests.
3. Add a client that remembers a failure for 90 seconds after each lookup. If it last receives a denial at second 418, determine when it can next consult Gold. Compare the customer’s recovery time with the resolver’s recovery time.

## 7. Hands-on lab B — Review a proposed DNS change

Work with two offline zone inventories. The exercise requires no DNS publication. A platform team proposes the following change during a migration.

| Name | Current | Proposed |
|---|---|---|
| `pay.shop.example.` | A, 192.0.2.80, TTL 3600 | A, 192.0.2.81, TTL 60 |
| `status.shop.example.` | A, 192.0.2.82, TTL 300 | Omitted |
| `api.shop.example.` | CNAME, pay.shop.example., TTL 900 | Unchanged |
| `legacy.shop.example.` | A, 192.0.2.83, TTL 300 | Omitted |

First, identify all deletions. Determine whether each has an owner and a retirement approval. The status endpoint remains part of the customer recovery workflow. Removing it during the payment migration could leave support without a way to resolve uncertain orders. The legacy endpoint can be retired only after confirming the dependency inventory and observed use.

Next, evaluate the address change. A resolver that learned the old address one second before publication can keep it for another 3,599 seconds under the basic model. The unchanged CNAME can still point to a target whose address is independently cached. Verify the target on both the direct and alias paths.

Finally, write the release conditions. Require proof that the old and new destinations can serve both supported names, that the original duration has been reduced in advance, that no unapproved deletion remains and that an independent recursive probe can complete the business path.

A good review returns a specific correction. Split the legacy retirement into a separate change, retain the status record, stage the TTL adjustment and preserve both payment destinations until the observed transition finishes.

## 8. Five interview questions and model answers

### 1. The record was restored two minutes ago. Why do some clients still receive NXDOMAIN?

Their resolver may have cached the denial shortly before restoration. I would inspect the remaining negative lifetime, check the authoritative servers and reproduce the client’s actual lookup path. Different resolver populations can legitimately recover at different times.

### 2. Will changing the restored record’s TTL to ten seconds clear the outage?

It affects future positive answers. Existing negative entries retain the lifetimes learned earlier, subject to resolver policy. I would verify the corrected source, monitor expiry and use controlled targeted invalidation only where authorized.

### 3. How would you distinguish a missing name from a missing address family?

I would inspect the DNS response code, requested type, answer section and authority records. NXDOMAIN reports a missing name. NOERROR without the requested data can indicate a name that exists with other record types. I would follow aliases and compare IPv4 and IPv6 paths.

### 4. Why did the application availability dashboard stay healthy?

Its denominator contained only requests that reached the gateway. I would compare application-side checkout intent, resolver errors, connection attempts, ingress volume and completed payments. Independent synthetic clients should begin with name resolution.

### 5. How would you move a payment endpoint to a new address?

I would prepare both destinations, verify service identity and state compatibility, reduce TTL ahead of the old lifetime and monitor each resolver cohort through the change. I would keep the old address serving until the measured overlap and relevant connection lifetimes have passed.

## 9. Closing the incident

At 09:07 the merchant’s next lookup retrieves the restored address. The first successful payment uses the same order reference as the failed attempt. Support closes the ticket only after the order history confirms a single completed sale.

The team records three recovery milestones in the incident review. The authoritative name returned at 09:02. Different resolver groups recovered later. The merchant’s checkout recovered when its own client obtained a usable answer and completed a payment.

**Next chapter — Network Partition Created Conflicting Leaders.** Two coordinators each believe they are entitled to dispatch the same work. What can the resource receiving the command do about it?

## Technical references

- [RFC 1034 — Domain names](https://www.rfc-editor.org/rfc/rfc1034.html)
- [RFC 2308 — Negative caching](https://www.rfc-editor.org/rfc/rfc2308.html)
- [RFC 8767 — Serving stale data](https://www.rfc-editor.org/rfc/rfc8767.html)
- [BIND 9 — dig and other tools](https://bind9.readthedocs.io/en/stable/manpages.html)
