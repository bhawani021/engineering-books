# Chapter 43 — Engineers Could Not Trace a Failed Transaction

*Distributed Systems Through Production Failures · Part 9 — Observability and Operational Failures*  
**Bhawani Shanker**

At 14:22, a corporate treasury manager calls support. Wire transfer `PAY-904182` returned `502 Bad Gateway` after four seconds, yet her bank portal shows a pending debit and our dashboard still lists the order as `PROCESSING`.

The on-call engineer searches the tracing UI for `PAY-904182`. Zero results.

She pulls the gateway access log by timestamp and finds a trace ID: `4bf92f3577b34da6a3ce929d0e0e4736`. Opening it reveals a single 4.8-second span at `api-gateway`, followed by blank space. None of the downstream services appear.

A customer has a reference, the services have logs and the trace ends exactly where the investigation needs it most.

This fictional incident examines how broken context propagation and head-based sampling turn a distributed tracing platform into a collection of isolated fragments. The request rates, sampling percentages and latency figures are illustrative. The two labs simulate W3C `traceparent` propagation across sync and async boundaries and compare head-based against tail-based sampling.

## 1. The payment execution path

A wire payment crosses four services and two asynchronous boundaries before reaching the partner bank. `api-gateway` terminates TLS and forwards requests through an internal reverse proxy to `payment-orchestrator`. The orchestrator validates limits on a worker thread pool, publishes a `PaymentAuthorized` event to the `ledger-events` queue, and `bank-adapter` consumes that event to submit the wire.

```mermaid
flowchart TD
    C[Treasury portal] --> G[api-gateway]
    G -->|Strips traceparent| P[Internal HTTP proxy]
    P --> O[payment-orchestrator]
    O -->|Thread pool handoff| W[Validation worker]
    W -->|No header injection| Q[(ledger-events queue)]
    Q --> B[bank-adapter]
    B --> K[Partner bank API]
```

Every team enabled OpenTelemetry instrumentation during the previous quarter. Each service exports spans to a shared collector cluster. On the observability overview dashboard, span volume looks healthy—more than two million spans per minute across all services.

The problem only surfaces when someone tries to follow a **single** failed customer request from start to finish.

### Four separate ways a trace breaks

| Boundary or mechanism | What the team configured | Resulting failure during investigation |
|---|---|---|
| Internal HTTP proxy | Forwarded `X-Request-Id` only; dropped unknown headers | `traceparent` stripped; downstream starts a new root trace |
| Orchestrator thread pool | Submitted plain lambdas to executor without context copy | Worker spans lose parent span ID and detach into orphans |
| `ledger-events` message queue | Serialized JSON body with no message header propagation | Consumer trace cannot link back to producer span |
| Gateway sampling policy | 1% head-based random sampling at ingress | 99% of failed and slow transactions dropped before failure occurs |

## 2. Three hours to reconstruct one payment

Support escalates `PAY-904182` at 14:25 because the treasury customer wants to know whether to re-submit the \$125,000 wire. Re-submitting an already-debited payment risks a duplicate transfer; waiting misses the daily clearing cutoff at 16:00.

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 14:22 | Customer reports `502` on `PAY-904182` with pending bank debit | Support opens priority ticket with payment reference |
| 14:26 | Tracing search for `PAY-904182` returns zero spans | Search gateway logs by customer account and timestamp |
| 14:31 | Gateway trace `4bf92f35...` shows only a 4.8s gateway span | Check `payment-orchestrator` logs around 14:21:55 |
| 14:44 | Orchestrator log shows a completely different `trace_id` (`91aa0c12...`) | Correlate manually via timestamp and amount |
| 15:08 | Queue consumer `bank-adapter` logs show `trace_id=e47719bc...` | Realize three distinct traces belong to one payment |
| 15:29 | `bank-adapter` log reveals timeout waiting for bank ACK, followed by retry | Confirm bank received and accepted first attempt |
| 15:41 | Ops confirms single bank debit and advances order state to `SETTLED` | Advise customer not to re-submit before cutoff |
| 16:10 | Audit spots raw customer IBANs in an ad-hoc debug span tag | Open security remediation to purge PII from trace store |

### The disconnected log trail

