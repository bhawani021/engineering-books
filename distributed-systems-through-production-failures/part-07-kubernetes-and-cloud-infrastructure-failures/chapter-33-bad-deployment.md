# Chapter 33 — A Bad Deployment Caused Complete Downtime

*Distributed Systems Through Production Failures · Part 7 — Kubernetes and Cloud Infrastructure Failures*  
**Bhawani Shanker**

At 11:07 the deployment channel announces that the checkout release has succeeded. Twelve replicas requested. Twelve available. Zero restarts.

At 11:08 a merchant calls. “Are you declining every card?”

The engineer checks the acquiring bank’s dashboard. The bank has seen no authorization requests from the platform for the last minute. On a second screen the checkout API is answering almost every request in under 40 milliseconds.

A fast answer can be a very efficient way to fail a business.

This fictional incident follows a Kubernetes release that passed its checks while replacing every working checkout instance. All measurements, version identifiers and logs are illustrative. The lab uses simulated traffic. Its most important input is the definition of success.

## 1. The release that looked safe

A marketplace sells event tickets. Browsing inventory and reserving seats are separate operations. A reservation expires after eight minutes unless the customer completes checkout. The company counts a sale when the payment workflow records an accepted authorization and confirms the reservation.

Checkout first obtains a signed payment instruction from an internal policy service. The policy service determines whether additional verification is required. The checkout service must validate the signed instruction before it can contact the acquirer.

```mermaid
flowchart TD
    U[Customer] --> G[Gateway]
    G --> S[Checkout Service]
    S --> A[Checkout version 41]
    S --> B[Checkout version 42]
    A --> P[Policy service]
    B --> P
    A --> X[Acquirer]
    B --> X
    K[Kubernetes probes] --> A
    K --> B
```

The service runs twelve pods, each capable of completing 100 checkout attempts per second at the latency target. Peak traffic today is 840 attempts per second. Version 41 reads the policy issuer from a mounted configuration file. Version 42 introduces a new configuration structure shared with another service.

The production file still contains the old field. The new reader silently falls back to a staging issuer. Every genuine production instruction fails validation. The service correctly refuses to submit a payment with an untrusted instruction. An error mapper incorrectly translates that refusal into an ordinary business decline.

The deployment introduced no data migration. The image started, the HTTP server listened, and all required network paths remained available. The problem required a particular **combination of image, production configuration and policy response**.

### Why staging passed

The staging policy service uses the fallback issuer. Both a correctly configured reader and a broken reader therefore accept the same staging instruction. The team’s positive test proves that one instruction works in one environment. It never checks which source supplied the accepted issuer.

A second test could have caught this fault cheaply. Construct an instruction for a synthetic issuer different from the default, configure the service to expect that issuer and verify that the correct instruction passes while the default is rejected. The test needs no production credentials.

## 2. A rolling update with a disappearing success rate

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 11:00 | Version 42 begins replacing version 41 | Release automation tracks available replicas |
| 11:02 | Three new pods pass readiness | Continue rollout |
| 11:04 | Acquirer traffic falls while checkout traffic holds steady | Payment operations investigates bank connectivity |
| 11:06 | Final old pod drains | Deployment meets its configured conditions |
| 11:07 | Release bot posts success | First merchant escalation reaches support |
| 11:08 | Controlled checkout fails with a valid policy instruction | Freeze automatic promotion and unrelated changes |
| 11:09 | Logs link the first failed step to version 42 | Restore the verified image and configuration pair |
| 11:12 | First recovered group passes the controlled flow | Admit traffic within measured capacity |
| 11:15 | Twelve healthy old-version pods sustain normal load | Review expired reservations and uncertain payments |

Between 11:06 and 11:12, no customer could complete a new checkout. The catalogue, login and health endpoints continued to work. For a ticket buyer with eight minutes to pay, the platform was down.

At 840 attempts per second, six minutes represents as many as 302,400 attempts at a constant offered rate. That number cannot be used as lost ticket sales. A frustrated buyer may tap Pay five times. Another may abandon the flow before submitting anything.

