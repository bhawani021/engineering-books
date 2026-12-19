# Chapter 41 — Customers Reported an Outage Before Monitoring Did

*Distributed Systems Through Production Failures · Part 9 — Observability and Operational Failures*  
**Bhawani Shanker**

At 07:42 the first support ticket arrives. The payroll administrator has twelve minutes left to approve a salary file. The portal shows her company name, the amount and a blue button. She presses **Approve**. The button changes to a spinner and stays there.

At 07:45 the incident manager asks for the availability number.

“99.99%.”

“Does that include the administrator who just called us?”

The dashboard owner opens the query. It starts with the number of requests received by the approval API. The administrator’s request never reached that API.

This chapter opens Part 9 with a fictional payroll incident. The service levels, timelines and measurements are examples. The design problem is deciding where to count a business attempt, how to determine its outcome and what to do when the evidence itself disappears.

## 1. Draw the boundary around the customer’s task

A payroll administrator signs in, reviews an uploaded salary file and confirms an approval. The portal requests an approval challenge through a public gateway. The browser submits a signed response to the approval API, which records an authorization and returns a receipt.

An earlier version of the portal attempted the approval in one HTTP call. Monitoring still measures that final call. The challenge step was added later.

```mermaid
flowchart TD
    U[Payroll administrator] --> P[Browser portal]
    P --> G[Public gateway]
    G --> C[Approval challenge]
    C --> B[Browser confirms challenge]
    B --> A[Approval API]
    A --> L[(Approval ledger)]
    A --> R[Receipt shown to customer]
    A -. Request metrics .-> D[Availability dashboard]
```

The dashboard can answer whether requests reaching the final API return a particular HTTP status. It has little to say about failed challenge creation, a browser that never submits the response or a receipt that arrives after the customer gives up.

### A change outside the existing signal

A gateway policy update removes a required response header for one group of customer origins. The browser receives a response from the challenge route but refuses to expose it to the portal script. The request is visible at the gateway. The application never receives a usable challenge.

The portal’s error path sends a diagnostic event through the same affected route. That event also disappears. The screen does not return to a usable state.

A command-line test of the URL returns HTTP 200. A browser visiting a different origin completes the entire workflow. Neither test contradicts the administrator’s recording.

### Why the approval cutoff changes the response

The payroll operator owes customers a decision before a processing window closes. Recovering the button after the cutoff may restore technical availability while leaving employees without an on-time salary payment.

The incident lead asks for three counts. How many administrators attempted approval? How many files have durable approval records? How many approved files entered the processing window? A single HTTP availability metric cannot answer all three.

## 2. Reconstruct the missing attempts

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 07:38 | New gateway policy reaches one origin group | Existing service probes stay green |
| 07:42 | First payroll administrator contacts support | Preserve a browser recording and file reference |
| 07:45 | API dashboard reports 99.99% success | Compare ingress stages with completed approvals |
| 07:47 | Gateway challenges remain steady while final submissions fall | Reproduce with an affected browser origin |
| 07:49 | A controlled account reproduces the inaccessible challenge | Restore the previous gateway policy for the group |
| 07:51 | Receipts appear in browser verification runs | Prioritize customers with the nearest cutoff |
| 07:54 | The first customer’s processing window closes | Confirm the file entered the intended run |
| 08:07 | Approval volumes recover across origin groups | Reconcile late and unresolved files |

The team records 07:38 as the onset after examining the deployment and attempt data. Detection occurred at 07:42 when support received the first useful report. The alerting system did not detect this incident. Reporting a four-minute automated detection time would hide the work done by the customer.

### Follow a single reference

The portal creates a random journey ID when the administrator starts approval. In this example a separate edge event records the start before the browser calls the challenge route. The gateway forwards the ID to downstream services. A duplicate click during the same displayed attempt retains the ID.

