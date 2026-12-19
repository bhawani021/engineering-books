# Chapter 42 — Thousands of Alerts Hid the Actual Problem

*Distributed Systems Through Production Failures · Part 9 — Observability and Operational Failures*  
**Bhawani Shanker**

At 02:13 the on-call engineer acknowledges a connection timeout. Before she can open its dashboard, another notification covers the first. Her phone stops vibrating briefly at 02:15. The paging provider has started rate limiting the integration.

At 02:21 a settlement operator calls. “Did anyone see the ledger mismatch?”

Someone did. It was notification number 1,347.

The team has a real dependency outage, a separate financial exception and thousands of messages that make the two difficult to distinguish. The fastest way to silence the phone would also hide the exception.

This fictional incident examines how a monitoring system turns observations into interruptions. The counts, services and times are illustrative. The labs use a small routing model and an Alertmanager policy fragment to test which signals reach a human.

## 1. Every team followed the same template

A platform team provides a standard service template. It includes a dashboard, an alert for dependency timeouts and an alert for an open circuit breaker. Service owners add an on-call destination and deploy it with their application.

Twenty-five services use the same customer identity dependency in the east region. Each service has 40 application instances. Every instance reports both conditions separately. Highly available monitoring replicas evaluate the same rules.

```mermaid
flowchart TD
    I[Identity service east] --> S[25 calling services]
    S --> P[1000 application instances]
    P --> T[Dependency timeout alerts]
    P --> C[Open circuit alerts]
    T --> N[Notification router]
    C --> N
    L[Ledger integrity check] --> N
    N --> O[Shared paging integration]
```

When one instance loses a connection, the owning team receives a specific symptom and can compare the instance with its peers. When identity fails across a region, the template asks a thousand instances to announce the same dependency failure.

### Count the objects separately

A metric sample is a measurement. A rule evaluates samples and can produce one alert instance per resulting label set. A notification can contain several alert instances. A paging provider may merge notifications into incidents, route them to multiple people or retry a failed delivery.

That vocabulary matters during an incident. A drop in notifications might come from successful grouping. It might also come from a provider refusing messages. Only one of those is an improvement.

| Object | Example |
|---|---|
| Observation | Instance 17 timed out on 34 identity calls during a measurement window |
| Alert instance | DependencyTimeout for a particular service, instance and region |
| Notification group | All identity timeouts assigned to one owner in east |
| Human task | Restore identity capacity in east and verify caller recovery |
| Business exception | Stop settlement for a batch with an unexplained ledger difference |

The last two rows require different actions. The teams do not want a single notification for everything occurring at 02:13.

## 2. Reconstruct the alert storm

A routine change reduces the connection allowance on the east identity datastore. A large portion of identity requests now queue behind a small set of active connections. Callers hit their deadlines, then open their circuit breakers.

The settlement exception originates in a separate import. One previously approved adjustment is absent from an outbound file. Its first detection happens during the identity outage. It has no technical dependency on identity.

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 02:11 | East identity datastore reaches its new connection ceiling | Inspect pool waits and the effective limit |
| 02:12 | Callers begin timing out and opening circuits | Service-specific rules start firing |
| 02:13 | Notifications arrive faster than responders can read them | Establish one incident channel and a coordinator |
| 02:14 | A settlement control reports a batch imbalance | Its notification enters the same overloaded path |
| 02:15 | Paging integration reports rejected deliveries | Contact critical owners through an independent channel |
| 02:17 | Responders confirm the common east dependency | Temporarily silence only the matched derivative symptoms |
| 02:21 | Settlement operator reaches the incident coordinator | Hold the affected batch and assign a finance incident lead |
| 02:24 | Identity connection allowance is restored | Verify requests and callers recover independently |
| 02:33 | Remaining alerts reveal one caller with a stuck pool | Open a focused investigation after the shared fault clears |

### The arithmetic behind the flood

Twenty-five services multiplied by 40 instances gives 1,000 callers. Two firing rules per caller give 2,000 distinct symptom alerts. The two monitoring replicas also attach different replica labels to the messages they send.

