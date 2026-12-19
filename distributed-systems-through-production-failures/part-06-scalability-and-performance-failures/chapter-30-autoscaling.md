# Chapter 30 — Autoscaling Failed to Handle a Traffic Spike

*Distributed Systems Through Production Failures · Part 6 — Scalability and Performance Failures*  
**Bhawani Shanker**

At 11:59:59 a rewards platform has ten healthy redemption workers. At noon a bank sends a push notification to two million cardholders. At 12:00:30 the scaling dashboard announces a new target of forty workers.

At 12:01 the customer support manager asks why vouchers are still arriving late.

“We quadrupled capacity.”

“Which forty workers issued the vouchers?”

A second dashboard shows ten workers completing jobs and thirty waiting for somewhere to run.

This fictional incident follows a redemption campaign through two scaling loops and a queue that remembers every second of insufficient capacity. All timings and service rates are illustrative. The labs use Python to compare identical demand against different capacity schedules.

## 1. A promise measured from acceptance

A customer redeems points for a digital voucher. The API authenticates the request, verifies eligibility and reserves points under a stable redemption ID. It records the work durably before returning a pending receipt. A worker obtains the voucher from a provider and marks the redemption fulfilled.

The customer promise is that 99% of accepted campaign requests should have a usable voucher within thirty seconds. At the campaign’s peak, the gateway continues accepting requests in under 100 ms. Customers can see pending redemptions and reserved points. They cannot use their vouchers.

```mermaid
flowchart TD
    C[Campaign notification] --> A[Redemption API]
    A --> L[(Reservations and work records)]
    L --> Q[Ready redemption queue]
    Q --> W[Worker Deployment]
    W --> P[Voucher provider]
    W --> V[Voucher delivery]
    M[CPU metrics] --> H[Horizontal Pod Autoscaler]
    H --> W
    W --> N[Node capacity]
```

Ten Kubernetes Pods run the worker application. A load test shows that one ready worker can sustain twenty successful redemptions per second at the intended concurrency and latency. That figure accounts for normal retries and provider latency under the tested mix. Ten workers can serve 200 per second. Normal demand is 120.

The bank expects a sharp increase when the campaign opens. A pre-launch review checks that the Horizontal Pod Autoscaler (HPA) can request up to sixty replicas. The cloud account has enough quota for more nodes. The provider contract allows 1,000 voucher operations per second in the planned mode.

Nobody measures how long the thirty-first worker will take to complete its first successful redemption.

### Six counts hidden behind the word capacity

| Stage | What is true | What can still go wrong |
|---|---|---|
| Desired replicas | A controller requests more instances | An admission rule or rollout may delay creation |
| Created Pods | Pod objects exist | There may be no suitable node |
| Scheduled Pods | The scheduler has assigned nodes | Images and dependencies may still be unavailable |
| Running containers | Processes have started | Runtime initialization and warm-up can continue |
| Ready workers | The readiness condition is met | The queue client may lack a lease or sufficient assignments |
| Productive workers | Successful completions increase | An external bottleneck may cap total throughput |

A background queue consumer can process messages regardless of whether a Kubernetes Service routes traffic to it. In this design the worker also gates polling on successful initialization. The team measures completions by worker identity to establish which replicas actually help.

## 2. An accurate decision made too late

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 11:59:59 | Ten workers serve 120 requests per second | Queue is empty |
| 12:00:00 | Demand steps to 800 requests per second | Accepted requests begin to accumulate |
| 12:00:15 | Queue reaches about 9,000 | Verify the campaign arrival rate |
| 12:00:30 | Scaling policy reaches a forty-worker target | Inspect why ready capacity remains at ten |
| 12:00:45 | Scheduler reports insufficient resources for new Pods | Check node provisioning and constraints |
| 12:01:30 | New nodes join the cluster | Observe image pulls and application startup |
| 12:02:00 | All forty workers become productive | Queue reaches 72,000 and stops growing |
| 12:02:15 | Team authorizes ten more workers within the provider limit | Seek capacity to drain outstanding work |
| 12:03:00 | Fifty workers are productive | Net drain reaches 200 per second |
| 12:05:00 | Arrivals return to 120 per second | Keep recovery capacity until the queue clears |

The forty-worker target is the observed result of the incident’s scaling configuration over multiple observations. The simplified lab treats the target changes as inputs. It does not reproduce the Kubernetes control loop.