```text
07:42:02.010  journey=J91  action=approve_started      origin_group=partners
07:42:02.091  journey=J91  action=challenge_response  status=200
07:42:04.010  journey=J91  action=receipt_deadline    matched=false
07:42:05.407  journey=J92  action=approve_started      origin_group=direct
07:42:05.881  journey=J92  action=receipt_displayed    ledger_match=true
```

The deadline row comes from an independent evaluator that looks for missing completions. It was available in an offline analytics pipeline during the incident. No one had connected that evidence to the on-call decision.

The incident team checks that the gateway has not logged a salary amount, account number or challenge token. A journey identifier can still become sensitive when joined to other records. The team restricts access and defines retention before adding another event stream.

## 3. Compute the number the customer would recognize

Consider a closed cohort of 10,000 eligible approval attempts. Enough time has passed to observe the agreed deadline and collect events within their allowed delay. We know the following from a reconstruction.

| Stage | Distinct journeys reaching this stage | Loss from previous stage |
|---|---:|---:|
| Approval started | 10,000 | — |
| Browser obtains a usable challenge | 9,500 | 500 |
| Approval API receives a valid submission | 9,500 | 0 |
| API returns a successful response | 9,499 | 1 |
| Matching receipt displayed within two seconds of start | 9,470 | 29 |

The original service dashboard reports 9,499 divided by 9,500, approximately 99.9895%. Rounded to two decimal places it shows 99.99%. A monitoring rule looking for more than 1% API errors never fires.

The customer experienced 9,470 timely approvals from 10,000 starts. That is 94.70%. Of 530 journeys outside the target, 500 never acquired a usable challenge. Asking the API team to optimize the final database transaction would leave most of the incident intact.

```mermaid
flowchart TD
    S[10000 eligible starts] --> C[9500 usable challenges]
    S --> F[500 missing challenges]
    C --> H[9499 successful API responses]
    C --> E[1 API failure]
    H --> T[9470 timely receipts]
    H --> L[29 late or missing receipts]
```

### Why the arithmetic needs identifiers

One administrator clicks twice. A network library retries the submission. Two servers log a response after an internal handoff. Counting raw log lines can produce more completions than starts.

The journey ID groups transport attempts for the same visible action. A separate file ID and approval version identify the business operation. The same administrator can make a genuine second attempt after seeing an explicit failure. That should count as another journey while still referring to the original approval instruction.

The service team uses journey outcomes to measure usability. Operations uses file identities to investigate missing or duplicate business effects. Reusing one identifier for both purposes makes at least one report misleading.

### What remains invisible?

A browser that cannot load the portal never creates the journey event. An event recorded only on the gateway excludes a client that cannot resolve the gateway name. A scheduled synthetic run represents a probe, not a population of real payroll administrators.

The team publishes the measurement boundary explicitly. It combines customer attempts, independently located browser tests and volume comparisons. It does not add a failed synthetic request to the customer denominator. The two observations have different sampling processes.

## 4. Write the service-level objective

A service-level indicator (SLI) measures a chosen outcome. A service-level objective (SLO) sets the target for that indicator over a defined period. The value of the exercise comes from deciding exactly what counts before the next outage.

### The approval agreement

| Decision | Definition used in this example |
|---|---|
| Population | Authenticated, authorized starts for files already validated as eligible for approval |
| Beginning | Administrator activates approval and the independent start event is recorded |
| Good outcome | Matching durable approval and matching displayed receipt within two seconds |
| Time window | Rolling 30 days, grouped by start time |
| Target | At least 99.9% good journeys |
| Exclusions | Marked test traffic and attempts known to be ineligible before the action |
| Missing terminal evidence | Count as outside target after the deadline and ingestion allowance, subject to an independent coverage check |
| Separate business measure | Eligible files that entered their intended payroll run before cutoff |

This is a deliberately strict objective for the example. A real product might measure a timely, correct decline as a good service response for a different population. The key is to decide whether the indicator describes technical responsiveness, successful approval or the completion of a payroll run.

An engineer proposes excluding attempts without a valid challenge. That would remove the exact customers the service failed. Eligibility must be determined independently of the success of the step under investigation.

