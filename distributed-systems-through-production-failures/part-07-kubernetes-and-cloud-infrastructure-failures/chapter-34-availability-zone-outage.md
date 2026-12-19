# Chapter 34 — An Entire Availability Zone Went Down

*Distributed Systems Through Production Failures · Part 7 — Kubernetes and Cloud Infrastructure Failures*  
**Bhawani Shanker**

The first diagram in the incident room has twelve green circles, four in each of three availability zones. The engineer crosses out the four in zone A.

“Eight pods left. We rehearsed this. Why are two out of three customers still waiting?”

A network engineer draws one more line. It runs from the private subnet in zone C to a gateway in zone A. All four pods in C are running. Every external verification call they make depends on the zone that just disappeared.

This fictional incident examines a payment authorization service on Kubernetes. The design uses conventional zonal NAT gateways and a single public verification endpoint. Counts, capacities and timestamps are illustrative. The exercise asks a narrower question than how many replicas survive. **How many complete customer requests can still traverse the system?**

## 1. Where the dependency hides

Before submitting an authorization, the service asks a verification provider to evaluate a device token. The provider accepts requests only from registered public addresses. The private application subnets use network address translation (NAT) to reach the provider.

The platform launched with two zones. Each had its own egress gateway and registered public address. A third zone was added for compute capacity. The provider required a lead time to register an additional address. To meet the launch date, engineers temporarily routed zone C’s default internet traffic through A.

The migration ticket closed after the Kubernetes deployment expanded successfully. Its acceptance test counted pods in C and processed a payment under normal conditions. Neither check asked which public address the provider saw.

```mermaid
flowchart TD
    L[Regional load balancer] --> A[Four pods in A]
    L --> B[Four pods in B]
    L --> C[Four pods in C]
    A --> EA[Zonal gateway A]
    C --> EA
    B --> EB[Zonal gateway B]
    EA --> V[Verification provider]
    EB --> V
    A --> D[(Regional operation store)]
    B --> D
    C --> D
```

The operation store remains available in this incident. Its placement and failover are tested separately. The external provider is healthy. Each pod can sustain 100 requests per second at the agreed latency, including verification. The normal arrival rate is 720 requests per second.

| Resource | Installed capacity | Nominal traffic | Utilization |
|---|---:|---:|---:|
| Zone A compute | 400 requests/s | 240 requests/s | 60% |
| Zone B compute | 400 requests/s | 240 requests/s | 60% |
| Zone C compute | 400 requests/s | 240 requests/s | 60% |
| Total compute | 1,200 requests/s | 720 requests/s | 60% |

If A fails and all surviving paths work, 720 requests per second spread evenly across B and C require 360 per zone. Each survivor would operate at 90% of its tested capacity. That leaves little protection against retries or demand variation, but the arithmetic appears feasible.

Now include egress. Gateway A normally carries 480 verification calls per second. Gateway B carries 240. Losing gateway A cuts off two application groups. Even a perfect load balancer can send work only to the 400 requests per second of complete capacity left in B.

## 2. The outage develops in two stages

### Incident timeline

| Time (UTC) | Observation | Operational decision |
|---|---|---|
| 09:20:00 | Multiple independent signals fail in A | Declare a zonal incident and stop unrelated deployments |
| 09:20:15 | Load balancer begins excluding unreachable A targets | Compare authorization completion by serving zone |
| 09:20:35 | B continues processing, C reports verification timeouts | Check the provider and the outbound source addresses |
| 09:21:10 | Pending work grows in C while CPU remains low | Bound concurrent verification attempts and retries |
| 09:22:00 | Route inventory confirms that C uses A’s gateway | Remove C from this payment path and limit admission to B |
| 09:24:00 | B handles a controlled 340 requests per second | Reserve spare capacity for status and reconciliation |
| 09:31:00 | Preapproved recovery path through B passes a restricted test from C | Restore C gradually and monitor gateway capacity |
| 09:38:00 | Both zones sustain the offered load | Keep A out of rotation while validating the permanent solution |