### Why does the queue stop growing but remain late?

During the first 120 seconds, 800 requests arrive each second and 200 finish. The gap is 600. Starting from an empty queue, the deficit reaches 72,000 redemptions.

Forty workers then produce 800 completions per second. Every new arrival consumes one completion’s worth of capacity. The platform can run at that rate indefinitely without making its backlog smaller.

A customer joining a FIFO queue with 72,000 jobs ahead at a sustained 800 completions per second waits roughly ninety seconds before service. That is three times the full customer deadline, even though the demand and service-rate charts now overlap.

The incident lead adds a recovery condition. Capacity must exceed incoming work by enough to clear the existing queue within a stated time.

## 3. Measure the deficit over time

For a fixed interval of duration \(\Delta t\), with queue depth \(Q_t\), arrival rate \(\lambda_t\) and available completion rate \(\mu_t\), the fluid approximation is

\[
Q_{t+1} = \max(0,\; Q_t + (\lambda_t - \mu_t)\Delta t).
\]

Use jobs for queue depth and jobs per second for rates. The maximum prevents idle capacity from becoming imaginary credit for tomorrow’s rush. A worker sitting idle for a minute yesterday cannot process today’s redemption before it arrives.

```mermaid
flowchart TD
    A[Ten workers serve 200 per second] --> B[Queue grows by 600 per second]
    B --> C[Seventy-two thousand pending at 120 seconds]
    C --> D[Forty workers match 800 arrivals per second]
    D --> E[Backlog remains unchanged]
    E --> F[Fifty workers produce 1000 per second]
    F --> G[Queue shrinks by 200 per second]
```

At fifty workers, constant peak demand would require another 360 seconds to drain 72,000 jobs. The real peak ends earlier. Between second 180 and second 300 the workers remove 24,000 net jobs. That leaves 48,000. After the campaign spike, the net drain becomes 880 per second. The remaining queue clears in approximately 54.55 seconds.

A queue snapshot at 12:06 shows zero pending work. It says nothing about the customers who waited during the earlier five minutes. Preserve the actual acceptance-to-delivery distribution and count expired obligations.

### Oldest age, virtual wait and service time

The oldest pending job’s age measures how long that job has already waited. Queue depth divided by the current effective service rate estimates how much longer a new arrival might wait under FIFO. The two can diverge dramatically after a capacity change.

In the first minute the backlog reaches 36,000. At the existing rate of 200 completions per second, a new arrival would face about 180 seconds of work if capacity stayed constant. But the oldest queued job is only about 45 seconds old because demand began at noon and the workers have been processing the earliest arrivals.

Use queue age to protect existing promises and estimated future wait to decide whether to accept additional obligations. Include work currently leased to workers, delayed retries and provider operations in flight. A broker’s visible queue can fall while a large prefetch buffer hides pending redemptions.

### A useful lower bound

At 800 arrivals per second and twenty completions per worker, forty workers are the mathematical minimum for steady state. If operations wants to clear 72,000 jobs in 180 seconds while the peak continues, it needs an additional 400 completions per second. That implies sixty workers and 1,200 successful completions per second.

The provider permits only 1,000 operations per second. Even if every request needs exactly one provider call, the target is infeasible. If retries or status checks share the limit, sustainable successful throughput is lower still. The incident commander needs a different deadline, new provider capacity or less admitted work.

## 4. Investigate both scaling loops

### Step 1 — Inspect the workload controller

For the example namespace, the following read-only commands reveal current state. Save the historical metrics and events when the incident starts. A healthy object observed after recovery may contain little evidence of the delay.

```bash
kubectl -n rewards get hpa redemption-worker -o wide
kubectl -n rewards describe hpa redemption-worker
kubectl -n rewards get deployment redemption-worker -o wide
kubectl -n rewards get pods -l app=redemption-worker -o wide
```

Compare the target metric, observed value, minimum, maximum and controller conditions. Look for unavailable metrics, a capped recommendation or a policy limiting how quickly new replicas may be added. Confirm that the autoscaler targets the intended workload and that another configuration reconciler is not repeatedly restoring a fixed replica count.

For a simple metric ratio with valid observations, the basic HPA recommendation follows

\[
\left\lceil \text{current replicas}
\times \frac{\text{observed metric}}{\text{target metric}} \right\rceil .
\]

