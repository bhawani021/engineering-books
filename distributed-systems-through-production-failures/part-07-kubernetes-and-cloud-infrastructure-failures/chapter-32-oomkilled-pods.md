# Chapter 32 — Production Pods Were Repeatedly OOMKilled

*Distributed Systems Through Production Failures · Part 7 — Kubernetes and Cloud Infrastructure Failures*  
**Bhawani Shanker**

At 14:22 the finance dashboard shows twelve healthy `ledger-export-svc` pods that have been serving requests cleanly for nine hours. Application heap usage sits at 68% of `-Xmx`.

At 14:26 three pods vanish in ninety seconds with `Reason: OOMKilled` and `Exit Code: 137`. A minute later two more pods on a separate worker node report `Status: Evicted`. Every surviving pod absorbs the retried statement exports and crosses its memory ceiling faster than the last.

An application can be well inside its configured heap limit and still be one allocation away from a kernel `SIGKILL`.

This fictional incident follows a Kubernetes service whose memory limits ignored off-heap runtime overhead and node-level overcommit. All measurements, identifiers and logs are illustrative. Both labs simulate cgroup memory accounting, OOM cascades and kubelet eviction deterministically.

## 1. Where the missing 448 MiB went

A B2B billing platform runs `ledger-export-svc` in the `finance` namespace to render monthly PDF and CSV audit statements. Twelve pods handle normal traffic easily, each processing up to six concurrent exports. At quarter-end close, enterprise accounting teams launch scheduled batch exports simultaneously, driving peak concurrency to 96 active jobs across the fleet.

Each container runs on a JVM configured with `-Xmx1600m` inside a pod spec declaring `requests.memory: 1Gi` and `limits.memory: 2Gi` (`QoS Class: Burstable`). On Linux with cgroup v2, Kubernetes translates `limits.memory: 2Gi` into `memory.max = 2147483648` bytes for the container cgroup.

The engineers assumed 448 MiB of headroom above `-Xmx1600m` was generous. It was not. The Linux kernel enforces `memory.max` against the **entire cgroup memory footprint**, not just the JVM heap:

```mermaid
flowchart TD
    L["Container cgroup memory.max (2048 MiB)"] --> C["memory.current (Total Charged)"]
    C --> WS["Working Set (memory.current - inactive_file)"]
    C --> IF["Reclaimable Page Cache (inactive_file)"]
    WS --> H["Runtime Heap (JVM -Xmx / Go heap / Python objects)"]
    WS --> N["Off-Heap & Native (Metaspace, Threads, DirectBuffers, JNI/glibc)"]
    WS --> AF["Active / Dirty File Cache & Kernel Slab"]
    WS -->|"Exceeds memory.max after reclaim"| OOM["Kernel cgroup OOM Killer (SIGKILL -> Exit 137)"]
    N2["Node memory.available < evictionHard (100 MiB)"] --> EV["Kubelet Node-Pressure Eviction (BestEffort -> Burstable -> Guaranteed)"]
```

Under eight concurrent PDF exports, each `ledger-export-svc` pod accumulates roughly 1,180 MiB of live JVM heap, 240 MiB of Metaspace and JIT code cache, 160 MiB of thread stacks and native glibc/font-rendering buffers, 340 MiB of `DirectByteBuffer` I/O pools, and 190 MiB of active file-backed template pages — 2,110 MiB of non-reclaimable working set. Because `inactive_file` has already been reclaimed down to zero, the next allocation fails page reclaim. The kernel cgroup OOM killer sends `SIGKILL` (`128 + 9 = 137`) directly to the JVM process with zero shutdown hook execution and no heap dump written.

Simultaneously, two worker nodes were packed using `requests.memory: 1Gi` while `sum(limits.memory)` reached 185% of node allocatable RAM. When multiple `Burstable` pods surged toward 2 GiB at once, node-level `memory.available` dropped below kubelet's hard eviction threshold (`100Mi`), triggering kubelet `Evicted` terminations on pods exceeding their 1 GiB request.

