# Chapter 39 — A Load Balancer Routed Traffic to Unhealthy Servers

*Distributed Systems Through Production Failures · Part 8 — Networking and Configuration Failures*  
**Bhawani Shanker**

At 11:06, the merchant makes a screen recording. The first attempt to download a settlement statement fails. The second succeeds. The third fails again. She sends the video to support along with a question. “Is there a particular time I should try?”

The engineer on call starts three downloads for the same account. All three succeed. The load balancer reports twelve healthy targets. A fourth download returns a 503.

One of the failed responses contains a request reference. The team follows it to a server that has returned a perfect sequence of successful health checks for the last forty minutes.

**Which question did the health check actually ask?**

This fictional incident follows an HTTP service through a partial deployment failure. The timings and capacity measurements are illustrative. The lab models a specific routing policy. Different load balancers make different decisions when their targets fail.

## 1. The statement delivery path

Every morning a marketplace publishes settlement statements. Finance teams use the files to reconcile payouts against orders. A separate job creates each file and records its checksum in a manifest. The delivery service authenticates a request, checks the merchant’s entitlement and retrieves the file from object storage.

The team deploys twelve application instances across three availability zones. A lightweight HTTP handler on each instance responds to a load balancer check at `/health`. The application and the handler listen on the same port.

```mermaid
flowchart TD
    U[Merchant portal] --> L[HTTP load balancer]
    L --> A[Eight existing instances]
    L --> B[Four replacement instances]
    L -. GET /health .-> H[Process health handler on each instance]
    A --> M[(Statement manifest)]
    B --> M
    A --> S[(Private object store)]
    B --> S
```

The team chose a cheap handler after a database maintenance window caused every instance to fail an earlier deep check. The new handler verifies that the request loop can answer. It never opens a statement, checks credentials or consults the manifest.

On a busy morning, keeping that handler cheap is a reasonable goal. If every check performs a complete download, the monitoring system becomes a customer of the storage system. The mistake is assuming the handler also establishes that a particular instance can deliver a file.

### Why one bad target matters

A failed read does not change the merchant’s ledger. It can still delay the merchant’s close. Some clients retry immediately, others report a missing document, and a few scheduled reconciliation jobs stop for the day after one error.

A 503 says the delivery attempt failed. A 404 would tell some clients there is no document. The incident lead asks the API team to preserve that distinction. A made-up empty statement could pass a file-format check and enter a financial workflow.

## 2. The rollout that looked healthy

A new instance image moves the object-store credential mount. The delivery client still expects the old path. It constructs its credential provider lazily on the first real download. Each replacement starts, answers `/health` and joins rotation.

The deployment controller replaces one instance in each of four batches. It checks target registration between batches. A release engineer pauses before the fifth batch when customer support raises the first incident.

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 10:50 | First replacement becomes eligible | Controller accepts the health signal |
| 10:58 | Four replacements are serving requests | Release proceeds toward the fifth batch |
| 11:06 | Merchant sends a recording of alternating outcomes | Collect request references and verify the document exists |
| 11:08 | The same statement succeeds on one target and fails on another | Pause the rollout and group results by target |
| 11:11 | Four targets have near-total failure on downloads | Check remaining capacity before draining |
| 11:14 | Retry traffic is reduced and two known-good instances join | Remove the affected revision from new traffic |
| 11:17 | New downloads succeed across all zones | Inspect incomplete transfers and scheduled jobs |
| 11:40 | Corrected image passes a protected download test | Begin a limited rollout |

### The customer’s odds

Assume for a moment that each request independently selects one of twelve equally likely targets. Four cannot deliver a statement. A single request fails with probability one third. Two attempts both fail with probability one ninth.

Those numbers describe the simplified model. A sticky session can repeatedly select one target. A persistent connection may influence assignment, depending on where the load balancer terminates the protocol. A customer with a long-lived session can therefore experience a much higher failure rate than the fleet average.