Ten replicas averaging 90% CPU utilization against a 60% target suggest fifteen replicas in that simplified calculation. Kubernetes also accounts for tolerance, missing metrics, readiness, behavior policies and replica bounds. The displayed metric alone may not reproduce a particular decision.

CPU utilization targets depend on configured resource requests. A worker consuming 300 millicores against a 500 millicore request reports 60% for that ratio. Changing the request to one core changes the ratio to 30% with exactly the same work. Verify resource requests for the metric’s scope and check whether sidecars affect the measurement.

### Step 2 — Establish whether the signal describes the workload

Redemption workers can spend much of their time waiting for provider responses. CPU can remain low while all outbound slots are busy. Conversely, a startup routine can use substantial CPU before it delivers one useful voucher.

Measure the relationship between queue arrivals, completed unique operations, busy slots, provider latency and CPU across a range of loads. The incident team keeps CPU as a resource guard and adds a demand signal derived from queue arrivals and outstanding work. Kubernetes can consume external metrics through an appropriate metrics adapter. Defining an HPA field alone does not install that adapter or make stale data reliable.

### Step 3 — Inspect the scheduler and node provisioner

```bash
kubectl -n rewards get events --sort-by=.metadata.creationTimestamp
kubectl -n rewards describe pod "$PENDING_POD"
kubectl get nodes -o wide
kubectl describe node "$CANDIDATE_NODE"
```

Compare pending Pod requests with allocatable resources and existing reservations on nodes that satisfy the workload constraints. A cluster can have spare aggregate CPU but no eligible node with a sufficient free block of memory. Taints, tolerations, node affinity, topology constraints, volume placement and available network addresses can also determine eligibility.

Inspect the node provisioning system’s own events. Was a suitable node group eligible to grow? Did it hit its allowed maximum? Did the cloud provider have the selected instance type in the required zone? Were new nodes admitted and initialized within the expected window?

A second control loop is now involved. The HPA increases desired replicas. A node autoscaler can react to unschedulable workloads by adding infrastructure. Neither can eliminate the physical time required for a machine to join, retrieve an image and warm the application.

```mermaid
sequenceDiagram
    participant H as Workload autoscaler
    participant S as Scheduler
    participant N as Node provisioner
    participant W as Worker
    H->>S: Request additional replicas
    S-->>N: Pending Pods need eligible nodes
    N->>S: Nodes registered and usable
    S->>W: Assign Pod
    W->>W: Pull image and initialize
    W-->>H: Capacity becomes observable
```

### Step 4 — Time the first useful job

For one new replica, collect requested, scheduled, container-started, ready, first lease and first successful completion times. Correlate those timestamps with an immutable Pod UID and deployment revision. Use synchronized timestamps for comparisons across hosts and monotonic durations inside a process.

| Interval from noon | Illustrative event |
|---|---|
| 30 seconds | Workload target reached |
| 45 seconds | Unschedulable Pod included in a provisioning decision |
| 90 seconds | New node ready |
| 102 seconds | Image available and container starts |
| 114 seconds | Worker initialization finishes |
| 120 seconds | First useful completion observed |

The intervals belong to one path. Some Pods launch on existing nodes and some node operations overlap. Adding separate stage p99 values rarely gives the true end-to-end p99. Measure the complete distribution from demand detection to useful output during repeated drills.

## 5. Recover while protecting reservations

### Limit new obligations

Pause the remaining push-notification waves. If some visitors have not reserved points yet, show an accurate delay estimate or invite them to return later. Apply overload admission before creating a new reservation whenever the business permits. Keep status checks available so customers can verify existing requests.

A customer who sees reserved points and no voucher may press the button again. Return the existing redemption reference for the same operation. Never release the points automatically just because a local timeout expired while the provider could still issue the voucher.

### Decide how many workers can safely run

Check the provider’s observed rate, retry traffic and throttling. Check ledger capacity, database connections and outbound network limits. Each worker can open several connections during initialization. Simultaneously starting thirty workers can shift the bottleneck to the connection pool before any useful work completes.

Coordinate emergency scaling through one owner. If the HPA controls the Deployment, a direct replica change can be replaced on its next reconciliation. Use the approved scaling mechanism, record temporary floors and identify who will remove them. Verify actual ready and productive counts after the change.

### Separate expired work from ambiguous work