## 2. Healthy for nine hours, killed in minutes

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 14:15 | Quarter-end billing scheduler triggers 96 concurrent statement exports | Active jobs per pod climb from 3 to 8 |
| 14:22 | Heap dashboard shows 1,180 / 1,600 MiB (74%); working set hits 1,980 MiB | No alert fires because alert watches JVM heap only |
| 14:24 | First pod hits `memory.max` (2,048 MiB) and terminates (`OOMKilled`, `137`) | Load balancer retries 8 aborted exports onto remaining 11 pods |
| 14:26 | Remaining pods jump to 9+ concurrent jobs; three more pods `OOMKilled` | Retry storm amplifies memory pressure (OOM cascade) |
| 14:27 | Node `worker-07` drops below `100Mi` `memory.available`; 2 pods `Evicted` | Only 6 pods remain healthy; export error rate crosses 45% |
| 14:31 | Incident lead inspects `describe pod` and cgroup `memory.events` | Confirm both cgroup OOM (`137`) and node eviction (`Evicted`) |
| 14:35 | Enforce per-pod concurrency cap (`MAX_CONCURRENT_EXPORTS=5`) via config | Stop the cascade; excess exports queue cleanly in broker |
| 14:42 | Raise pod spec to `requests=limits=4Gi` (`Guaranteed`), `-Xmx2400m` | Roll out on newly scaled nodes with verified headroom |
| 14:52 | All 12 pods steady at 62% working set; backlog drains with zero restarts | Reconcile partial PDF artifacts and resume normal schedule |

### What Kubernetes and cgroup v2 recorded

```text
# Pod A — Container cgroup OOM kill
Last State:     Terminated
  Reason:       OOMKilled
  Exit Code:    137
  Started:      05:18:11Z
  Finished:     14:24:09Z
Limits:
  memory:       2Gi
Requests:
  memory:       1Gi
QoS Class:      Burstable

# Pod B — Kubelet node-pressure eviction on overcommitted worker-07
Status:         Failed
Reason:         Evicted
Message:        The node was low on resource: memory. Threshold quantity: 100Mi, available: 64Mi.
                Container ledger-export was using 1742Mi, request is 1Gi, has larger consumption of memory.
```

From 14:24 to 14:35, 312 enterprise audit export jobs aborted mid-stream. Because the job dispatcher treated a dropped HTTP connection as a transient network error and immediately retried with zero jitter, each OOM kill redirected eight heavy PDF jobs onto the survivors, turning a single tight-memory pod into a fleet-wide domino collapse.

## 3. Measure working set, not just application heap

Application-internal heap metrics cannot see native libraries, direct I/O buffers, thread stacks, kernel slab caches or active file mappings. Furthermore, a single exit code `137` does not automatically prove a cgroup OOM — kubelet also sends `SIGKILL` (`137`) if a container ignores `SIGTERM` during a liveness kill or pod termination.

```mermaid
sequenceDiagram
    participant Q as Export Queue
    participant P1 as Pod 1 (2 GiB limit)
    participant K as Linux Kernel (cgroup v2)
    participant P2 as Pod 2 (Survivor)
    Q->>P1: Assign 8th concurrent PDF export
    P1->>K: Allocate DirectByteBuffer + font mmap (Working set > 2048 MiB)
    K->>K: Attempt inactive_file reclaim -> 0 bytes freed
    K->>P1: SIGKILL (memory.events oom_kill +1, Exit 137)
    Q->>P2: Retry 8 failed exports immediately
    Note over P2: Concurrency jumps from 8 to 11 -> Working set > 2048 MiB
    K->>P2: SIGKILL (Cascading OOMKilled)
```

### Step 1 — Distinguish cgroup OOMKilled, node eviction and probe SIGKILL

Run read-only inspection commands to separate container-level limits from node-level pressure and liveness kills:

```bash
kubectl -n finance get pods -l app=ledger-export-svc -o custom-columns=NAME:.metadata.name,PHASE:.status.phase,REASON:.status.reason,QOS:.status.qosClass,RESTARTS:.status.containerStatuses[0].restartCount
kubectl -n finance describe pod ledger-export-svc-7c9d4b6f2-4m8np
kubectl -n finance top pods -l app=ledger-export-svc --containers
kubectl describe node worker-07 | sed -n '/Allocated resources:/,$p'
```

On a running replacement pod (or via node telemetry), inspect cgroup v2 counters directly (`/sys/fs/cgroup/memory.current`, `memory.max`, `memory.stat`, `memory.events`):

```bash
# Container working set used by Kubernetes/cAdvisor:
# working_set = memory.current - memory.stat["inactive_file"]
```