When an engineer runs three successful checks, the probability of that sequence in our simple model is about 30%. Three successes are weak evidence against a one-third fleet failure.

## 3. Separate the request from the probe

Start with two attempts for a single merchant, using the same permission, file reference and object version. Use approved diagnostic identifiers. Avoid writing signed download URLs or customer documents to the incident log.

```text
11:08:04.123 request=r91 route=statement.download target=t09 rev=42 status=503
11:08:04.126 request=r91 stage=storage_credentials result=missing_mount
11:08:05.000 target=t09 route=health rev=42 status=200
11:08:07.412 request=r92 route=statement.download target=t03 rev=41 status=200
11:08:07.630 request=r92 stage=transfer result=complete checksum=verified
```

The response code alone does not identify which component generated it. The team matches the upstream status in the load balancer log to the application’s receipt of r91. If no target received the request, the investigation would follow a different branch through listener rules, target registration and connection establishment.

```mermaid
flowchart TD
    A[Failed download] --> B{Did a target receive it?}
    B -->|No| C[Inspect routing and connection errors]
    B -->|Yes| D{Same object succeeds elsewhere?}
    D -->|No| E[Check entitlement and shared storage]
    D -->|Yes| F[Compare targets and revisions]
    F --> G[Reproduce the local capability failure]
```

### Compare like with like

The following table covers a 60-second window after all four replacements became eligible. Each download represents one request attempt. The health checks come from a separate diagnostic sampler.

| Revision | Targets | Download attempts | Failed downloads | Failed diagnostic checks |
|---|---:|---:|---:|---:|
| 41 | 8 | 48,000 | 24 | 0 of 48 |
| 42 | 4 | 24,000 | 24,000 | 0 of 24 |

The team also groups by availability zone and merchant segment. Both revisions appear in more than one zone. The problem follows revision 42 wherever the team places it. That comparison makes a zone-specific object-store outage less likely.

The release engineer verifies the new image’s effective mount configuration and runs an approved read of a synthetic statement using the same credential provider. The failing instance cannot initialize the provider. The object store has no corresponding request because the failure occurs before an outbound connection is attempted.

### Check what the balancer actually sees

Review the production listener and target group associated with the failing route. An operator can easily inspect the health of a similarly named group in another environment. Record the configuration that was effective during the incident.

| Setting | Investigation question |
|---|---|
| Protocol and port | Does the check terminate at the application, a proxy or a different listener? |
| Path and host routing | Can the default virtual host answer successfully without reaching the intended handler? |
| Accepted status codes | Could a redirect, login challenge or generic fallback count as a pass? |
| Check interval and thresholds | How many failures or successes change eligibility? |
| Registration and draining | Which targets receive new work, and which are finishing earlier requests? |
| Empty healthy set | Does the implementation reject requests, route elsewhere or fail open? |

A TCP connection check would have passed throughout this incident. Switching to HTTP improved the signal only as far as the handler’s actual work. Adding a second health system with the same handler would have produced two green dashboards.

## 4. Choose what should remove an instance

### A local failure gives routing a useful choice

Suppose t09 lacks its credential mount and t03 can deliver the file. Sending the next request to t03 improves the customer’s odds. That is a useful eligibility decision.

Now suppose the entire storage service is unavailable. All twelve instances have valid credentials. Evicting one does nothing to improve access to storage. Evicting all twelve may also remove working manifest and status endpoints that share the same target group.

A good review question is **what will the next target do differently?** If the answer is “call the same unavailable dependency,” manage the dependency failure at the application boundary. Separate unrelated routes where their availability requirements differ.

| Observation | Likely scope | Appropriate response in this design |
|---|---|---|
| Missing local credential mount | Instance or revision | Keep failed instances out of the download pool |
| Local worker initialization incomplete | Instance | Delay admission until initialization succeeds |
| Object store returning errors to all revisions | Shared service | Bound calls, expose an explicit unavailable state and keep status reads working |
| One merchant lacks permission | Request | Return the authorization result and exclude it from host failure scoring |
| All servers slow during a surge | Fleet | Limit admission and examine capacity before mass removal |