During the first stage, a third of requests reach the healthy zone. In the second stage, after A has drained, half of newly balanced traffic can land in C. The count of unreachable targets has improved, yet the platform still fails to meet demand.

In practice, the observed mix depends on existing connections, target selection, client location and retry behavior. The example assumes equal traffic per eligible zone to make the dependency visible. Actual routing must be measured.

### Why the customer sees a long wait

An unreachable pod may fail a connection quickly. A healthy process waiting on a dependency can consume nearly the entire request deadline. C has plenty of CPU and memory available. Its outbound calls time out while it continues accepting requests.

```text
09:20:43 zone=B route=authorize operation=q41 verify_ms=44 result=approved
09:20:43 zone=C route=authorize operation=q42 verify_ms=2001 result=timeout
09:20:44 zone=C route=status    operation=q43 store_ms=7 result=found
09:20:45 zone=B route=authorize operation=q44 verify_ms=39 result=approved
```

The provider cannot distinguish a customer who gave up from an attempt that never reached it. The marketplace records request IDs, whether verification was started, whether the authorization step ran and the last persisted outcome. A timeout at the external boundary requires reconciliation if a side effect may have occurred.

The status endpoint works in C because it needs only the operation store. Removing all C pods from every service would throw away useful status capacity. The incident team checks whether the gateway can route the two paths independently before shifting traffic.

## 3. Investigate the route from both ends

### Step 1 — Build a zone-by-operation matrix

Service-wide averages hide a partition in which some calls always work and others always fail. Split the most recent interval by serving zone and operation. Include the number of attempts so that a blank result cannot be mistaken for success.

| Test after loss of A | Zone B | Zone C | Inference |
|---|---|---|---|
| Read a known operation | Success | Success | The store and local request handlers are reachable |
| Resolve provider hostname | Same expected address | Same expected address | A simple difference in DNS answers is unlikely |
| Establish approved test connection | Success | Timeout | The paths differ before application processing |
| Provider sees test request | Yes, source B | No | Investigate path and policy before attributing errors to provider logic |
| Read local readiness endpoint | Success | Success | Current readiness excludes external egress |

Perform diagnostics from an authorized context with the same subnet, network policies and egress mechanism as the workload. A test from an engineer’s laptop or a privileged administrative subnet may bypass the failed route.

A shared provider address also deserves care. Different requests can originate from different IP families or use different proxies. Record the selected destination, protocol, route and expected source without logging credential material.

### Step 2 — Verify actual placement

Use scoped Kubernetes queries to map pods to nodes and nodes to zones. Replace the example namespace and selectors with deployment-specific values.

```bash
kubectl -n payments get pods -l app=authorize -o wide
kubectl get nodes -L topology.kubernetes.io/zone
kubectl -n payments get endpointslices -l kubernetes.io/service-name=authorize
kubectl -n payments get events --sort-by=.metadata.creationTimestamp
```

The control plane can retain an old pod entry after a network interruption. Compare node readiness, pod conditions, endpoint readiness and actual request logs. A desired replica count is a scheduling objective. It cannot prove that clients can reach each replica.

The team records each affected node’s subnet and follows the route table associated with that subnet. The more specific route wins where multiple routes apply. In this example the provider is reached through the default IPv4 route. Its next hop for C is the zonal NAT gateway in A.

### Step 3 — Look for shared fate elsewhere

The egress defect is sufficient to explain the symptom. Before reopening, review other components that could cap recovery.

- The provider might enforce a separate rate limit for each registered source address.
- A service mesh can route apparently local calls through a gateway in another zone.
- An application might depend on a single cache shard whose primary was in A.
- Incoming requests can reach a healthy node while a zonal volume prevents the required worker from starting there.
- Recovery automation may require an image registry mirror or identity service reachable only through the failed path.

The team tests the business flow from a surviving worker and follows the outbound address in the provider’s authorized diagnostic view. That confirms a missing link in the topology diagram.