| Failure Signal | Exit Code / Reason | Root Boundary | Distinguishing Evidence |
|---|---|---|---|
| Container cgroup OOM | `137` / `OOMKilled` | Pod container `memory.max` | `memory.events` `oom_kill > 0`; `working_set` hits container limit |
| Node kernel OOM | `137` / `OOMKilled` | Physical node RAM exhausted | Kernel `dmesg` shows host OOM killer selecting by `oom_score_adj` |
| Kubelet eviction | Phase `Failed` / `Evicted` | Node `memory.available < evictionHard` | Pod `Status.Message` cites node threshold; container not restarted in place |
| Liveness / grace `SIGKILL` | `137` / `Error` (not `OOMKilled`) | Probe timeout + `terminationGracePeriodSeconds` | Pod Events show `Unhealthy` + `Killing`; `oom_kill == 0` |

### Step 2 — Decompose RSS, page cache and runtime off-heap memory

Every major language runtime consumes substantial non-heap memory inside the container cgroup:

| Runtime | Primary Heap Control | Major Non-Heap / Overhead Sources | Practical Sizing Guardrail |
|---|---|---|---|
| **JVM** | `-XX:MaxRAMPercentage` / `-Xmx` | Metaspace, JIT code cache, thread stacks (`-Xss`), `DirectByteBuffer`, JNI/glibc | Keep `-Xmx` at 55–65% of `limits.memory`; cap `-XX:MaxDirectMemorySize` explicitly |
| **Go** | `GOMEMLIMIT` + `GOGC` | Runtime mspan fragmentation, goroutine stacks, `cgo` / C allocations, `mmap` | Set `GOMEMLIMIT` to 80–85% of `limits.memory` (Go 1.19+ soft limit) |
| **Python** | No hard heap cap | C extensions (NumPy/Pillow/WeasyPrint), glibc malloc arenas, `fork()` COW page duplication | Bound Gunicorn/Celery worker count; set `max_requests` recycling; measure per-worker PSS |

Do not confuse total RSS (`anon` + shared), container `memory.current` (which includes clean, reclaimable `inactive_file` page cache), and Kubernetes **working set** (`memory.current - inactive_file`). A container streaming large files can sit near 95% of `memory.current` safely if 40% of that is clean `inactive_file`, because the kernel reclaims clean page cache before invoking the OOM killer. It is the **non-reclaimable working set** (`anon` + `active_file` + `slab` + `shmem`/`tmpfs`) that kills the container.

### Step 3 — Audit QoS classes and node memory overcommit

Kubernetes assigns every pod one of three Quality of Service classes based on how `requests` and `limits` are declared across all containers, which directly controls kernel `oom_score_adj` and kubelet eviction order:

| QoS Class | Spec Condition | Typical `oom_score_adj` | Node Pressure Survival |
|---|---|---|---|
| **Guaranteed** | Every container sets CPU & memory `requests == limits` | `-997` | Evicted last; protected from overcommit by scheduler reservations |
| **Burstable** | At least one container sets a request or limit, not matching Guaranteed | `2` to `999` (inversely proportional to memory request %) | Evicted second, prioritized by memory usage above `requests.memory` |
| **BestEffort** | No container sets any CPU or memory request or limit | `1000` | Evicted first under any node memory pressure |

Because `ledger-export-svc` declared `requests.memory: 1Gi` and `limits.memory: 2Gi`, the scheduler happily packed twice as many pods onto `worker-07` as the node could support at peak burst. Raising `limits.memory` alone without raising `requests.memory` makes node overcommit worse, trading container `OOMKilled` events for node-wide `Evicted` storms.

## 4. Break the OOM cascade safely

1. **Cap in-flight memory amplification first.** Before touching pod sizing, deploy a per-pod concurrency semaphore (`MAX_CONCURRENT_EXPORTS=5`) and bounded queue backpressure so losing one pod cannot dump unbounded retries onto surviving pods.
2. **Raise `requests` and `limits` together.** Move `ledger-export-svc` from `1Gi / 2Gi` (`Burstable`) to `4Gi / 4Gi` (`Guaranteed`) only after verifying cluster node pool capacity can schedule all 12 pods cleanly without starving neighboring workloads.
3. **Align runtime memory ceilings to the cgroup.** Set `-XX:MaxRAMPercentage=60.0` (2,457 MiB heap on a 4 GiB container), `-XX:MaxDirectMemorySize=512m` and `-XX:MaxMetaspaceSize=384m` so the runtime throws a catchable `OutOfMemoryError` or triggers GC well before the kernel invokes `SIGKILL`.
4. **Add diagnostic capture on soft limits.** Configure `-XX:+HeapDumpOnOutOfMemoryError` only when an ephemeral volume has bounded space and never as a substitute for working-set headroom; a kernel `SIGKILL` kills the process before any JVM dump hook runs.