### Readiness, liveness and startup

In Kubernetes, a startup probe can give a slow application time to initialize before normal liveness and readiness checks begin. A failed readiness probe can prevent ordinary Service traffic from reaching an unready Pod. Repeated failed liveness probes can restart the container.

This distinction matters for a missing mount. Restarting a container that always receives the same invalid configuration can create restart churn. Keeping it unready while surfacing a deployment error makes the fault visible and preserves evidence. The rollout also needs a deadline and a rollback decision.

An external load balancer can observe a different endpoint or update on a different schedule from Kubernetes. Trace the full route to determine how readiness reaches the external target group. Do not assume a Pod condition instantly closes every connection.

### Bound detection delay

Imagine a checker that starts one probe every ten seconds, requires three consecutive failures and allows a two-second probe timeout. A failure begins immediately after a successful probe. The next three starts occur around seconds 10, 20 and 30. If all time out, the third result arrives around second 32.

If the failure begins just before the first check starts, detection can instead take about 22 seconds. These estimates assume periodic starts, persistent failure and negligible control-plane delay. Independent checkers, scheduling jitter and routing convergence can widen the observed interval.

In our original incident, the probe would return 200 forever. Reducing the interval to one second would only increase the rate at which it produced the wrong answer.

## 5. Restore service without overwhelming the survivors

The healthy instances can each sustain 130 downloads per second at the target latency under the current file-size mix. Twelve instances normally handle 1,200 attempts per second. Removing four leaves capacity for 1,040 attempts per second.

A mass eviction could replace one failure with a queue that grows by 160 requests every second. At that rate the backlog reaches 4,800 requests in half a minute, before counting any additional retries.

### Step 1 — Stop the expansion

Pause the image rollout and the automation that would immediately recreate instances from the same bad revision. Freeze unrelated routing changes. Preserve target identities, effective settings and a sample of failing and successful request references.

### Step 2 — Make room

The incident team pauses nonessential scheduled downloads and suppresses duplicate client refreshes. Incoming attempts fall to 950 per second. Two additional known-good targets complete their representative reads. Ten functioning instances can now sustain about 1,300 attempts per second at the measured mix.

This gives the team room for short bursts. It still verifies network throughput and active transfers because a handful of large documents can invalidate a request-count estimate. A limit measured in bytes per second may become binding before the request limit does.

### Step 3 — Drain the affected revision

Stop new assignments through the supported deregistration or traffic-management mechanism. Observe outstanding requests, open streams and the time allowed for completion. A long transfer that has already sent headers may fail as a truncated response rather than a new 503.

The team compares bytes delivered with content length where available and validates downloaded checksums in a controlled client. Resume or reissue incomplete files using the documented download protocol. Do not terminate all processes immediately just because registration has changed.

### Step 4 — Check the all-unhealthy policy

AWS Application Load Balancer documents a fail-open case when all registered targets in the group are unhealthy across its enabled zones. A configuration that depends on a failed health check to prevent every last request from reaching an unsafe backend is therefore fragile.

The team keeps authorization and data-integrity checks in the application. It also provides a controlled way to stop the download route at the edge. Health is a routing signal. It cannot carry the whole responsibility for an access-control decision.

### Step 5 — Recover the missed business work

Support identifies scheduled reconciliation jobs that exhausted retries during the incident. The team restarts only the missing deliveries and matches each regenerated attempt to its original statement version. A successful check on the newest file says little about the merchant who missed yesterday’s close.

## 6. Redesign the health contract

The corrected application checks the credential provider during startup. A bounded background task verifies that this instance can initialize the storage client and read a protected, non-customer fixture. It records a reason and a timestamp. The request handler reads local state without starting another outbound operation for every probe.