```mermaid
flowchart TD
    T[Payment from C times out] --> R{Can it read the store?}
    R -->|No| S[Inspect broader service connectivity]
    R -->|Yes| D{Expected provider address?}
    D -->|No| N[Investigate name resolution]
    D -->|Yes| E{Connection reaches provider?}
    E -->|Yes| P[Inspect provider response and client deadline]
    E -->|No| G[Trace subnet route and egress policy]
    G --> A[Gateway belongs to failed zone A]
```

## 4. Restore useful capacity

### Protect the one functioning path

The team disables aggressive retries on the failing path and suspends optional background verification. A route-specific health decision moves new authorization traffic away from C. Status lookups remain eligible where the operation store is healthy.

B’s sustainable maximum is 400 requests per second. The incident commander starts at 340, leaving 60 requests per second of measured headroom. At 720 offered requests per second, 380 per second require another disposition. Ignoring this excess simply moves it into client timeouts or memory queues.

The product owner distinguishes interactive authorizations that require immediate answers from already accepted background work that can wait. The platform defers only work it can durably record and complete within the business deadline. An interactive request rejected before acceptance receives clear guidance. A pending payment receives a reference for status lookup.

### Calculate how quickly a queue becomes a liability

If the service admits all 720 requests per second into a queue and completes 340 per second, the backlog grows by 22,800 requests in one minute. At a restored service rate of 800 per second and continued arrivals of 720, only 80 per second are available to drain that backlog.

Dividing 22,800 by 80 gives 285 seconds. A one-minute shortfall creates nearly five more minutes of recovery even with perfect utilization. If customer instructions expire after two minutes, many queued items will be invalid before processing begins.

```mermaid
flowchart TD
    U[720 attempts per second] --> A{Admission decision}
    A -->|340 per second| B[Healthy path in B]
    A -->|Remaining 380 per second| D{Can the request wait?}
    D -->|Yes| Q[Bounded durable queue with expiry]
    D -->|No| R[Explicit response before acceptance]
    B --> V[Verify and authorize]
    Q --> C[Check deadline and existing outcome before work]
```

This is an upper-bound exercise for a policy that queues everything. The actual recovery policy deliberately avoids accumulating that debt.

### Restore connectivity to C

Operations has a documented emergency route through B’s gateway. It verifies the source address registration, available gateway and connection capacity, provider limits, return path and security policy before changing any route. A single test subnet goes first.

A route change can disrupt established connections. The team observes new connections separately from requests already in progress. The provider confirms the expected source. The test worker runs a controlled authorization and checks both the resulting operation and the absence of duplicate submissions.

After C is admitted, both B and C temporarily depend on gateway B. The team labels this as degraded redundancy and keeps the incident open for follow-up. Traffic restoration has increased immediate service capacity while concentrating risk in a different place.

## 5. Engineer for a zonal loss before it happens

### Size surviving capacity

For equally provisioned zones, let `D` be sustained demand, `n` the number of zones and `u` the maximum desired utilization after one failure. Each zone needs at least `D / ((n - 1) × u)` sustainable capacity. This assumes balanced traffic and independent paths.

With 720 requests per second, three zones and an 80% post-failure target, each zone needs 450 requests per second. At 100 per pod, round up to five pods per zone. The remaining ten pods can serve 720 requests per second at 72% utilization after any one zone fails.

That result does not hold if B receives 70% of the surviving traffic. At 504 requests per second B exceeds its 500-request capacity while C has unused headroom. Validate how load is distributed when a zone disappears. Capacity on a node that receives no traffic cannot help the overloaded zone.

### Spread the workload and its dependencies

The new design gives each private subnet a local supported egress path with a registered address. All three addresses are tested against the provider. Each remaining pair must have adequate combined throughput, connection capacity and provider allowances.