## 5. Size memory from peak working set and failure load

Calculate memory limits from measured peak working set under **N-1 or N-2 degraded fleet concurrency**, not average steady-state heap:

$$\text{Pod Limit} = \left(\text{Base Working Set} + \text{Peak Concurrency}_{N-2} \times \text{Mem per Job}\right) \times 1.25$$

For `ledger-export-svc`: at 96 fleet-wide concurrent jobs across 10 surviving pods (N-2), each pod must handle up to 10 jobs (`600 MiB base + 10 * 220 MiB = 2,800 MiB`). Adding 25% GC and native fragmentation headroom yields 3,500 MiB — rounded cleanly to `4Gi` (`4,096 MiB`) with `Guaranteed` QoS:

```yaml
spec:
  containers:
    - name: ledger-export
      image: registry.internal/finance/ledger-export-svc@sha256:4c8e...
      env:
        - name: MAX_CONCURRENT_EXPORTS
          value: "10"
        - name: JAVA_TOOL_OPTIONS
          value: >-
            -XX:MaxRAMPercentage=60.0
            -XX:MaxDirectMemorySize=512m
            -XX:MaxMetaspaceSize=384m
            -XX:+ExitOnOutOfMemoryError
      resources:
        requests:
          cpu: "2"
          memory: "4Gi"
        limits:
          cpu: "2"
          memory: "4Gi"
```

Alert on two distinct Prometheus signals rather than heap alone:

- **Headroom warning:** `container_memory_working_set_bytes / container_spec_memory_limit_bytes > 0.80` sustained for 5 minutes.
- **Hard kill / pressure signal:** `increase(kube_pod_container_status_last_terminated_reason{reason="OOMKilled"}[10m]) > 0` or `container_oom_events_total > 0`.

## 6. Hands-on lab A — Decompose container working set and simulate an OOM cascade

Save the following script as `oom_cascade_sim.py` and run `python3 oom_cascade_sim.py`. It models a 12-pod fleet under a peak load of 96 concurrent export jobs. Each pod's working set includes base JVM/native overhead, per-job heap plus off-heap direct buffers, and active page cache, while `inactive_file` is reclaimable under pressure. It verifies how an uncapped 2,048 MiB limit collapses the entire fleet in a domino cascade, how a per-pod concurrency cap stops the cascade immediately, and how a right-sized 4,096 MiB limit survives an N-2 pod outage with headroom to spare.

```python
import math
from dataclasses import dataclass

BASE_OVERHEAD_MB = 600      # Metaspace, code cache, thread stacks, glibc
HEAP_PER_JOB_MB = 140       # Live JVM heap per concurrent export
OFFHEAP_PER_JOB_MB = 80     # DirectByteBuffer + native PDF/font buffers
ACTIVE_CACHE_MB = 120       # Non-reclaimable active/dirty file cache
INACTIVE_CACHE_MB = 300     # Clean page cache (reclaimed before OOM)

@dataclass(frozen=True)
class FleetResult:
    surviving_pods: int
    oom_kills: int
    peak_working_set_mb: int
    queued_jobs: int

def working_set_mb(active_jobs):
    # inactive_file is reclaimable by kernel before OOM, so exclude it
    total = BASE_OVERHEAD_MB + active_jobs * (HEAP_PER_JOB_MB + OFFHEAP_PER_JOB_MB) + ACTIVE_CACHE_MB + INACTIVE_CACHE_MB
    return total - INACTIVE_CACHE_MB

def simulate_fleet(initial_pods, total_jobs, limit_mb, max_jobs_per_pod=None):
    pods = initial_pods
    oom_kills = 0
    peak_ws = 0
    while pods > 0:
        per_pod = math.ceil(total_jobs / pods)
        admitted = min(per_pod, max_jobs_per_pod) if max_jobs_per_pod else per_pod
        ws = working_set_mb(admitted)
        peak_ws = max(peak_ws, ws)
        if ws > limit_mb:
            # At least one pod hits memory.max and gets SIGKILLed; retries hit survivors
            pods -= 1
            oom_kills += 1
        else:
            served = pods * admitted
            return FleetResult(pods, oom_kills, peak_ws, max(0, total_jobs - served))
    return FleetResult(0, oom_kills, peak_ws, total_jobs)

original_cascade = simulate_fleet(initial_pods=12, total_jobs=96, limit_mb=2048)
mitigated_capped = simulate_fleet(initial_pods=12, total_jobs=96, limit_mb=2048, max_jobs_per_pod=5)
sized_normal = simulate_fleet(initial_pods=12, total_jobs=96, limit_mb=4096, max_jobs_per_pod=10)
sized_n_minus_2 = simulate_fleet(initial_pods=10, total_jobs=96, limit_mb=4096, max_jobs_per_pod=10)

for label, res in [("original_cascade", original_cascade), ("mitigated_capped", mitigated_capped),
                   ("sized_normal", sized_normal), ("sized_n_minus_2", sized_n_minus_2)]:
    print(f"{label:18s} -> {res}")

assert original_cascade.surviving_pods == 0 and original_cascade.oom_kills == 12
assert mitigated_capped.surviving_pods == 12 and mitigated_capped.oom_kills == 0 and mitigated_capped.queued_jobs == 36
assert sized_normal.surviving_pods == 12 and sized_normal.peak_working_set_mb == 2480 and sized_normal.queued_jobs == 0
assert sized_n_minus_2.surviving_pods == 10 and sized_n_minus_2.peak_working_set_mb == 2920
assert sized_n_minus_2.peak_working_set_mb / 4096 < 0.75
print("PASS")
```