### Close cohorts before calculating

At 07:50:00, an attempt that started at 07:49:59.800 still has 1.8 seconds to complete. An evaluator that marks it bad immediately will manufacture a burst of errors whenever traffic rises.

Suppose the completion deadline is two seconds and telemetry can arrive up to 30 seconds late. At 07:50:00, the evaluator can finalize starts through 07:49:28 under that assumption. It keeps more recent starts pending, tracks late arrivals and recomputes historical reports according to a documented correction policy.

Use one clock domain for the elapsed time where possible. A browser can measure elapsed time with a monotonic clock. The durable match can be verified independently. Subtracting an unsynchronized server timestamp from a client wall-clock reading can turn a slow action into a negative duration.

### Separate slow from wrong

The 29 late or missing receipts need an additional classification. If the ledger shows a completed approval, support should provide its existing state. If the ledger has no approval, the customer may still need a safe opportunity to complete the workflow. An incident report can mark both attempts outside the two-second target while choosing different recovery actions.

## 5. Decide when someone should wake up

For a 99.9% objective, the allowed bad fraction is 0.001. In a 30-day window containing exactly 10 million eligible attempts, the error budget is 10,000 bad journeys.

The reconstructed 530 bad journeys use 5.3% of that budget. The bad fraction during the incident cohort is 0.053. Dividing by 0.001 gives a **burn rate of 53**. The two numbers use different denominators. One describes how much of a particular window’s allowance was consumed. The other describes how quickly errors are arriving relative to the target fraction.

### Combine short and long windows

Imagine an on-call rule requiring a burn rate above 14.4 in both a one-hour and a five-minute window. Under uniform traffic, maintaining a 14.4-fold burn for one hour consumes 2% of a 30-day budget. The arithmetic is 14.4 divided by 720 hours.

A short window asks whether the problem is still active. The longer window asks whether enough damage has accumulated. A separate slower rule can catch a smaller sustained regression. Payroll traffic is heavily concentrated near deadlines, so the team also counts actual bad journeys and remaining time to cutoff.

| Window | Eligible | Bad | Bad fraction | Burn rate |
|---|---:|---:|---:|---:|
| Last hour | 30,000 | 540 | 1.80% | 18 |
| Last five minutes | 10,000 | 530 | 5.30% | 53 |
| Five minutes after recovery | 8,000 | 4 | 0.05% | 0.5 |

The first two windows qualify. Once the recovery window replaces the short observation, the old long-window score alone should not continue to page for an actively failing service. The team still tracks the error budget already spent.

### Instrument finalized outcomes

The evaluator increments a counter once for each closed journey. Its labels describe a bounded set of outcomes, origin groups and regions. It keeps raw journey IDs in an appropriately controlled store for investigation.

```promql
sum by (region) (
  rate(approval_journeys_total{outcome="bad"}[5m])
)
/
sum by (region) (
  rate(approval_journeys_total[5m])
)
```

This example assumes exactly two outcomes, good and bad, and that the exporter initializes both series. It approximates recent finalization activity. If the evaluator catches up after a backlog, finalization time can diverge from customer event time. Keep the start-time cohort report for the formal SLO.

Apply the rate calculation to each counter before aggregation so the individual resets remain visible. If the denominator is zero, the ratio cannot establish success. A missing series also needs a separate signal.

```promql
absent_over_time(approval_evaluator_heartbeat{region="west"}[3m])
```

This checks for the absence of samples for a specified region. If the exporter continues to expose an old timestamp, samples still exist. In that case compare the timestamp value with the current time. Check the inventory of expected regions so that the disappearance of one is visible even when the others continue exporting.

## 6. Restore the workflow and verify the cutoff

The incident commander assigns separate owners for customer recovery, gateway repair and measurement. The gateway operator compares the previous and current response headers from an affected browser origin. The repair reinstates the approved narrow policy. Broadly allowing unrelated origins would introduce an avoidable access risk.

The team confirms the response is readable in a real browser, submits a protected test approval and verifies its receipt. A second operator checks that the existing access restrictions still hold for an origin that should be denied.