The incident lead asks for distinct reservation IDs, the number that expired before recovery, later successful purchases against the same inventory, and attempts that crossed the acquirer boundary. Each group requires different follow-up.

### An example from the support queue

Reservation R-71 started at 11:03. It expired at 11:11. Three attempts at 11:07, 11:08 and 11:10 all ended before submission. Support can explain the failure but cannot promise the original seat. The reservation system may already have sold it.

Reservation R-72 has a processor reference at 11:05. Its confirmation is missing. The first priority for this customer is to resolve that authorization. Inviting both customers to start again with new payment identities would create unnecessary financial risk.

## 3. Find the first missing side effect

Start with the sequence a successful transaction leaves behind. Use opaque request and reservation identifiers. Never copy raw payment instruments or signed instructions into a shared incident channel.

```text
11:04:18.220  attempt=6f2a  release=42  reservation=held
11:04:18.231  attempt=6f2a  policy_http=200
11:04:18.232  attempt=6f2a  instruction_check=issuer_mismatch
11:04:18.233  attempt=6f2a  outcome=declined  http=200
```

The same minute contains successful calls from version 41. Both versions reach the same policy service. The failed trace has no processor span. A missing span alone is weak evidence because tracing can be sampled. The outbound request counter and processor records agree that the attempt stopped locally.

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as Checkout 42
    participant P as Policy
    participant B as Bank
    C->>A: Confirm reservation
    A->>P: Request instruction
    P-->>A: Valid production instruction
    A->>A: Compare with fallback issuer
    Note over A,B: No authorization submitted
    A-->>C: HTTP 200 with decline