### Interpret the output

At 96 concurrent jobs across 12 pods (8 jobs per pod), each pod's JVM heap is only `1,120 MiB` (`8 * 140 MiB`, or 70% of `-Xmx1600m`), yet its cgroup working set reaches `2,480 MiB`, exceeding `2,048 MiB` and collapsing all 12 pods in sequence as retried jobs pile onto survivors. Capping concurrency to 5 jobs per pod drops working set to `1,820 MiB` and stops the cascade immediately while safely queuing 36 jobs. Right-sizing to `4,096 MiB` handles all 96 jobs with zero queuing — even after losing two pods (10 survivors, `2,920 MiB` working set, 71.3% utilization).

### Try three variations

1. Raise `OFFHEAP_PER_JOB_MB` from `80` to `150` (simulating uncompressed high-DPI PDF images) and check whether `sized_n_minus_2` still stays below `4,096 MiB`.
2. Start `original_cascade` with `total_jobs=72` (6 jobs per pod = `2,040 MiB`, just 8 MiB under the limit) and then remove 1 pod (`initial_pods=11`) to see how thin headroom turns a single routine node drain into a full fleet collapse.
3. Add a `100 MiB` leak per hour over 8 hours to `BASE_OVERHEAD_MB` and verify how long `sized_normal` survives before hitting the 80% working-set alert threshold.

## 7. Hands-on lab B — Compare QoS classes, node overcommit and eviction order

Save the following script as `qos_eviction_sim.py` and run `python3 qos_eviction_sim.py`. It models a single worker node with `16,384 MiB` of allocatable memory and a `100 MiB` kubelet hard eviction threshold. It assigns Kubernetes QoS classes (`Guaranteed`, `Burstable`, `BestEffort`) and `oom_score_adj` values, simulates a memory burst that pushes `memory.available` below `100 MiB`, and verifies that kubelet evicts `BestEffort` pods first, then `Burstable` pods exceeding their memory request by the largest margin, leaving `Guaranteed` pods untouched.