The notification route groups by all the labels, including instance and replica. The initial wave can therefore produce 4,000 separate symptom notifications. Add retransmissions, resolved messages and any downstream escalation and the provider’s delivery log can show an even larger number.

This example assumes both monitoring replicas send complete sets and the receiver treats those label sets separately. A correctly integrated high-availability monitoring setup can deduplicate matching alerts. Running two evaluators alone does not ensure that downstream identities agree.

### A human capacity calculation

If opening and judging one notification takes five seconds, a single responder needs more than five hours to inspect 4,000 messages individually. A human cannot keep up by reading faster.

The coordinator asks for a view grouped by dependency, region and action. The settlement mismatch appears immediately because it has no identity dependency and calls for a hold rather than a service repair.

## 3. Investigate the monitoring pipeline

### Step 1 — Establish an independent view of impact

Check the customer journey, failed business operations and critical deadlines before trusting the alert count. A failed notification path can make a growing incident appear quieter. During this incident the team checks sign-in completion from an external client, customer approval starts and the settlement control report.

Record the time of the earliest customer impact, the first useful detector, the first delivered page and the first owner acknowledgement. These are four different clocks. Their differences reveal whether detection, routing, delivery or response caused the delay.

### Step 2 — Compare label sets from both replicas

The team captures a representative pair from the stream before downstream grouping.

```text
alertname=DependencyTimeout env=prod region=east service=orders
dependency=identity instance=orders-17 replica=monitor-a severity=page

alertname=DependencyTimeout env=prod region=east service=orders
dependency=identity instance=orders-17 replica=monitor-b severity=page
```

The only difference is the replica. The operator confirms both systems observe the same logical cluster and use equivalent rule definitions. Removing the replica label from the alerts sent to the common router can then give them the same identity. Keep the replica information available for diagnosing the monitoring systems themselves.

A similarly named label might identify two genuinely distinct source clusters. Dropping it without reviewing the source model could merge unrelated production events. Verify equality with real samples before changing the label policy.

### Step 3 — Identify labels that change during an incident

An earlier alert placed the observed latency in a label named `current_ms`. Each change to that number created a fresh identity. A sustained condition looked like a sequence of new alerts. If a rule needs to remain active for a minimum time, constantly changing labels can also prevent it from reaching the firing state.

Move the changing value to an annotation or a linked query. Keep labels for stable routing and grouping dimensions. Application request IDs, customer references and detailed error strings belong in appropriately protected diagnostic systems.

### Step 4 — Find the service that can change the outcome

The first timeout arrived from the orders service. That makes orders the earliest visible caller, not necessarily the cause.

The team overlays caller failures with the identity service’s own request queue, successful lookups and datastore utilization. Identity reports a jump in acquisition time while the downstream datastore reports a lower active connection ceiling. A controlled lookup fails through identity without passing through orders.

```mermaid
flowchart TD
    L[Reduced datastore connection allowance] --> W[Identity workers wait]
    W --> T[Caller deadlines expire]
    T --> C[Caller circuits open]
    C --> J[Customer sign-in fails]
    F[Missing adjustment in import] --> M[Ledger mismatch]
    M --> B[Settlement batch held]
```

The shared origin explains the caller symptoms. The ledger mismatch remains outside that explanation. An incident timeline can contain two causal chains, even when all the notifications share a destination.

## 4. Contain the flood safely

### Protect the people responsible for distinct decisions

The incident commander assigns an identity lead, a customer-impact lead and a settlement lead. One coordinator watches the notification pipeline and tracks acknowledgements. A backup contact path bypasses the rate-limited integration.

A temporary silence has a narrow match, a named owner, a reason and an expiration. In this case it covers only production east identity caller timeout and circuit symptoms. It excludes data-integrity alerts, deadline alerts, the customer journey and other regions.

Before applying it, the coordinator previews the matched instances. She compares a known derivative timeout, the ledger alert and a west-region example. Only the first should match. The team keeps the suppressed instances searchable.

### Restore the dependency

The datastore owner verifies the previously accepted allowance against current capacity before restoring it. Caller owners reduce concurrent retries and observe how open circuits return to service. Reopening every connection simultaneously could recreate an overload at the restored ceiling.