```text
14:21:55.102 svc=api-gateway trace_id=4bf92f3577b34da6a3ce929d0e0e4736 span_id=00f067aa0ba902b7 sampled=01 path=/v1/wires
14:21:55.119 svc=payment-orchestrator trace_id=91aa0c120044b8f12c9e71a0334d5510 msg=validated ref=PAY-904182
14:21:55.280 svc=bank-adapter trace_id=e47719bc88103af49102cc4e1190ab21 msg=bank_http_timeout attempt=1
14:21:59.914 svc=api-gateway trace_id=4bf92f3577b34da6a3ce929d0e0e4736 status=502 upstream_timeout=4800ms
```

Because `api-gateway` happened to roll `sampled=01` for `PAY-904182`, the team at least found the gateway span. For the next six failed payments reported that afternoon, `sampled=00` had been chosen at ingress—so **zero** spans existed anywhere in the tracing backend.

### Business impact

A 4-second upstream timeout took 79 minutes of cross-team log grepping across three services to diagnose. Two engineers pulled off feature work had to cross-reference timestamps across hosts with 40 ms of clock skew. Meanwhile, an engineer who had added `customer_iban` and `customer_email` to span tags weeks earlier created a compliance incident that forced a full index purge.

## 3. Investigate why the trace vanished

### Step 1 — Inspect the wire format of `traceparent`

W3C Trace Context standardizes propagation via the `traceparent` HTTP header:

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             ^^ ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ ^^^^^^^^^^^^^^^^ ^^
        version           trace-id (32 hex)       parent-id (16)  flags (01=sampled)
```

Capture headers entering and leaving each network hop in staging. Here, the internal Nginx proxy had a strict header allowlist (`proxy_pass_request_headers off`) that forwarded `Authorization` and `X-Request-Id` while silently dropping `traceparent` and `tracestate`. When `payment-orchestrator` received no `traceparent`, its SDK generated a fresh trace ID (`91aa0c12...`).

### Step 2 — Trace context loss inside the process and across queues

Even after fixing the proxy, spans still fractured at two internal boundaries:

```mermaid
flowchart TD
    A[Incoming HTTP request] --> B{traceparent present?}
    B -->|No| C[Fix proxy or gateway header allowlist]
    B -->|Yes| D{Same trace_id in worker thread?}
    D -->|No| E[Wrap executor to propagate active context]
    D -->|Yes| F{Queue consumer linked to producer?}
    F -->|No| G[Inject traceparent into message headers and create Span Link]
    F -->|Yes| H{Trace visible on error?}
    H -->|No| I[Replace head-only sampling with tail-based collector policy]
    H -->|Yes| J[End-to-end trace complete]
```

Thread-local storage (`ContextVar` in Python, `ThreadLocal` in Java, `context.Context` in Go) does not automatically cross thread-pool submissions unless the executor wrapper captures the parent context at submit time and attaches it inside the worker thread.

Across asynchronous message queues (`ledger-events`), a single consumer batch may process messages from dozens of producers. Injecting `traceparent` into message metadata and attaching **span links** (or child spans for single-message handlers) preserves causality without creating distorted multi-hour parent spans during queue backlogs.

### Step 3 — Audit sampling math and attribute hygiene

With 1% head-based sampling at the gateway, the decision is made before the application executes a single line of business logic. If a service handles 10,000 requests per minute with a 0.5% error rate (50 failures), head-based sampling captures an average of **0.5 failed traces per minute**—losing 99% of the exact transactions engineers need.

| Attribute type | Example | Belongs in trace / structured log? | Rule |
|---|---|---|---|
| Opaque business reference | `payment_ref=PAY-904182` | Yes (indexed attribute) | Safe correlation bridge from support tickets |
| Correlation identifiers | `trace_id`, `span_id` | Yes (every log line) | Enables one-click jump from trace to logs |
| Direct PII / secrets | `email`, `iban`, `tax_id`, `bearer_token` | Never | Strip at SDK processor and collector filter |
| Unbounded high-cardinality blobs | Raw JSON request payload | Never in span tags | Store only encrypted in audited payload vault |

## 4. Stabilize investigation without breaking compliance

### Step 1 — Restore correlation immediately with structured log fields

Before rolling out collector changes, verify that every service emits `trace_id`, `span_id` and opaque `payment_ref` in JSON structured logs. That immediately bridges customer support references to application logs even while tracing fixes deploy.

### Step 2 — Scrub PII at the collector before storage

Deploy a collector attribute-redaction processor that denies or hashes known sensitive keys (`iban`, `email`, `authorization`, `card_number`) before exporting spans to the trace store. Purge affected historical indices rather than leaving regulated data searchable.

### Step 3 — Enable targeted debug capture safely

Avoid raising global sampling to 100% in production; exporting 100x span volume can saturate collector memory and network links. Instead, route a bounded tail-sampling tier or honor an authenticated internal diagnostic header for synthetic canary traffic.

## 5. Redesign tracing as an end-to-end contract

A trace is only as reliable as the weakest hop in the request path. The platform team adopts four permanent controls:

1. **Standardize on W3C Trace Context (`traceparent`, `tracestate`)** across every edge gateway, internal proxy, RPC client and message broker header. Deprecate ad-hoc correlation headers or map legacy `X-Request-Id` into a span attribute rather than a parallel trace system.
2. **Enforce context propagation in shared libraries** (instrumented HTTP clients, context-copying thread pools, queue producer/consumer middleware) and gate merges with an automated propagation test that asserts one unbroken `trace_id` from gateway to bank adapter.
3. **Move to tail-based sampling at the collector layer.** Services export 100% of spans to a trace-ID-routed collector tier (consistent hashing by `trace_id` so every span of a trace lands on the same collector). The collector holds spans briefly in memory (e.g., 15–30 seconds) and keeps:
   - 100% of traces containing any error status or `5xx`,
   - 100% of traces exceeding the p99 latency threshold (`> 2,000 ms`),
   - 1% of healthy fast traces as a baseline.
4. **Link business references safely.** Attach opaque, non-PII references (`payment_ref`, `merchant_id`) to root and key domain spans, and emit `trace_id` + `span_id` on every structured log record.

```mermaid
flowchart TD
    S[All services export 100% spans] --> LB[Trace-ID consistent-hash router]
    LB --> C1[Tail-sampling collector 1]
    LB --> C2[Tail-sampling collector 2]
    C1 --> F{Error or latency > 2s?}
    F -->|Yes| K[Keep 100% after PII scrub]
    F -->|No| B[Sample 1% baseline]
    K --> ST[(Trace store)]
    B --> ST