```mermaid
flowchart TD
    I[Instance initialization] --> C[Validate mount and local client]
    C --> R[Local readiness state]
    L[Balancer eligibility check] --> R
    D[Download requests] --> W[Application workers]
    W --> E[Per-target completion and error signals]
    S[Synthetic client] --> F[Protected fixture through public route]
    F --> A[Journey alert]
    E --> A
```

The background task distinguishes a missing local credential from an unreachable shared service. A failed fixture read starts an investigation or pauses a release. It does not automatically mark every target unready. If the local result becomes stale, the service records the loss of evidence and follows a tested policy for new admissions and already serving instances.

### Add passive evidence

The team uses completed downloads, transport resets and selected server errors to find outliers. A per-target comparison can detect a broken code path that a fixture never exercises. It needs a minimum sample size and a ceiling on how much capacity it can remove.

Passive scoring has blind spots. A newly registered host has little traffic. A server assigned mostly large documents may look slower than its peers. A tenant-specific authorization problem may follow a sticky session. Compare similar traffic and keep the original request evidence available for inspection.

### Release against a real outcome

```mermaid
flowchart TD
    A[Start one replacement] --> B{Local initialization complete?}
    B -->|No| C[Hold rollout and report cause]
    B -->|Yes| D[Download verified fixture]
    D --> E{Content and checksum match?}
    E -->|No| C
    E -->|Yes| F[Admit limited live traffic]
    F --> G{Completion comparable to peers?}
    G -->|No| C
    G -->|Yes| H[Replace next batch]
```

A feature flag can turn off the scheduled download client during a capacity emergency. The rollout gate uses a different signal. It needs evidence that customers can complete the transfer on the new revision. Removing demand and proving correctness are separate decisions.

## 7. Hands-on lab — Can a better health check make an outage worse?

Save the following program as `target_health.py` and run `python3 target_health.py`. It uses only the standard library. The simulator allocates requests evenly to eligible targets once per second. Each good target completes at most 130 requests in that second. Excess work is rejected immediately.

Four of twelve targets lose their local credential at second 10. The checker runs every five seconds and needs three consecutive failures. It checks before routing in the same second. A repair at second 40 requires two successful checks before readmission.

```python
from dataclasses import dataclass

@dataclass
class Target:
    allowed: bool = True
    failures: int = 0
    passes: int = 0

    def observe(self, ok):
        if ok:
            self.failures = 0
            self.passes += 1
            if self.passes >= 2:
                self.allowed = True
        else:
            self.passes = 0
            self.failures += 1
            if self.failures >= 3:
                self.allowed = False

def run(check, offered, shared=False, fail_open=False):
    pool = [Target() for _ in range(12)]
    history = {}
    for second in range(50):
        fault = 10 <= second < 40
        local = [not (fault and i >= 8 and not shared)
                 for i in range(len(pool))]
        store_ok = not (shared and fault)
        if second % 5 == 0:
            for i, target in enumerate(pool):
                result = {"process": True, "local": local[i],
                          "deep": local[i] and store_ok}[check]
                target.observe(result)
        healthy = [i for i, t in enumerate(pool) if t.allowed]
        route = healthy or (list(range(12)) if fail_open else [])
        completed = failed = overload = 0
        refused = offered if not route else 0
        if route:
            base, extra = divmod(offered, len(route))
            for rank, i in enumerate(route):
                assigned = base + int(rank < extra)
                if not local[i] or not store_ok:
                    failed += assigned
                else:
                    completed += min(assigned, 130)
                    overload += max(0, assigned - 130)
        assert completed + failed + overload + refused == offered
        history[second] = (len(healthy), completed, failed,
                           overload, refused)
    return history

shallow = run("process", 1200)
local = run("local", 1200)
reduced = run("local", 960)
closed = run("deep", 1200, shared=True)
opened = run("deep", 1200, shared=True, fail_open=True)

for name, series in [("process", shallow), ("local", local),
                     ("limited", reduced), ("closed", closed),
                     ("open", opened)]:
    print(name, "at 20s", series[20], "at 40s", series[40])
assert shallow[20] == (12, 800, 400, 0, 0)
assert local[19][0] == 12 and local[20] == (8, 1040, 0, 160, 0)
assert reduced[20] == (8, 960, 0, 0, 0)
assert closed[20] == (0, 0, 0, 0, 1200)
assert opened[20] == (0, 0, 1200, 0, 0)
assert local[40][0] == 8 and local[45][0] == 12
print("PASS")
```