Some redemptions have a valid reservation and no provider attempt. Others have an in-flight attempt without a recorded outcome. A third set has a confirmed voucher awaiting notification. Treating every old message as a fresh issue request can create duplicate vouchers.

| State | Recovery path |
|---|---|
| Valid reservation, no attempt | Dispatch within the provider budget |
| Attempt sent, outcome unknown | Resolve the provider operation key before retrying |
| Voucher confirmed, delivery pending | Retry delivery using the stored voucher reference |
| Reservation expired with no issuance confirmed | Apply the documented release or renewal rule after resolving uncertainty |

The team reopens normal campaign admission after the oldest eligible job is within budget, the unresolved count is understood and a sustained sample of new requests meets the objective. A falling backlog is encouraging. The deadline distribution establishes whether customers have recovered.

## 6. Combine forecast capacity with reactive control

The next campaign has a published launch time. The platform can prepare resources before the first click. For example, if repeated drills show that suitable capacity is productive within 150 seconds at the chosen planning percentile, operations can begin preparation three minutes before launch and verify the result with a thirty-second margin.

The clock alone cannot authorize the notification. A launch gate checks productive worker count, provider headroom, queue age and a safe synthetic redemption path. The campaign service can release notifications in waves if readiness falls short.

```mermaid
flowchart TD
    C[Campaign calendar and forecast] --> F[Set temporary capacity floor]
    Q[Arrival rate and backlog] --> R[Reactive recommendation]
    F --> P[One coordinated scaling policy]
    R --> P
    P --> W[Workers and prepared nodes]
    W --> V[Verify useful throughput]
    V --> G{Launch conditions met?}
    G -->|Yes| A[Release measured campaign wave]
    G -->|No| H[Hold or reduce next wave]
    A --> Q
```

### Translate queue work into a recommendation

For homogeneous work, estimate required workers from observed arrivals, queued units and a target drain time.

\[
N = \left\lceil\frac{\lambda + Q/T}{s}\right\rceil
\]

Here \(s\) is measured sustainable completions per worker per second and \(T\) is the desired drain time in seconds. With 800 arrivals per second, 12,000 queued jobs, a 120-second drain target and twenty completions per worker, the recommendation is 45.

The formula assumes the workers are available now. With a known provisioning delay, estimate the queue at the time the new capacity will actually arrive. Clip the recommendation to verified dependency limits and raise an explicit infeasibility signal when the target exceeds them. A capped metric that silently reports “healthy” at the maximum hides the need for admission control.

### Choose the preparation method

| Method | Good fit | What to test |
|---|---|---|
| Scheduled floor | Product launches and known deadlines | Event cancellation, changed launch time and time zones |
| Predictive scaling | Repeated patterns with useful history | Holidays, new products and forecast error |
| Reactive demand scaling | Unplanned sustained changes | Metric age, control delay and oscillation |
| Warm node capacity | Slow infrastructure provisioning | Idle cost and placement in the correct zones |
| Staged admission | Controllable campaigns | Customer fairness and queue estimates |

A forecast can learn recurring traffic yet miss a one-time marketing event. A calendar can describe noon precisely yet miss an earlier social-media surge. Keep reactive protection active above a prepared floor. During recovery, remove that floor gradually and drain worker leases before termination.

## 7. Hands-on lab A — Replay the noon campaign

Run this Python 3 block. Each iteration represents one second. Arrivals enter at the beginning of the interval, a fixed amount of work completes during it and the remaining queue carries forward. There is no random timing or dependency failure.

```python
def replay(schedule):
    queue = peak = received = finished = 0
    samples = {}
    workers = 0
    for t in range(420):
        workers = schedule.get(t, workers)
        arrivals = 800 if t < 300 else 120
        received += arrivals
        queue += arrivals
        completed = min(queue, workers * 20, 1000)
        queue -= completed
        finished += completed
        peak = max(peak, queue)
        assert received == finished + queue
        if t + 1 in (120, 180, 300, 354, 355):
            samples[t + 1] = queue
    print("peak", peak, "queue by second", samples)
    return peak, samples

old, a = replay({0: 10, 120: 40, 180: 50})
warm, b = replay({0: 45})
late, c = replay({0: 10, 120: 40})
assert old == 72000 and a[180] == 72000
assert a[300] == 48000 and a[354] == 480 and a[355] == 0
assert warm == 0 and b[300] == 0
assert late == 72000 and c[300] == 72000
print("PASS")
```