The shared condition clears at 02:24. The team removes the temporary silence and looks for callers that still have high error rates. One worker pool remains exhausted because its recovery path retained failed connections.

That remaining symptom deserves attention. The shared outage explained its onset. It did not guarantee its recovery.

### Protect the financial exception

The settlement owner checks the batch identity, control totals, adjustment source and cutoff. The team pauses the affected file, confirms it has not been accepted downstream and regenerates it through the approved workflow. It compares each adjustment reference and the final total before release.

A reduced alert count would offer no evidence that the missing adjustment had been restored. The operator records a separate resolution and receipt for the batch.

## 5. Decide what should interrupt a human

A useful page identifies a time-sensitive decision and an owner who can make it. The redesign begins with an action inventory. The team reviews each existing rule against the last three incidents and asks what action a responder took because of it.

| Condition | Destination | Expected action |
|---|---|---|
| Sustained identity lookup failure in east | Identity on-call | Restore or isolate the regional dependency |
| Customer sign-in budget burning rapidly | Journey owner | Confirm impact, coordinate mitigation and communication |
| One caller instance with elevated timeout rate | Diagnostic view | Compare with siblings and inspect a sample |
| Caller service still unavailable after dependency recovery | Caller on-call | Repair its local recovery path |
| Ledger total differs from settlement instruction | Settlement on-call | Hold the affected release and reconcile |
| Paging delivery rejected | Monitoring on-call through a separate path | Restore delivery and identify missed critical notifications |

Some rules lose their paging destination. Their diagnostic value remains. A responder investigating a regional failure may still need the complete list of affected instances.

### Grouping and inhibition solve different problems

Grouping bundles related alert instances into one message. Inhibition suppresses selected notifications while a stronger matching alert is active. Deduplication handles repeated observations of the same alert identity. A silence is an explicit temporary policy for matching alerts.

```mermaid
flowchart TD
    A[Alert instances from replicas] --> D[Normalize verified replica labels]
    D --> I{Covered by active source alert?}
    I -->|Yes| V[Retain in diagnostic view]
    I -->|No| G[Group by ownership and scope]
    G --> P[Deliver action to responsible team]
    P --> K{Delivery acknowledged?}
    K -->|No| F[Escalate through independent channel]
    K -->|Yes| R[Track response and resolution]
```

This diagram describes the intended decision process. The order in which a particular router implements these operations can differ. Test the behavior at the receiver, including what happens when the source alert arrives late or resolves first.

### Preserve enough scope

Grouping by instance produces one notification per instance. Grouping every production failure under the label `prod` can mix unrelated responsibilities. In this design the routing destination is selected by ownership, then the message groups by environment, region, alert type and service. A separate diagnostic view aggregates by dependency.

The team also needs a useful summary. One message containing 2,000 raw lines can be as difficult to interpret as 2,000 individual messages. The message shows the number of affected services, the earliest observation, a small sample and a link to the complete set.

## 6. Test a concrete notification policy

The following Alertmanager configuration fragment shows a narrowly scoped inhibition rule. It belongs inside a reviewed configuration with suitable routes and receivers. The standalone fragment does not deliver notifications.

```yaml
inhibit_rules:
  - source_matchers:
      - 'alertname="IdentityUnavailable"'
      - 'env="prod"'
      - 'region=~".+"'
      - 'dependency="identity"'
    target_matchers:
      - 'alertname=~"DependencyTimeout|CircuitOpen"'
      - 'env="prod"'
      - 'region=~".+"'
      - 'dependency="identity"'
    equal: ["env", "region", "dependency"]
```

A source in east can suppress identity dependency timeout and circuit notifications in east. A west alert does not match the equal-region condition. A settlement mismatch has a different alert name. Both sides explicitly require a nonempty region.

The nonempty check matters because Alertmanager can treat a missing label and an empty label as equivalent for equality. An inhibition policy that relies on labels absent from both sides can cover a much larger population than intended. Route malformed alerts for review and validate mandatory labels during rule testing.

### Timing changes the outcome