### Read the results

Each tuple contains the eligible count, completed requests, failures on selected targets, capacity rejections and requests refused without selecting a target.

The process check retains twelve eligible targets even while four fail. The local check detects all four but shifts enough traffic to reject 160 requests per second. The reduced case handles all 960 admitted requests. If the other 240 represent deferred business work, account for them separately. A clean graph for admitted requests can hide an expanding backlog.

During the shared outage both the closed and open policies complete zero requests at second 20. At second 40 the store recovers, but the deep checker has only one successful observation. The open policy can send traffic earlier. That same policy also spent the outage sending requests into a dependency that could not answer. Decide whether the request is safe before choosing that behavior.

### Three practical variations

1. **Change the phase.** Start the fault at second 11. Predict the first removal at second 25. Adjust the assertions and measure additional failures during the detection interval.
2. **Model size skew.** Give four surviving targets capacity for only 80 large files a second. Compare equal request assignment with an assignment weighted by measured capacity. Record which assumption a production controller would have to verify.
3. **Exercise the rollout gate.** Start with one broken replacement and hold the other eleven constant. Add a rule that stops replacement on the first failed fixture. Check how many customer downloads fail if the fixture runs before admission.

## 8. Five interview questions and model answers

### 1. Every target is healthy and one third of downloads fail. What do you examine first?

I would match a failed request to the selected target and compare the same document on a successful target. Then I would group outcomes by revision, zone and route, and inspect the effective health-check path. A handler that bypasses the failing credential provider can pass on every instance.

### 2. Should the readiness handler call every downstream service?

I would identify which failures a change of target can correct. Missing local initialization is a strong reason to withhold traffic. A shared outage needs a bounded dependency policy and a user-facing check. Calling every dependency from every probe can add load and remove useful routes at the same time.

### 3. How do you calculate the cost of removing four instances?

I would measure capacity under the current file mix and compare it with admitted demand including retries. Here eight instances sustain 1,040 requests per second against 1,200 offered. I would make room by deferring eligible work or adding verified capacity, then observe queue growth and transfer completion during removal.

### 4. What happens if every target fails its health check?

I would check the deployed balancer and configuration. Some systems reject traffic, others can route to targets marked unhealthy. I would rehearse that condition with safe synthetic requests and enforce critical authorization and correctness rules independently of routing.

### 5. How would you prove the fix protects active customers?

I would test the missing mount, a shared storage failure and a long download during drain. I would compare completed files and checksums by target revision, observe stale connections and verify that every scheduled delivery missed during the incident is accounted for.

## 9. Closing the incident

The original merchant sends one more recording. Her statement arrives on the first attempt. The team also obtains a stronger result. A replacement with the old credential path never receives a live download, and a simulated storage outage leaves the status route available.

The release engineer opens the configuration that determined where the credential was mounted. The same delivery system can update every environment in seconds.

**Next chapter — A Configuration Change Triggered a Global Outage.** A setting passes validation and reaches every region before anyone has measured its effect on a real request.

## Technical references

- [AWS — Application Load Balancer health checks and fail-open behavior](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [Kubernetes — Liveness, readiness and startup probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [AWS — Deregistration delay and target group attributes](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html)
- [Envoy — Passive health checking and outlier detection](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/outlier)