```mermaid
flowchart TD
    G[Regional ingress] --> A[Five pods in A]
    G --> B[Five pods in B]
    G --> C[Five pods in C]
    A --> EA[Egress A]
    B --> EB[Egress B]
    C --> EC[Egress C]
    EA --> P[Provider]
    EB --> P
    EC --> P
    M[Per-zone verification checks] --> G
```

Kubernetes topology spread can distribute matching pods across eligible domains. The following fragment assumes the pod template carries the label `app: authorize` and the nodes have the expected zone labels.

```yaml
spec:
  replicas: 15
  template:
    metadata:
      labels:
        app: authorize
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: authorize
```

Strict constraints can leave pods pending when placement requirements cannot be satisfied. A preference such as `ScheduleAnyway` can allow faster placement with greater skew. Explore both behavior and capacity under a lost zone, including eligible domains, taints, node affinity and the cluster’s actual scheduler version.

A PodDisruptionBudget helps coordinate voluntary disruptions that respect the eviction API. It cannot prevent an availability zone from failing. Pause voluntary maintenance when the fleet has consumed its redundancy margin.

### Include storage and startup dependencies

A persistent volume tied to A cannot simply be attached in C without a compatible storage mechanism. A storage class using `WaitForFirstConsumer` can coordinate initial volume placement with scheduling constraints. It does not create a second copy of existing data in another zone.

The incident team classifies workloads by what must already exist in the surviving zones. The authorization service needs running capacity, valid credentials, reachable egress and an available operation store. A deferred export worker may tolerate waiting for a new node and image pull. Budget for these two cases separately.

This is the practical value of static stability. The immediate service target is achievable with functioning resources that are already present. Autoscaling can rebuild margin later without being the first condition for customer recovery.

## 6. Hands-on lab A — Remove each zone from the dependency graph

Save the program as `zone_capacity.py` and run `python3 zone_capacity.py`. It uses only the standard library. The model assumes traffic can be rebalanced perfectly among surviving pods. Each verification consumes one unit of egress capacity. The result is a best-case throughput bound.

Predict the effect of losing B. Both A and C use gateway A. If that gateway can pass only 600 requests per second, how much of the original 720 can they handle?

```python
from collections import Counter

demand = 720
zones = "ABC"
shared = {"A": "A", "B": "B", "C": "A"}
local = {z: z for z in zones}

def throughput(pods, routes, gateway_limits, failed):
    incoming = Counter()
    for zone in zones:
        gateway = routes[zone]
        if zone == failed or gateway == failed:
            continue
        incoming[gateway] += pods[zone] * 100
    return sum(min(load, gateway_limits[g])
               for g, load in incoming.items())

def scenario(pods, routes, limits):
    values = {}
    for lost in ("none", "A", "B", "C"):
        capacity = throughput(pods, routes, limits, lost)
        values[lost] = capacity
        print(lost, "capacity", capacity,
              "shortfall", max(0, demand - capacity))
    return values

four = dict.fromkeys(zones, 4)
five = dict.fromkeys(zones, 5)
limits = dict.fromkeys(zones, 600)
original = scenario(four, shared, limits)
assert original == {"none": 1000, "A": 400, "B": 600, "C": 800}

extra_pods = scenario(five, shared, limits)
assert extra_pods["A"] == 500
assert extra_pods["B"] == 600

fixed = scenario(five, local, limits)
assert all(fixed[z] == 1000 for z in zones)
assert all(demand <= 0.8 * fixed[z] for z in zones)

backlog = (demand - 340) * 60
spare = 800 - demand
assert backlog == 22800 and backlog / spare == 285
print("PASS")
```

### Interpret the output

Even with all zones healthy, the original design delivers at most 1,000 requests per second under the assumed gateway limits. A and C have 800 units of compute behind an egress limit of 600. B contributes 400.

Losing A leaves only B’s 400. Losing B leaves 600 through A. Losing C leaves 800 because A and B each have a working path. The three failure scenarios have identical surviving pod counts and different service capacities.