A Prometheus rule can require a condition to remain active for a configured period before firing. Alertmanager can wait briefly when a new group arrives. This gives related alerts and an inhibiting source time to arrive before the first notification. Additional group changes and repeat notifications use separate timing controls.

Consider a regional dependency that is evaluated every 30 seconds and requires one minute of sustained failure. A caller can fire immediately. A 15-second initial group wait may expire long before the source becomes active.

Do not lengthen all notification waits until the noise disappears. That would also delay an urgent settlement hold. Give critical independent events a route with appropriate timing. For repetitive per-instance diagnostics, reducing the need to page at the source often works better than trying to suppress every late arrival.

### Build an actionable notification

```text
Production east | Identity lookups failing | First observed 02:11 UTC
Impact: 25 services affected, successful sign-ins below target
Decision: restore identity capacity or activate approved regional fallback
Owner: identity primary on-call
Evidence: regional lookup dashboard, datastore pool timeline, caller list
Check next: restore successful lookups and verify caller recovery
```

The message states an action and an owner while leaving diagnostic details accessible. It avoids declaring a root cause based solely on an alert label. The underlying capacity change is confirmed separately in the incident record.

## 7. Hands-on lab — Make suppression prove its boundaries

Save the following program as `alert_replay.py` and run `python3 alert_replay.py`. It builds two monitoring replicas, 2,000 distinct caller symptoms and four additional conditions. The independent west symptom represents a fault in a separate region.

The program models a single evaluation snapshot. It does not emulate Alertmanager’s delivery timers, persistence or high-availability protocol. Every assertion represents a property the team expects its real routing configuration to preserve.

```python
from collections import defaultdict
from dataclasses import dataclass

@dataclass(frozen=True)
class Alert:
    name: str
    region: str
    service: str
    dependency: str
    instance: str
    owner: str
    env: str = "prod"

symptoms = {"DependencyTimeout", "CircuitOpen"}
callers = {
    Alert(rule, "east", f"svc-{svc}", "identity", f"host-{host}", "apps")
    for svc in range(25) for host in range(40) for rule in symptoms
}
source = Alert("IdentityUnavailable", "east", "identity",
               "identity", "region", "identity")
journey = Alert("SignInBurn", "east", "portal",
                "identity", "region", "journeys")
ledger = Alert("LedgerMismatch", "east", "settlement",
               "ledger", "batch-7", "finance")
west = Alert("DependencyTimeout", "west", "orders",
             "identity", "host-3", "apps")

# The monitor identity is deliberately outside the normalized label set.
active = callers | {source, journey, ledger, west}
incoming = [(replica, a) for replica in ("a", "b") for a in active]
unique = {a for replica, a in incoming}
assert len(incoming) == 4008 and len(unique) == 2004

def route(alerts):
    covered = {(a.env, a.region, a.dependency) for a in alerts
               if a.name == "IdentityUnavailable" and a.region
               and a.env == "prod" and a.dependency == "identity"}
    hidden = set()
    groups = defaultdict(set)
    for a in alerts:
        scope = (a.env, a.region, a.dependency)
        if a.name in symptoms and scope in covered:
            hidden.add(a)
            continue
        key = (a.owner, a.env, a.region, a.name, a.service)
        groups[key].add(a)
    return hidden, groups

hidden, groups = route(unique)
visible = set().union(*groups.values())
assert hidden == callers
assert visible == {source, journey, ledger, west}
assert len(groups) == 4
print("Incoming, distinct, inhibited, groups:",
      len(incoming), len(unique), len(hidden), len(groups))

# If the source resolves first, inspect any surviving symptoms.
stuck = Alert("DependencyTimeout", "east", "svc-4",
              "identity", "host-6", "apps")
hidden, groups = route({stuck, ledger})
assert not hidden and len(groups) == 2

# A missing scope cannot be used to infer a safe relationship.
unknown = Alert("DependencyTimeout", "", "orders",
                "identity", "host-7", "apps")
assert unknown not in route({unknown, source})[0]

# Compare with the dangerous rule "hide everything in east".
unsafe = {a for a in unique if a.region == "east" and a != source}
assert ledger in unsafe and journey in unsafe
print("PASS")
```

### Read the counts