```python
from dataclasses import dataclass

NODE_ALLOCATABLE_MB = 16384
EVICTION_HARD_MB = 100

@dataclass
class PodMem:
    name: str
    req_mb: int | None
    lim_mb: int | None
    cpu_eq: bool          # True when cpu request == cpu limit (and non-zero)
    used_mb: int

    @property
    def qos(self):
        if self.req_mb is None and self.lim_mb is None and not self.cpu_eq:
            return "BestEffort"
        if self.req_mb is not None and self.req_mb == self.lim_mb and self.cpu_eq:
            return "Guaranteed"
        return "Burstable"

    @property
    def oom_score_adj(self):
        if self.qos == "Guaranteed": return -997
        if self.qos == "BestEffort": return 1000
        return max(2, min(999, 1000 - int((1000 * (self.req_mb or 0)) / NODE_ALLOCATABLE_MB)))

    @property
    def excess_over_req(self):
        return self.used_mb - (self.req_mb or 0)

def kubelet_evict(pods):
    # Priority: 1) BestEffort / Burstable exceeding request (ranked by excess usage),
    #           2) Guaranteed / Burstable within request (ranked by oom_score_adj then usage)
    evicted = []
    remaining = list(pods)

    def available():
        return NODE_ALLOCATABLE_MB - sum(p.used_mb for p in remaining)

    while available() < EVICTION_HARD_MB and remaining:
        tier1 = [p for p in remaining if p.qos == "BestEffort" or (p.qos == "Burstable" and p.excess_over_req > 0)]
        if tier1:
            victim = max(tier1, key=lambda p: (p.qos == "BestEffort", p.excess_over_req))
        else:
            victim = max(remaining, key=lambda p: (p.oom_score_adj, p.used_mb))
        remaining.remove(victim)
        evicted.append(victim.name)
    return evicted, [p.name for p in remaining], available()

node_pods = [
    PodMem("db-proxy-g1",    req_mb=4096, lim_mb=4096, cpu_eq=True,  used_mb=3900),
    PodMem("ledger-burst-1", req_mb=1024, lim_mb=2048, cpu_eq=False, used_mb=1920),
    PodMem("ledger-burst-2", req_mb=1024, lim_mb=2048, cpu_eq=False, used_mb=1740),
    PodMem("search-burst-3", req_mb=4096, lim_mb=8192, cpu_eq=False, used_mb=6200),
    PodMem("report-best-1",  req_mb=None, lim_mb=None, cpu_eq=False, used_mb=1200),
    PodMem("metrics-g2",     req_mb=1536, lim_mb=1536, cpu_eq=True,  used_mb=1360),
]

sum_requests = sum(p.req_mb or 0 for p in node_pods)
sum_limits = sum(p.lim_mb or 0 for p in node_pods)
evicted, survivors, avail_after = kubelet_evict(node_pods)

print(f"requests={sum_requests}MiB limits={sum_limits}MiB overcommit={sum_limits/NODE_ALLOCATABLE_MB:.2f}x")
for p in node_pods:
    print(f"  {p.name:15s} qos={p.qos:10s} oom_score_adj={p.oom_score_adj:4d} excess={p.excess_over_req:4d}MiB")
print(f"evicted={evicted} avail_after={avail_after}MiB")

assert sum_requests <= NODE_ALLOCATABLE_MB and sum_limits > NODE_ALLOCATABLE_MB
assert evicted == ["report-best-1"]
assert "db-proxy-g1" in survivors and "metrics-g2" in survivors
assert avail_after == 1264

# Now remove BestEffort and push search + ledger burst harder so Burstable pods must be evicted
heavier_pods = [
    PodMem("db-proxy-g1",    req_mb=4096, lim_mb=4096, cpu_eq=True,  used_mb=4000),
    PodMem("ledger-burst-1", req_mb=1024, lim_mb=2048, cpu_eq=False, used_mb=1950),
    PodMem("ledger-burst-2", req_mb=1024, lim_mb=2048, cpu_eq=False, used_mb=1850),
    PodMem("search-burst-3", req_mb=4096, lim_mb=8192, cpu_eq=False, used_mb=7200),
    PodMem("metrics-g2",     req_mb=1536, lim_mb=1536, cpu_eq=True,  used_mb=1360),
]
evicted2, survivors2, avail2 = kubelet_evict(heavier_pods)
print(f"burst2 evicted={evicted2} avail_after={avail2}MiB")
assert evicted2 == ["search-burst-3"] and "db-proxy-g1" in survivors2 and avail2 > EVICTION_HARD_MB
print("PASS")
```

### Interpret the output