```

A concrete OpenTelemetry Collector pipeline fragment enforces PII scrubbing before tail-sampling decisions are exported:

```yaml
processors:
  attributes/scrub_pii:
    actions:
      - key: customer_iban
        action: delete
      - key: customer_email
        action: delete
  tail_sampling:
    decision_wait: 20s
    num_traces: 100000
    policies:
      - name: keep-errors
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: keep-slow
        type: latency
        latency: { threshold_ms: 2000 }
      - name: baseline-sample
        type: probabilistic
        probabilistic: { sampling_percentage: 1 }
```

The `num_traces` ceiling bounds collector memory during an outage storm; `decision_wait` must exceed the service's p99 request deadline so late child spans arrive before the keep-or-drop verdict runs.

## 6. Hands-on Lab A — Detect broken `traceparent` propagation across sync and async hops

Save the following script as `trace_propagation.py` and run `python3 trace_propagation.py`. It builds a four-hop payment pipeline using W3C `traceparent` headers and compares broken propagation (proxy strip + bare thread pool + bare queue) against compliant propagation.

```python
import secrets
from dataclasses import dataclass, field

def make_traceparent(trace_id, span_id, sampled=True):
    flags = "01" if sampled else "00"
    return f"00-{trace_id}-{span_id}-{flags}"

def parse_traceparent(header):
    if not header:
        return None
    parts = header.split("-")
    if len(parts) != 4 or parts[0] != "00" or len(parts[1]) != 32 or len(parts[2]) != 16:
        return None
    return parts[1], parts[2], parts[3] == "01"

@dataclass
class Span:
    service: str
    trace_id: str
    span_id: str
    parent_id: str | None
    payment_ref: str
    links: list = field(default_factory=list)