There are 4,008 incoming observations and 2,004 distinct alert instances after normalizing replica identity. The 2,000 derivative caller symptoms remain available but do not notify a human in the presence of the matching source. Four distinct actions remain.

Run the same routing function against `unique - {source}`. Without the source, the east symptoms create 50 groups, one for each service and rule combination. Three other groups remain. That is fewer than 2,003 notifications, but it can still overwhelm responders. The design review now has a concrete reason to move isolated instance symptoms to a diagnostic destination.

### Three practical variations

1. **Add a second dependency.** Create a timeout for the orders service talking to inventory in east. Verify that the identity alert cannot hide it. Check whether the notification summary needs to distinguish two dependencies on the same service.
2. **Remove the region.** Construct a source and target with empty region values. Drop the guard in the source selection and observe the unsafe match. Restore the guard and add a test for an absent label in the actual routing system.
3. **Replay time.** Deliver the caller alerts at second zero and the source at second 45. Compare a 10-second initial group wait with 60 seconds. Give the settlement alert an independent five-second decision deadline.

## 8. Measure the people and the pipeline

The platform replays a controlled incident through a test receiver before changing the production policy. It verifies that the settlement owner receives a distinct notification even while east callers are suppressed. It then drops the source while retaining one failed caller.

```mermaid
sequenceDiagram
    participant D as Drill driver
    participant R as Notification router
    participant I as Identity owner
    participant F as Settlement owner
    D->>R: East identity outage and caller symptoms
    R->>I: Regional recovery action
    D->>R: Independent ledger exception
    R->>F: Hold batch seven
    F-->>D: Acknowledge and confirm hold
    D->>R: Clear identity and retain one caller
    Note over D,R: Verify the remaining symptom is visible
```

The team measures time to first actionable acknowledgement, pages per incident, independent exceptions missed, rejected notifications and alerts still active after dependency recovery. A sharp reduction in pages is useful only when the other measures remain acceptable.

A separate end-to-end test sends a marked notification through the production delivery path to a controlled receiver. An independent watcher checks that it arrived. A monitoring system that reports its own delivery failure exclusively through the failing channel has a circular dependency.

## 9. Five interview questions and model answers

### 1. A thousand alarms fire in a minute. What do you do first?

I would establish customer impact and critical business deadlines through independent evidence. I would assign a coordinator, group symptoms by scope and verify whether the paging provider is delivering messages. I would preserve a separate route for urgent integrity or safety decisions.

### 2. Why can two monitoring replicas produce duplicate pages?

The outgoing label sets may differ by replica. I would compare observations for the same logical source and normalize only labels known to represent redundant evaluation. Then I would test that alerts from separate clusters and regions remain distinct.

### 3. How do you avoid suppressing an unrelated failure?

I would name the source and target conditions explicitly, require nonempty matching scope labels and test examples that must remain visible. I would keep the original evidence searchable and test what happens when the source resolves while a target stays broken.

### 4. Is a longer initial grouping delay always better?

It can give related alerts time to arrive, but it delays the first decision. I would choose the delay based on the urgency of the action and the measured timing of related detectors. A settlement hold and a diagnostic summary deserve different treatment.

### 5. How do you know that reducing pages improved reliability?

I would compare time to the right owner, missed actions, delivery failures and recovery outcomes using historical replays and controlled drills. If fewer notifications also mean that a financial exception goes unseen, the change has failed.

## 10. Closing the incident

The next drill starts with a regional identity failure and an unrelated ledger mismatch. The settlement operator receives the hold request within the agreed decision time. The identity engineer gets a single regional action and can still inspect all affected callers.

One caller remains broken. The owner opens a failed sign-in trace. It contains a gateway span and nothing from the service that issued the lookup.

**Next chapter — Engineers Could Not Trace a Failed Transaction.** A customer has a reference, the services have logs and the trace ends exactly where the investigation needs it most.

## Technical references

- [Prometheus — Alertmanager concepts](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Prometheus — Alertmanager routing, grouping and inhibition configuration](https://prometheus.io/docs/alerting/latest/configuration/)
- [Prometheus — Alerting rules and firing behavior](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [Google SRE — Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)