```

### Step 1 — Compare cohorts at the same time

The following sample covers requests that reached policy verification. The team excludes malformed inputs and uses the same payment method, region and policy version on both sides.

| Measure | Version 41 | Version 42 |
|---|---:|---:|
| Instructions examined | 18,000 | 6,000 |
| Issuer mismatch | 0 | 6,000 |
| Eligible authorizations submitted | 17,820 | 0 |
| Server-side HTTP 5xx responses | 0 | 0 |

The remaining 180 attempts on version 41 required a further customer action. Their absence from the bank submissions is expected. If all non-submissions were treated as release failures, legitimate step-up requests would trigger unnecessary rollbacks.

This comparison weakens the bank-outage hypothesis. A processor outage could affect sent requests. It cannot explain an issuer check that fails before any call leaves the service.

### Step 2 — Identify what actually ran

These read-only examples assume a Kubernetes namespace named `sales`. Replace selectors with the workload’s real labels. In a large cluster, scope every query to the relevant workload.

```bash
kubectl -n sales rollout history deployment/checkout
kubectl -n sales describe deployment checkout
kubectl -n sales get rs -l app=checkout
kubectl -n sales get pods -l app=checkout -L pod-template-hash
kubectl -n sales get endpointslices -l kubernetes.io/service-name=checkout
```

Map each sampled request to the image digest, pod template hash, mounted configuration revision and application’s effective configuration fingerprint. An image tag can be reused. A deployment revision can refer to a mutable ConfigMap. Two pods with the same deployment label can have started at different times with different effective settings.

The team compares the names of the parsed fields and a non-sensitive identifier for the configured issuer. Printing the entire process environment would expose unrelated secrets. A build manifest kept with each release provides a safer and more reproducible comparison.

### Step 3 — Reproduce the incompatibility

In an isolated test environment, use a test signer and two synthetic issuers. Run each pairing against the same instruction. The resulting matrix separates a broken binary from an incompatible deployment.

| Reader | Old configuration shape | New configuration shape |
|---|---|---|
| 41 | Accepts the intended issuer | Fails when the old field is absent |
| 42 as deployed | Falls back and rejects the instruction | Accepts the intended issuer |
| Corrected reader | Accepts the explicit legacy value during migration | Accepts the explicit new value |

The corrected reader refuses contradictory values and fails initialization when both are absent. A default is appropriate for some presentation settings. An implicit trust decision deserves stricter handling.

## 4. Why Kubernetes kept making progress

The Deployment used the following fragment. The readiness endpoint returned success once the process could accept HTTP connections.

```yaml
spec:
  replicas: 12
  minReadySeconds: 10
  progressDeadlineSeconds: 600
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 3
```

At most three additional replicas are requested above the desired count in a normal surge step. As new pods satisfy readiness and availability requirements, the controller can remove old replicas. Terminating pods may continue consuming resources during their grace period. A capacity calculation should allow for that overlap.

`maxUnavailable: 0` expresses a limit using the controller’s definition of availability. It cannot detect an application that labels every checkout a valid decline. Waiting ten seconds after readiness provides a stability interval. It adds no payment knowledge.

A progress deadline can signal a stalled rollout. A Deployment that keeps satisfying its progress conditions has no reason to stall here. Kubernetes also does not perform an automatic Deployment rollback merely because a progress deadline is exceeded. The release controller must own that decision.

### Assign each check a precise job

| Check | Question | Failure response |
|---|---|---|
| Startup | Has local initialization completed, including configuration validation? | Allow initialization time, then diagnose repeated failure |
| Liveness | Is the process irrecoverably stuck in a way a restart can repair? | Restart the affected container when justified |
| Readiness | Can this instance serve its assigned requests with its current local state? | Remove it from ordinary ready traffic while recovering |
| Release analysis | Can real or controlled checkout requests finish correctly on this release? | Hold promotion or route back to the stable release |

Calling the bank from every pod’s liveness probe would introduce a new failure mode. A bank interruption could restart the entire checkout fleet and remove the very processes needed to report pending outcomes.

The team adds a local validation step for required issuer settings and a controlled release test that exercises the production policy contract using an authorized synthetic account. It excludes the synthetic account from real capture and inventory allocation. The test records where execution stopped so that a failed test does not silently create a real sale.

## 5. Recover checkout in the right order

### Freeze the desired state

The incident commander places the automated deployment system in its documented incident mode. A second controller that continually reapplies version 42 could undo a manual fix. Record the target release, the person responsible for resuming automation and the exact configuration revision.

Preserve logs and a pod specification from both cohorts if they still exist. A paused rollout alone leaves existing bad pods eligible for traffic. When all replicas are already faulty, pausing cannot restore the old behavior.

### Select the recovery artifact

Restore the last tested image digest together with its compatible configuration. Check whether the release changed database columns, queue payloads, policy keys or feature flags. Reversing an image that can no longer read current records can replace one incident with another.

For this release, both versions use the same durable format. The prior configuration is versioned and available. The operator reconciles the authoritative release manifest back to that pair and verifies the desired state. If an immutable prior revision contains the complete compatible pair, the platform’s approved rollback procedure can achieve the same result.

### Respect the recovered capacity

The first three recovered pods can sustain 300 attempts per second under test conditions. Sending 840 attempts per second to them would offer 2.8 times their sustainable rate. The gateway initially admits 240 per second, reserves capacity for in-flight status checks and gives remaining users a bounded queue or an honest retry response.

```mermaid
flowchart TD
    A[Stop further promotion] --> B{Compatible prior release?}
    B -->|Yes| C[Restore verified pair]
    B -->|No| D[Prepare compatible forward fix]
    C --> E[Test controlled checkout]
    D --> E
    E --> F{Outcome and capacity verified?}
    F -->|No| G[Hold admission and investigate]
    F -->|Yes| H[Expand traffic gradually]
    H --> I[Reconcile affected reservations]