def run_transaction(payment_ref, proxy_forwards=True, pool_copies=True, queue_injects=True):
    spans = []
    # Hop 1: api-gateway creates root trace
    root_tid = secrets.token_hex(16)
    gw_sid = secrets.token_hex(8)
    spans.append(Span("api-gateway", root_tid, gw_sid, None, payment_ref))
    headers = {"traceparent": make_traceparent(root_tid, gw_sid)}

    # Hop 2: internal proxy -> payment-orchestrator
    forwarded = headers if proxy_forwards else {}
    parsed = parse_traceparent(forwarded.get("traceparent"))
    orch_tid, orch_parent = (parsed[0], parsed[1]) if parsed else (secrets.token_hex(16), None)
    orch_sid = secrets.token_hex(8)
    spans.append(Span("payment-orchestrator", orch_tid, orch_sid, orch_parent, payment_ref))

    # Hop 3: orchestrator -> worker thread pool
    if pool_copies:
        w_tid, w_parent = orch_tid, orch_sid
    else:
        w_tid, w_parent = secrets.token_hex(16), None
    w_sid = secrets.token_hex(8)
    spans.append(Span("validation-worker", w_tid, w_sid, w_parent, payment_ref))

    # Hop 4: async queue -> bank-adapter
    msg_headers = {"traceparent": make_traceparent(w_tid, w_sid)} if queue_injects else {}
    q_parsed = parse_traceparent(msg_headers.get("traceparent"))
    if q_parsed:
        b_tid, b_parent, b_links = q_parsed[0], q_parsed[1], [f"{q_parsed[0]}:{q_parsed[1]}"]
    else:
        b_tid, b_parent, b_links = secrets.token_hex(16), None, []
    spans.append(Span("bank-adapter", b_tid, secrets.token_hex(8), b_parent, payment_ref, b_links))
    return spans

broken = run_transaction("PAY-904182", proxy_forwards=False, pool_copies=False, queue_injects=False)
fixed = run_transaction("PAY-904182", proxy_forwards=True, pool_copies=True, queue_injects=True)

broken_traces = {s.trace_id for s in broken}
fixed_traces = {s.trace_id for s in fixed}
print("Broken distinct trace_ids:", len(broken_traces))
print("Fixed distinct trace_ids:", len(fixed_traces), "links on consumer:", fixed[-1].links)

assert len(broken_traces) == 4
assert len(fixed_traces) == 1
assert fixed[1].parent_id == fixed[0].span_id
assert fixed[2].parent_id == fixed[1].span_id
assert fixed[3].parent_id == fixed[2].span_id
assert len(fixed[3].links) == 1
print("PASS")
```

### Read the results

When the proxy strips headers, the thread pool drops context and the queue omits metadata, one customer payment shatters into four unrelated trace IDs. Restoring propagation yields a single `trace_id`, an unbroken `parent_id` chain and an explicit async link on `bank-adapter`.

### Try three variations

1. **Single-hop regression.** Set only `pool_copies=False` while keeping proxy and queue enabled. Notice how the trace splits cleanly into two disconnected subtrees right at the worker pool.
2. **Batch consumer.** Have `bank-adapter` consume three messages from three different producers in one batch span, storing all three producer contexts in `links` rather than forcing a single parent.
3. **Malformed header.** Inject `traceparent: invalid-header` at the gateway and confirm `parse_traceparent` safely starts a new root trace instead of raising an exception.

## 7. Hands-on Lab B — Compare head-based and tail-based sampling with PII scrubbing

Save the following script as `sampling_capture.py` and run `python3 sampling_capture.py`. It simulates 10,000 transactions (0.5% errors, 1.0% slow requests) and tests capture rates, collector storage budget and PII attribute filtering.

```python
import random
from dataclasses import dataclass

FORBIDDEN_PII = {"email", "iban", "card_number", "ssn"}

@dataclass
class Trace:
    trace_id: int
    payment_ref: str
    error: bool
    latency_ms: int
    attrs: dict

def scrub_attrs(attrs):
    return {k: ("[REDACTED]" if k in FORBIDDEN_PII else v) for k, v in attrs.items()}

rng = random.Random(42)
traces = []
for i in range(10_000):
    error = rng.random() < 0.005
    slow = (not error) and (rng.random() < 0.01)
    latency = rng.randint(2100, 4900) if (error or slow) else rng.randint(40, 320)
    raw = {"payment_ref": f"PAY-{900000 + i}", "iban": "DE89370400440532013000"}
    traces.append(Trace(i, raw["payment_ref"], error, latency, scrub_attrs(raw)))

# Policy 1: 1% head-based sampling decided before outcome is known
head_rng = random.Random(7)
head_kept = [t for t in traces if head_rng.random() < 0.01]

# Policy 2: Tail-based sampling (100% error, 100% >2000ms, 1% fast baseline)
tail_rng = random.Random(7)
tail_kept = [
    t for t in traces
    if t.error or t.latency_ms > 2000 or tail_rng.random() < 0.01
]

total_errors = sum(t.error for t in traces)
head_errors = sum(t.error for t in head_kept)
tail_errors = sum(t.error for t in tail_kept)
total_slow = sum((not t.error and t.latency_ms > 2000) for t in traces)
tail_slow = sum((not t.error and t.latency_ms > 2000) for t in tail_kept)