Adding pods increases the A-loss result to 500. The B-loss result stays at 600 because the surviving gateway still limits throughput. The change that satisfies the target combines independent routing with adequate compute.

The program ignores latency, connection setup, quotas shared across the provider account, lost requests during detection and retry amplification. Passing this model permits a more expensive test. It cannot certify the deployment.

## 7. Hands-on lab B — Rehearse a zonal evacuation

Use a disposable environment and an approved provider simulator. Create a table with rows for each source zone and columns for dependencies. Include separate evidence for read, write and callback paths. Run a baseline test long enough to establish a stable offered load and connection mix.

| Exercise | What to observe | What a successful result means |
|---|---|---|
| Remove only A’s application targets from the test router | B and C traffic distribution | Ingress can redistribute offers within the required time |
| Remove the simulated egress path located in A | Per-zone provider success and observed address | Surviving zones do not share A’s outbound dependency |
| Prevent creation of replacement test pods | Completion rate on existing capacity | Recovery does not depend on provisioning |
| Cap one registered source at 300 calls per second | Queues, admission and provider throttles | The team can distinguish provider quota from compute shortage |
| Restore A with cold connection pools | Initial burst and duplicate operation IDs | Re-entry is controlled and financially consistent |

Record the worst interval and the time to sustained recovery. A ten-minute average can hide a two-minute total loss followed by excellent throughput. For each test, join accepted operations to unique terminal outcomes and explain any still pending. Measure observed waiting time against the actual operation deadline.

### Three variations

1. Change the model’s local gateway C limit to 250. Losing A leaves 750 units of capacity. The service can accept 720 in the best case, but the 80% utilization objective fails.
2. Configure the router to send 70% of the load to one surviving zone. Compute the shortfall at that zone before applying feedback. Compare with the model’s ideal distribution.
3. Model customer retries that add 20% to offered traffic immediately after evacuation. Determine whether the service can protect the original requests by constraining retries and prioritizing status checks.

## 8. Five interview questions and model answers

### 1. We have replicas in three zones. Why did one zone failure affect two-thirds of requests?

I would trace complete paths from each zone, including subnet routes, gateways, credentials, shared storage and provider policies. In this incident zone C retained compute but depended on A for egress. The failure removed two groups of working paths.

### 2. How much reserve capacity would you provision?

I would start with measured sustained demand, post-failure utilization and the number of survivors. For three equal zones at 720 requests per second and an 80% target, each needs at least 450 units. I would round up to whole replicas and validate uneven routing and downstream limits.

### 3. Would you solve this with a PodDisruptionBudget?

It helps regulate voluntary disruption. A failed zone can remove all its pods regardless of that budget. I would combine placement rules, independent dependencies and pre-existing survivor capacity, then test the loss of each zone separately.

### 4. Why restrict incoming traffic if customers are already seeing failures?

Unbounded traffic can overwhelm the only working path. I would preserve capacity for accepted work and status checks, bound new admission and defer only operations that can safely wait. Customers should know whether an instruction was accepted before they decide to retry.

### 5. How do you know the incident is over?

I would verify sustained successful transactions, queue age, provider outcomes and reconciliation at normal demand. I would separately report the remaining redundancy. Two zones using one emergency gateway may restore service while leaving the platform vulnerable to another failure.

## 9. Closing the incident

The third zone’s public address is registered, exercised and added to the release checklist. Each new subnet must now demonstrate its observed outbound path with every other zone removed in turn from the test model.

The original architecture diagram stays in the review. Next to it the team posts the same twelve circles with their actual network routes. The first diagram described placement. The second explained the outage.

**Next chapter — A Cloud Region Became Unavailable.** A second region has healthy compute and a recent copy of the data. Who can authorize it to accept the next payment?

## Technical references

- [Kubernetes pod topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
- [Kubernetes disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
- [Kubernetes storage classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [AWS Builders’ Library — Static stability using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)
- [AWS — NAT gateway basics](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html)