```

The recovery lead tracks completed purchases, time remaining on reservations, processor submissions and the proportion of customers waiting. A zero error rate after rejecting most traffic would hide the residual outage.

### Reconcile the interval

Join attempts to reservation history and processor references. Separate genuine issuer declines from local verification failures. Correct the business classification in analytics so that merchant risk models do not interpret the outage as a sudden rise in suspicious buyers.

For a failed attempt without a processor submission, let the customer retry if the reservation is still valid. For submitted requests without a final response, resolve the existing operation. For expired reservations, follow the merchant’s replacement policy. Record the cost of any customer credits separately from the technical error count.

## 6. Make the next release earn traffic

The replacement pipeline creates a stable and a candidate cohort. Both receive the same versioned configuration contract. A routing layer assigns a controlled share of eligible requests to the candidate. The analysis job observes results by release and by payment path.

```mermaid
flowchart TD
    G[Traffic router] --> S[Stable release]
    G --> C[Candidate release]
    T[Controlled checkout] --> C
    S --> M[Outcomes by release and method]
    C --> M
    M --> A{Evidence sufficient?}
    A -->|No| H[Hold or abort]
    A -->|Yes| P[Increase candidate share]
    P --> G
```

The first gate checks the exact failure in this chapter. A valid controlled instruction must pass verification. The second gate compares completed eligible requests across cohorts. It checks volume, latency, unexpected technical failures and the first missing downstream step.

If telemetry disappears, the rollout holds. Silence can mean the candidate received no traffic, or a metrics exporter failed. Either explanation makes the candidate unproven.

### A canary can miss a whole payment method

Suppose a regional card method represents 0.2% of traffic and requests are independently sampled. With 500 candidate requests, the chance of observing zero examples of that method is approximately `0.998 ** 500`, or 36.8%. A large overall sample can leave a critical route almost untested.

The release owner adds targeted controlled cases and a minimum observation count by method. If the natural traffic rate is too low, an explicit operator decision is required. The owner also checks for assignment bias. A canary selected by merchant ID can contain only small merchants while the stable cohort handles every large merchant.

### Choose a strategy that preserves an escape route

| Strategy | Where it fits | Main exposure |
|---|---|---|
| Rolling update | Compatible changes with reliable local checks and gradual capacity replacement | Healthy old capacity disappears during rollout |
| Canary | A release can receive representative traffic in small increments | Sparse cohorts, biased samples and delayed failures complicate decisions |
| Blue-green | A fully provisioned old environment can remain available during cutover | Additional cost and shared-state compatibility across both versions |

Switching a blue-green Service selector does not instantly terminate every established connection. Keep the old pool alive through propagation and drain. A rollback to blue also needs data that blue can still interpret. No traffic strategy can reverse an already captured payment.

## 7. Hands-on lab A — Count successful orders during a rollout

Save the block as `release_gate.py` and run `python3 release_gate.py`. It uses deterministic synthetic requests. Each observation interval contains 1,000 checkout attempts, all eligible to proceed. The candidate accepts HTTP traffic but rejects every valid payment instruction.

The experiment compares four policies. The same faulty version is used for each policy. Only the observation and release decision change.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Result:
    candidate: int
    http_ok: int
    completed: int
    candidate_completed: int

def observe(percent, broken):
    candidate = 10 * percent
    routed = range(1000)
    finished = [i for i in routed if i >= candidate or not broken]
    return Result(candidate, 1000, len(finished),
                  sum(i < candidate for i in finished))

def decision(sample, telemetry=True):
    if not telemetry or sample.candidate < 50:
        return "hold"
    if sample.candidate_completed / sample.candidate < 0.99:
        return "abort"
    return "advance"

def run(weights, mode, broken=True):
    history = []
    for percent in weights:
        sample = observe(percent, broken)
        if mode == "http":
            action = "advance" if sample.http_ok == 1000 else "abort"
        else:
            action = decision(sample, telemetry=mode != "blind")
        history.append((percent, sample.completed, action))
        if action != "advance":
            break
    return history

rolling = run([25, 50, 75, 100], "http")
canary = run([5, 25, 50, 100], "business")
blind = run([5, 25, 50, 100], "blind")
healthy = run([5, 25, 50, 100], "business", broken=False)

for result in (rolling, canary, blind, healthy):
    print(result)

def lost(history):
    return sum(1000 - completed for _, completed, _ in history)

assert rolling[-1] == (100, 0, "advance")
assert lost(rolling) == 2500
assert canary == [(5, 950, "abort")]
assert lost(canary) == 50
assert blind == [(5, 950, "hold")]
assert decision(observe(1, False)) == "hold"
assert healthy[-1] == (100, 1000, "advance")
assert lost(healthy) == 0
print("PASS")
```