print(f"Errors captured: head={head_errors}/{total_errors}, tail={tail_errors}/{total_errors}")
print(f"Slow captured:   tail={tail_slow}/{total_slow}")
print(f"Total stored:    head={len(head_kept)}, tail={len(tail_kept)} of {len(traces)}")

assert total_errors > 30 and head_errors <= 3
assert tail_errors == total_errors
assert tail_slow == total_slow
assert len(tail_kept) < 300  # Under 3% total storage budget
assert all(t.attrs["iban"] == "[REDACTED]" for t in tail_kept)
assert all(t.attrs["payment_ref"].startswith("PAY-") for t in tail_kept)
print("PASS")
```

### Read the results

Head-based sampling at 1% discarded almost every single error in the 10,000-request window. Tail-based sampling kept **100% of errors** and **100% of slow outliers** while storing fewer than 3% of total traces, preserving opaque `payment_ref` lookup keys and redacting raw `iban` values before persistence.

### Try three variations

1. **Outage storm.** Raise the error rate from 0.5% to 50% (5,000 failing traces) and add a collector per-minute cap (e.g., max 500 error traces) so tail sampling cannot exhaust collector memory during an outage.
2. **Broken consistent hashing.** Split spans of the same trace randomly across two collectors so collector A sees the fast gateway span and collector B sees the failing backend span. Measure how many error traces drop.
3. **Debug override.** Add a `debug_canary=True` flag on 10 synthetic probes and verify tail sampling keeps 100% of canary traces regardless of latency.

## 8. Five interview questions and model answers

### 1. Why did a single failed request produce three unrelated trace IDs across services?

I would check context propagation at every boundary: network proxies, HTTP clients, thread pools and async message queues. If an intermediary strips the W3C `traceparent` header or an async executor fails to copy active context into worker threads, each downstream service starts a new root trace instead of continuing the parent trace.

### 2. Why does 1% head-based sampling fail teams during incident response?

I would point out that head-based sampling decides whether to keep a trace at ingress before anyone knows whether the request will error or time out. That drops 99% of failures and tail-latency spikes—the exact traces responders need—unless you switch to tail-based sampling or supplement it with error-triggered capture.

### 3. What architectural requirement makes tail-based sampling work across multiple collectors?

I would route all spans sharing a `trace_id` to the exact same collector instance using trace-ID-aware load balancing (consistent hashing). If spans from the same transaction scatter across different collectors, no single collector sees the full trace to decide whether an error or slow downstream span occurred.

### 4. How should you connect a customer support reference to distributed traces without leaking PII?

I would attach an opaque, non-PII business identifier such as `payment_ref` as an indexed span attribute and emit `trace_id` and `span_id` on every structured log line. I would enforce collector-side redaction rules to strip emails, account numbers, IBANs and secrets before spans reach storage.

### 5. How do you model tracing across an asynchronous message queue without distorting latency?

I would inject `traceparent` into the message headers on publish and extract it in the consumer, using OpenTelemetry span links (especially for batch consumers) alongside separate producer and consumer spans. That preserves end-to-end causality without making queue dwell time look like synchronous RPC latency on the caller's span.

## 9. Closing the incident

Two weeks later, a simulated bank timeout hits `PAY-918440` in staging. Typing `PAY-918440` into the trace viewer returns one complete trace spanning `api-gateway`, `payment-orchestrator`, `validation-worker`, the `ledger-events` link and `bank-adapter` in under five seconds, with zero PII fields stored.

Not every team waits for tracing fixes before chasing an elusive bug. Down the hall, the fulfillment team faces intermittent carrier disconnects and decides the fastest answer is turning on full debug logging in production.

**Next chapter — Logging Exhausted Production Disk Space.** A team raises the log level to debug to diagnose a transient failure, only to fill the root filesystem on production nodes before the change window closes.

## Technical references

- [W3C — Trace Context Level 1 specification](https://www.w3.org/TR/trace-context/)
- [OpenTelemetry — Context propagation concepts](https://opentelemetry.io/docs/concepts/context-propagation/)
- [OpenTelemetry — Head and tail sampling concepts](https://opentelemetry.io/docs/concepts/sampling/)
- [OpenTelemetry — Semantic conventions](https://opentelemetry.io/docs/specs/semconv/)
- [Google Research — Dapper, a Large-Scale Distributed Systems Tracing Infrastructure](https://research.google/pubs/dapper-a-large-scale-distributed-systems-tracing-infrastructure/)