Even though total memory requests (`11,776 MiB`) sit comfortably inside the `16,384 MiB` node, total memory limits (`17,920 MiB`, 1.09x overcommit — plus an unbounded `BestEffort` pod) allow actual consumption to reach `16,320 MiB`, leaving only `64 MiB` available (below the `100 MiB` threshold). Kubelet evicts `report-best-1` (`BestEffort`, `oom_score_adj = 1000`) first, restoring `1,264 MiB` of headroom. In the second scenario with no `BestEffort` pod present, `search-burst-3` exceeds its `4,096 MiB` request by `3,104 MiB` (larger than `ledger-burst-1`'s `926 MiB` excess), so kubelet evicts `search-burst-3` while both `Guaranteed` pods (`oom_score_adj = -997`) remain untouched.

### Try three variations

1. Convert `ledger-burst-1` and `ledger-burst-2` to `Guaranteed` (`req_mb = lim_mb = 4096, cpu_eq = True`) and check whether `sum_requests` still fits on the `16,384 MiB` node — demonstrating why eliminating overcommit requires scaling node capacity first.
2. Lower `EVICTION_HARD_MB` vs raise it to `1024` (6.25% node reserve) and observe how much earlier kubelet intervenes before the Linux kernel host OOM killer can strike.
3. Give `ledger-burst-1` a `2048 MiB` request (`used_mb = 1950`, excess `-98 MiB`) and verify that staying below its request moves it out of tier-1 eviction.

## 8. Five interview questions and model answers

### 1. Our JVM heap metric showed 68% usage when Kubernetes reported `OOMKilled` with exit code 137. How is that possible?

Kubernetes enforces `limits.memory` at the Linux cgroup layer across the entire process tree, not just the JVM heap. Metaspace, JIT code cache, thread stacks, `DirectByteBuffer` pools, JNI/native library allocations and active file-backed page cache all count toward cgroup working set. I would compare `container_memory_working_set_bytes` against `limits.memory`, inspect runtime off-heap pools and cap `-Xmx` to 55–65% of the container limit alongside explicit direct-memory bounds.

### 2. Why did `kubectl top pod` show 92% memory usage on a healthy Go service without an OOM kill?

`kubectl top` reports working set (`memory.current - inactive_file`), whereas raw cgroup `memory.current` or naive RSS dashboards often include clean reclaimable `inactive_file` page cache. Even when working set is high, Go's `GOMEMLIMIT` aggressively runs GC before hitting the cgroup ceiling. I would inspect `memory.stat` (`anon`, `active_file`, `inactive_file`) and `memory.events` (`oom_kill`, `high`) to distinguish healthy file caching from genuine memory pressure.

### 3. What is the difference between `OOMKilled` and `Evicted`, and why do both happen during the same incident?

`OOMKilled` (exit code `137`) means the Linux kernel killed a process because its container hit `memory.max` or the host ran out of RAM completely. `Evicted` means kubelet proactively terminated a pod because node-wide `memory.available` dropped below `evictionHard`. I would check `kubectl describe node` for memory limit overcommit whenever `Burstable` pods experience both simultaneously during traffic bursts.

### 4. Why not just set `requests.memory: 512Mi` and `limits.memory: 8Gi` on every service so pods never OOM?

Wide gaps between memory requests and limits place pods in the `Burstable` QoS class and allow the scheduler to overcommit nodes heavily. Under correlated peak traffic, multiple pods burst at once, exhausting physical node RAM and triggering kubelet eviction storms or kernel host OOM kills. I would set `requests.memory == limits.memory` (`Guaranteed` QoS) for latency-sensitive production services and size the value from peak degraded-fleet working set.

### 5. How do you stop an OOM cascade before a memory-limit increase can roll out?

An OOM kill kills one pod and shifts its in-flight requests and retries onto surviving pods, pushing them over their limits too. I would immediately bound per-pod concurrency or shed non-critical batch load at the gateway or queue consumer so surviving pods stay below `memory.max`, then scale node capacity and roll out right-sized `Guaranteed` pods.

## 9. Closing the incident

The finance team caps per-pod export concurrency, moves `ledger-export-svc` to `4Gi` `Guaranteed` pods with explicit `-XX:MaxRAMPercentage=60.0` and `-XX:MaxDirectMemorySize=512m`, and replaces the heap-only alert with a working-set utilization and `oom_kill` alert. During the following quarter-end close, all twelve pods peak at 69% working set with zero restarts and zero evictions.

The post-incident review adds a single line to the capacity template: never size a container from heap metrics alone, and never raise a memory limit without checking whether the node can honor it.

**Next chapter — A Bad Deployment Caused Complete Downtime.** All twelve checkout replicas pass startup, report ready with zero restarts and answer every request in under 40 milliseconds. Why has the acquiring bank seen zero authorization requests for the last minute?

## Technical references

- [Kubernetes — Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Kubernetes — Pod Quality of Service Classes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)
- [Kubernetes — Node-pressure Eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)
- [Linux Kernel — Control Group v2 Memory Controller](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Go Documentation — A Guide to the Go Garbage Collector (`GOMEMLIMIT`)](https://tip.golang.org/doc/gc-guide)