### Read the result carefully

The HTTP gate advances through complete business failure. The business gate interrupts the first stage after 50 failed attempts. The comparison assumes an immediate decision after each interval and immediate traffic restoration on abort. It excludes requests still in flight, propagation delay and the time required to replace capacity.

A hold stops the model’s next decision. In an actual release, a held candidate might keep receiving 5% of traffic indefinitely. Set a time limit on exposure and define when a hold will shift traffic back to stable. If there is positive evidence of a serious failure, abort directly.

The 99% threshold has a surprising property at 50 requests. A single failure produces 98% success and triggers an abort. That sensitivity may be justified for a deterministic synthetic transaction. Customer declines require a different denominator and a cohort baseline.

## 8. Hands-on lab B — Design the rollback rehearsal

Use a disposable test environment with synthetic orders. Provision a stable and candidate route and a processor simulator that records submitted operation IDs. Keep the stable route capable of handling the full test load.

| Intervention | Evidence to collect | Acceptance condition |
|---|---|---|
| Supply the old configuration shape to the new reader | Startup result and effective issuer source | Unsupported input fails before traffic admission |
| Return a valid instruction for an unexpected issuer | Verification outcome and submission count | The request fails safely and produces zero submissions |
| Disable candidate metrics | Promotion status and route weights | No further traffic increase, then bounded return to stable |
| Keep a connection open across rollback | Serving revision on each request | No new work reaches retired pods after the documented drain deadline |
| Lose a response after processor acceptance | Operation ID and processor journal | Status recovery returns the earlier result without a second submission |

Record the time between an injected failure and the last failed customer request. Separate detection, decision, routing and connection drain. If the routing step takes 40 seconds, a two-second analysis window alone will not deliver a five-second rollback.

Repeat with a healthy release. A gate that blocks every candidate has perfect failure containment and no deployment capability. Demonstrate that a correct release progresses under representative demand.

## 9. Five interview questions and model answers

### 1. How can a Deployment have zero unavailable replicas during complete downtime?

The controller counts availability using pod readiness and configured timing. A locally healthy process can reject every valid business operation. I would compare the readiness contract with the first failed business step and add independent release analysis using controlled requests.

### 2. Would you include the payment processor in the liveness probe?

I would avoid tying local restarts to a shared external outage. I would check local progress for liveness, validate required local state for readiness and monitor the external payment path separately. A failing processor needs controlled degradation and reconciliation.

### 3. Our canary received 5% of traffic without errors. Is promotion safe?

I would check the absolute request count, payment method coverage, assignment bias and completion of deferred work. I would also verify that candidate telemetry arrived. A rare payment path may have received no requests at all.

### 4. Why might rolling back the image make the outage worse?

The older image may expect different configuration fields, database columns or message formats. I would verify the complete compatible release bundle and examine effects already committed by the new version. If the older reader is unsafe, a compatible forward fix is preferable.

### 5. Which measure would you use to judge recovery?

I would measure completed eligible checkouts within their reservation deadline at normal admission volume. I would also track unresolved authorizations and expired reservations. A recovered HTTP success rate can coexist with customers still unable to purchase.

## 10. Closing the incident

The release team adds a deliberately incompatible configuration to its next rehearsal. The candidate exits before admission. In a second run, the candidate starts with a valid configuration but receives a mismatched test instruction. The controlled checkout catches the failure before a customer reaches it.

The incident review displays two lines against the same clock. One shows twelve available replicas. The other shows zero accepted checkouts. The gap between them defines the check the original release process lacked.

**Next chapter — An Entire Availability Zone Went Down.** Twelve healthy pods are spread across three zones. Why does losing one zone remove more than a third of the service?

## Technical references

- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [Canary strategy in Argo Rollouts](https://argo-rollouts.readthedocs.io/en/stable/features/canary/)
- [Blue-green deployments in Argo Rollouts](https://argo-rollouts.readthedocs.io/en/stable/features/bluegreen/)