### Read the result

The prepared case has no queue at the end of each interval. It still has real execution time. The simplified simulation cannot prove a thirty-second percentile objective from queue counts alone. It shows that the scheduled service capacity can keep up with this deterministic arrival stream.

The third schedule reaches the steady-state requirement at second 120 and never adds drain capacity. Its queue remains 72,000 through second 300. That plateau is an important operational signal. A flat queue can represent a continuing incident.

## 8. Hands-on lab B — Recover the customer distribution

The second model remembers the acceptance second of each cohort. It processes cohorts in FIFO order, measures elapsed completion time and checks the thirty-second deadline. It uses the same production schedule as lab A.

```python
from collections import deque, Counter
from math import ceil

pending = deque()
durations = Counter()
for t in range(420):
    pending.append((t, 800 if t < 300 else 120))
    capacity = 200 if t < 120 else (800 if t < 180 else 1000)
    while capacity and pending:
        entered, count = pending.popleft()
        served = min(capacity, count)
        durations[t + 1 - entered] += served
        capacity -= served
        if count > served:
            pending.appendleft((entered, count - served))

total = sum(durations.values())
late = sum(n for seconds, n in durations.items() if seconds > 30)
rank = ceil(.99 * total)
cumulative = 0
for duration in sorted(durations):
    cumulative += durations[duration]
    if cumulative >= rank:
        p99 = duration
        break
print("completed", total, "late", late, "p99 seconds", p99)
assert not pending
assert total == 300 * 800 + 120 * 120
assert late > total * .01 and p99 == 91
print("PASS")
```

The simulated clock counts one second for a request completed in its arrival interval. A ninety-second queue wait can therefore produce a 91-second completion. The final queue is empty, yet the objective failed decisively.

### Try three variations

1. Bring up forty workers after fifteen seconds and fifty after forty-five. Update both schedules. How much queue capacity does faster provisioning save?
2. Set the provider ceiling to 700 during the peak and keep fifty workers. Calculate the minimum backlog at second 300 even with those workers ready at launch.
3. Share the campaign volume over twice as many seconds at half the peak rate. Extend the observation period and preserve total campaign arrivals. Compare late requests, worker time and idle capacity.

## 9. Five interview questions and model answers

### 1. Autoscaling reached the correct number of replicas. Why did the outage continue?

The fleet accumulated work before those replicas became productive. Matching new demand preserves that queue. I would calculate the extra capacity required to drain it and verify the provider can sustain the resulting rate.

### 2. The worker uses little CPU while the queue grows. What would you scale on?

I would inspect occupied slots and dependency latency, then test arrival rate, queue age and outstanding work as demand signals. If the provider is already saturated, more workers could increase retries. Admission limits may be the right response.

### 3. How would you decide when to pre-scale?

I would measure from the capacity request to the first useful completions at representative scale, including node provisioning and warm-up. I would choose a planning percentile, add an operational margin and gate launch on verified readiness.

### 4. Why are there thirty pending Pods when the cluster shows spare capacity?

I would check each Pod’s requests and constraints against eligible nodes, including memory, topology, taints and network capacity. I would then inspect why the node provisioner has not added a suitable node. Aggregate spare CPU says little about placement.

### 5. Is predictive scaling enough for a marketing campaign?

I would use a schedule for a known event and forecasts for recurring traffic. I would retain reactive scaling and staged admission for uncertainty. The final decision depends on observed throughput and downstream headroom.

## 10. Closing the incident

The next campaign begins with a short verification call. Operations reports forty-five workers already completing test jobs, the provider confirms headroom and the first notification wave is released. The team watches the acceptance-to-delivery histogram and the oldest reservation together.

The most useful change to the readiness review is a new question. How many additional customers can receive a voucher in the next thirty seconds?

**Next chapter — Kubernetes Pods Entered CrashLoopBackOff.** The scheduler has found a node, the image is available and the application process starts. Why does Kubernetes keep restarting it before it can serve a customer?

## Technical references

- [Kubernetes — Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [Kubernetes — Node autoscaling](https://kubernetes.io/docs/concepts/cluster-administration/node-autoscaling/)
- [AWS — Predictive scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-predictive-scaling.html)
- [Kubernetes — Resource requests and limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