### Reconcile what happened during the gap

| File state | Recovery action |
|---|---|
| Durable approval and scheduled processing confirmed | Display the recorded receipt and processing status |
| Approval recorded but processing enrollment missing | Repair enrollment through the supported workflow and verify uniqueness |
| Eligible file without approval | Contact the authorized administrator and offer a safe retry |
| Deadline passed | Escalate to payroll operations for the agreed late-processing procedure |
| Evidence incomplete | Keep an explicit pending case with an owner and a review time |

Repairing the portal cannot grant approval on behalf of the administrator. The team uses the original file version and the business authorization record. A successful synthetic approval after recovery cannot substitute for a missing customer decision.

```mermaid
flowchart TD
    A[Affected file] --> B{Durable approval?}
    B -->|Yes| C{In intended payroll run?}
    C -->|Yes| D[Return receipt and status]
    C -->|No| E[Investigate enrollment]
    B -->|No| F{Approval window open?}
    F -->|Yes| G[Invite authorized retry]
    F -->|No| H[Escalate missed cutoff]
    B -->|Unknown| I[Hold for reconciliation]
```

At 07:53 the first administrator obtains her receipt. The payroll team independently verifies that the accepted file entered the 07:54 processing run. That final check closes her support case.

## 7. Make the blind spot observable

A lightweight public probe tests DNS, transport and HTTP response properties from outside the service network. A browser runner exercises the actual approval journey from each supported origin group. A separate data check matches approvals with the expected processing run.

```mermaid
flowchart TD
    R[Customer start events] --> E[Journey evaluator]
    L[Ledger and receipt evidence] --> E
    E --> B[Bad fraction and budget burn]
    S[External browser checks] --> J[Origin-specific journey results]
    H[Evaluator heartbeat and ingest delay] --> C[Coverage alarm]
    B --> O[On-call decision]
    J --> O
    C --> O
    F[Payroll run membership] --> P[Cutoff exception queue]
```

The external runner uses a dedicated synthetic tenant with a marked, nonpayable file. It checks the correct file version, the displayed receipt and the expected test ledger state. A guard prevents the fixture from entering a real salary run. The team rotates credentials through a controlled process and distinguishes fixture failures from user failures.

An HTTP prober such as Prometheus Blackbox Exporter can verify an endpoint without executing the application’s browser workflow. It is useful for isolating a network problem. A browser-specific restriction still needs a test that observes what the script can read.

### Avoid trusting the monitor blindly

The runner sends a completion heartbeat through a path separate from the gateway under test. The operations team deliberately stops one runner during a drill. It expects a coverage warning, not a row of successful checks. A second drill breaks the gateway only for the partner origin. The direct-origin check should remain green while the partner test fails.

If a synthetic path fails but customers continue to succeed, investigate the fixture, test credentials and network vantage point. If customers fail but the fixture succeeds, check whether its identity bypasses a policy or exercises a different route.

## 8. Hands-on lab — Rebuild the denominator

Save the following program as `journeys.py` and run `python3 journeys.py`. The model generates one row per eligible start and a set of events for journeys that advance. Some telemetry records arrive twice. The evaluator uses identities to keep them from inflating the result.

```python
from collections import Counter

started = set(range(10000))
events = []
for j in sorted(started):
    if j < 500:
        continue
    events.append((j, "api_received", 250))
    if j == 500:
        continue
    events.append((j, "api_ok", 400))
    receipt_ms = 2600 if j < 530 else 900
    events.append((j, "receipt", receipt_ms))
    if j % 10 == 0:
        events.append((j, "receipt", receipt_ms))

received = {j for j, step, _ in events if step == "api_received"}
successful = {j for j, step, _ in events if step == "api_ok"}
displayed = {j for j, step, ms in events
             if step == "receipt" and ms <= 2000}
ledger = set(successful)
good = started & ledger & displayed

classification = Counter()
for j in started:
    if j not in received:
        classification["missing_challenge"] += 1
    elif j not in successful:
        classification["api_failure"] += 1
    elif j not in good:
        classification["late_or_missing"] += 1
    else:
        classification["good"] += 1

def burn(bad, total):
    if total == 0:
        return None
    return (bad / total) / 0.001

def alert(long_view, short_view):
    scores = [burn(*view) for view in (long_view, short_view)]
    if None in scores:
        return "insufficient evidence"
    return "page" if min(scores) > 14.4 else "observe"

print(f"API success: {len(successful)/len(received):.2%}")
print(f"Journey success: {len(good)/len(started):.2%}")
print(classification)
assert classification == {"missing_challenge": 500, "api_failure": 1,
                          "late_or_missing": 29, "good": 9470}
assert sum(step == "receipt" for _, step, _ in events) > len(started)
assert alert((540, 30000), (530, 10000)) == "page"
assert alert((540, 30000), (4, 8000)) == "observe"
assert alert((540, 30000), (0, 0)) == "insufficient evidence"
print("PASS")
```

The raw receipt count exceeds the number of eligible starts even though 530 journeys miss the objective. Counting log entries would create an impossible success rate. Distinct identifiers make the arithmetic meaningful.

The lab assumes that the independent start inventory is complete and that every API success has a matching ledger record. These are test inputs. A production evaluator should check those assumptions continuously.

### Three practical exercises

1. **Break the ledger match.** Remove one timely journey from the ledger set. Add a distinct category for a displayed receipt without a durable approval. Decide whether that inconsistency deserves a separate immediate alert.
2. **Lose the start signal.** Remove the first 500 starts as well as their downstream events. The journey ratio improves. Add an independent count of eligible actions at the browser boundary and detect the gap.
3. **Simulate the quiet hour.** Give a region one eligible attempt and one failure. The burn rate is extreme. Design a decision that combines attempted volume, repeated external checks and proximity to the next payroll deadline.

## 9. Five interview questions and model answers

### 1. How can an API be 99.99% available during a customer outage?

The denominator can exclude the customers who failed earlier in the workflow. I would compare eligible starts, successful intermediate steps, API responses and timely business confirmations. A change in the ratio of submissions to starts can reveal a missing step even when API errors remain low.

### 2. What should count as a good approval?

For this workflow I would require a durable authorization for the right file version and a matching receipt visible within the agreed time. I would track processing before the payroll cutoff separately. I would define eligibility before the risky step so a failed challenge cannot remove a customer from the denominator.

### 3. When should an error budget cause a page?

I would compare the observed bad fraction with the allowed fraction over short and long windows, then check the volume and operational urgency. A sustained fast burn justifies immediate action. A deadline-sensitive payroll failure may also need intervention before a statistical threshold is reached.

### 4. How would you monitor a service with very little traffic?

I would combine independent synthetic journeys with direct evidence from the small number of real operations. I would distinguish an idle period from a failed evaluator and check the health of the fixtures. A missing result is an uncertainty that needs a separate response.

### 5. How would you test the monitors themselves?

I would interrupt one customer path while keeping the final API healthy, stop an exporter and deliberately expire a synthetic credential in a controlled environment. Each exercise should produce a distinct diagnosis and reach the correct owner within the intended detection time.

## 10. Closing the incident

The support ticket remains in the post-incident report as the first useful signal. The team replays the incident through the revised monitors and confirms that a partner-origin failure is visible before the first customer call.

Several new alerts fire in the rehearsal. They describe the challenge, the missing receipt, the volume drop and the deadline risk. Four teams receive pages for the same failed step.

**Next chapter — Thousands of Alerts Hid the Actual Problem.** Once the system can see a failure, it still has to decide who should act.

## Technical references

- [Google SRE Workbook — Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google SRE Workbook — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
- [Prometheus — Blackbox Exporter](https://github.com/prometheus/blackbox_exporter)
- [Prometheus — Query functions and missing samples](https://prometheus.io/docs/prometheus/latest/querying/functions/)
