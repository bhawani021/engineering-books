# Chapter 31 — Kubernetes Pods Entered CrashLoopBackOff

*Distributed Systems Through Production Failures · Part 7 — Kubernetes and Cloud Infrastructure Failures*  
**Bhawani Shanker**

At 08:14 the scheduler places the first updated `customs-tariff-api` pod onto a worker node. The container image is already cached locally. The binary starts.

At 08:19 ten of sixteen pods show `CrashLoopBackOff`. Restart counts climb through three, four and five. Operators roll back to the previous image, and the rolled-back pods enter `CrashLoopBackOff` as well.

Kubernetes is doing exactly what it was instructed to do: restart any container that exits or fails its liveness contract, then wait longer each time before trying again.

This fictional incident follows a Kubernetes workload where an application startup crash and an impatient liveness probe trap the fleet in parallel restart loops. All measurements, identifiers and logs are illustrative. The labs model kubelet backoff math and probe budgets deterministically.

## 1. The container runtime lifecycle behind CrashLoopBackOff

A freight brokerage platform runs `customs-tariff-api` in the `logistics` namespace to classify cargo manifests and compute import duties before warehouses print shipping waybills. Sixteen replicas sustain 1,200 classifications per second during the morning dispatch window. Each replica loads a 420 MB harmonized tariff snapshot into memory at startup before accepting traffic.

`CrashLoopBackOff` is not a single root cause. It is a kubelet pod container waiting state indicating that a container started, terminated repeatedly and is now parked in an exponential restart timer (`10s`, `20s`, `40s`, `80s`, `160s`, capped at `300s`). Kubelet resets that backoff timer to zero only after the container stays running continuously for ten minutes.

```mermaid
flowchart TD
    S[Scheduler assigns Pod to Node] --> I[Run Init Containers sequentially]
    I -->|Non-zero exit| IB["Init:CrashLoopBackOff (Backoff timer)"]
    I -->|Exit 0| M[Start Main Container process]
    M --> SP{Startup Probe configured?}
    SP -->|Yes| SPC[Run Startup Probe until pass or fail]
    SP -->|No| LP[Start Liveness and Readiness Probes immediately]
    SPC -->|Success| LP
    SPC -->|Exceeds failureThreshold| K[Kubelet kills container]
    M -->|Process exits early| B["CrashLoopBackOff (10s to 300s)"]
    LP -->|Liveness fails| K
    K --> B
    B -->|Backoff timer expires| M
```

Two distinct paths feed the same `CrashLoopBackOff` status:

- **Process self-exit:** The container process terminates on its own because of a missing configuration key, invalid flag, corrupted file, unhandled exception or bad entrypoint (`exitCode` `1`, `2`, `126` or `127`).
- **Kubelet-initiated kill:** The process is still alive, often still initializing, when the liveness probe exhausts its `failureThreshold`. Kubelet sends `SIGTERM` (`exitCode` `143` if handled cleanly) and follows with `SIGKILL` (`exitCode` `137`) after `terminationGracePeriodSeconds`.

On this morning, version `3.18.2` changes the expected filename inside the mounted `tariff-signing` Secret from `signing.key` to `signing.pem`. Because the Secret is mounted as a volume rather than injected via a required `secretKeyRef`, kubelet starts the container without raising `CreateContainerConfigError`. The binary fails to open `/etc/tariff/signing.pem` and exits with code `1` in 180 milliseconds.

Simultaneously, a routine node-pool upgrade drains three worker nodes. Kubernetes reschedules six healthy `3.18.1` pods onto cold nodes while operators also trigger a rollback. Twelve pods download the 420 MB tariff snapshot concurrently over a shared 600 MB/s regional object-storage gateway. Cold startup stretches from 19 seconds to 57 seconds. The manifest has no `startupProbe` and sets `livenessProbe` to `initialDelaySeconds: 15`, `periodSeconds: 10`, `failureThreshold: 3` — a 45-second ceiling. Kubelet kills every warming `3.18.1` pod at second 45 before it finishes loading.

## 2. When a routine rollout locks the fleet in backoff

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 08:14 | Deployment `customs-tariff-api` rolls toward `3.18.2` (`maxSurge: 4`, `maxUnavailable: 2`) | Automation begins creating four new pods |
| 08:15 | Four `3.18.2` pods exit in <1 s and enter `CrashLoopBackOff` | Rollout stalls at 4 unavailable; 14 old pods still serve |
| 08:16 | Node-pool drain evicts six `3.18.1` pods across three nodes | Scheduler places six replacements on cold nodes |
| 08:17 | Rescheduled `3.18.1` pods are killed at 45 s by liveness probe | Healthy replica count drops from 14 to 8 |
| 08:19 | Operator runs `rollout undo`, creating four more cold `3.18.1` pods | Concurrent snapshot downloads slow warm-up to 57 s; ten pods now loop |
| 08:23 | Backoff timers reach 80 s–160 s; remaining six pods saturate at 98% CPU | Warehouse waybill printing stalls; freeze node drain and rollout |
| 08:27 | `kubectl logs --previous` separates exit `1` (`3.18.2`) from exit `143` (`3.18.1`) | Patch Deployment to add `startupProbe` (150 s budget) |
| 08:32 | Pods recreated in controlled waves of three finish loading in 24 s | Healthy capacity climbs back to 12 replicas |
| 08:41 | All 16 pods reach `Ready` with zero restarts over 10 minutes | Backoff counters clear; resume dispatch backlog |

### What kubelet reported on the two failing cohorts

```text
$ kubectl -n logistics get pods -l app=customs-tariff-api
NAME                                  READY   STATUS             RESTARTS        AGE
customs-tariff-api-6d9c7f8b4-2k9lm    0/1     CrashLoopBackOff   5 (2m31s ago)   7m
customs-tariff-api-5b4a8c1d2-9x4pq    0/1     CrashLoopBackOff   4 (74s ago)     6m
customs-tariff-api-5b4a8c1d2-7r1st    1/1     Running            0               3d
```

Inspecting each failing pod reveals two completely different termination signatures under the same `CrashLoopBackOff` label:

```text
# Cohort A — version 3.18.2 (missing mounted Secret key)
State:          Waiting
  Reason:       CrashLoopBackOff
Last State:     Terminated
  Reason:       Error
  Exit Code:    1
  Started:      08:16:10Z
  Finished:     08:16:10Z

# Cohort B — version 3.18.1 (killed mid-warmup by liveness probe)
State:          Waiting
  Reason:       CrashLoopBackOff
Last State:     Terminated
  Reason:       Error
  Exit Code:    143
  Started:      08:17:02Z
  Finished:     08:17:47Z
Events:
  Warning  Unhealthy  kubelet  Liveness probe failed: dial tcp 10.24.8.19:8080: connect: connection refused
  Normal   Killing    kubelet  Container tariff-api failed liveness probe, will be restarted
```

Between 08:17 and 08:32, effective fleet capacity dropped from 1,200 to 450 classifications per second while warehouse scanners automatically retried timed-out requests every five seconds. Manifest classification latency crossed the 15-second scanner timeout, halting parcel labeling at four distribution hubs. The incident lead separates unique shipment IDs awaiting duty calculation from duplicate scanner retries before prioritizing backlog drain.

## 3. Separate a process crash from a kubelet kill

A `CrashLoopBackOff` alert never justifies blindly deleting pods or repeating a rollback. Deleting a pod whose underlying Deployment template or probe budget is broken merely resets the backoff timer to 10 seconds and increases API-server and storage churn.

```mermaid
sequenceDiagram
    participant K as Kubelet
    participant C as Container (3.18.1)
    participant O as Object Storage
    K->>C: Start process (t=0s)
    C->>O: Download 420 MB tariff snapshot (needs 57s under contention)
    Note over K: initialDelaySeconds = 15s
    K->>C: Liveness probe #1 at t=15s -> connection refused
    K->>C: Liveness probe #2 at t=25s -> connection refused
    K->>C: Liveness probe #3 at t=35s -> connection refused
    Note over K: failureThreshold=3 reached (t=45s window)
    K->>C: SIGTERM -> Container exits (Exit Code 143)
    Note over K: Park container in CrashLoopBackOff (10s, 20s, 40s...)
```

### Step 1 — Read termination state and previous container logs

Always inspect the terminated instance rather than the currently waiting container. Because a restarting pod alternates between `Running` (briefly) and `CrashLoopBackOff`, `kubectl logs` without `--previous` often returns empty output or fails while the container is waiting.

```bash
kubectl -n logistics get pods -l app=customs-tariff-api -o wide
kubectl -n logistics describe pod customs-tariff-api-6d9c7f8b4-2k9lm
kubectl -n logistics logs customs-tariff-api-6d9c7f8b4-2k9lm -c tariff-api --previous --tail=50
kubectl -n logistics get events --field-selector involvedObject.name=customs-tariff-api-5b4a8c1d2-9x4pq --sort-by=.lastTimestamp
```

Map the observed status and exit code to the exact failure class before editing any manifest:

| Status / Exit Code | Typical Meaning | Primary Diagnostic Source |
|---|---|---|
| `CreateContainerConfigError` | Missing required `ConfigMap`/`Secret` referenced via `envFrom` or `valueFrom` | `kubectl describe pod` Events |
| `Init:CrashLoopBackOff` | Init container failed before main container ever started | `kubectl logs <pod> -c <init-name> --previous` |
| Exit `1` or `2` (fast exit) | Application startup error, missing volume file, bad CLI flag or panic | `kubectl logs <pod> -c <app> --previous` |
| Exit `126` or `127` | Non-executable entrypoint (`126`) or missing binary in image (`127`) | Image `ENTRYPOINT`/`CMD` and `describe pod` |
| Exit `143` (`128 + 15`) | Process received `SIGTERM` (liveness probe kill or eviction) and exited cleanly | `describe pod` Events (`Killing`, `Unhealthy`) |
| Exit `137` (`128 + 9`) | Process received `SIGKILL` (cgroup OOM kill or liveness kill after grace timeout) | `Last State.Reason` (`OOMKilled` vs `Error`) + Events |

### Step 2 — Check init containers, mounted config and secret keys

When a container exits with code `1` in under a second, compare what the binary expects against what kubelet actually projected into the container filesystem. Volume-mounted Secrets do not fail pod creation when an expected key name changes — kubelet happily mounts the existing keys, leaving the application to crash at runtime.

```bash
kubectl -n logistics get secret tariff-signing -o jsonpath='{.data}' | jq 'keys'
kubectl -n logistics get pod customs-tariff-api-6d9c7f8b4-2k9lm -o jsonpath='{.spec.initContainers[*].name}{"\n"}{.spec.containers[*].args}{"\n"}'
kubectl -n logistics logs customs-tariff-api-6d9c7f8b4-2k9lm -c fetch-tariff-db --previous
```

The Secret check confirms `tariff-signing` contains `["signing.key"]`, not `signing.pem`. No secret values are printed — only key names.

### Step 3 — Compare cold-start duration against probe budgets

For the `3.18.1` pods exiting with code `143` after exactly 45 seconds, compare observed initialization time against the liveness probe budget:

$$\text{Liveness startup budget} = \text{initialDelaySeconds} + (\text{failureThreshold} \times \text{periodSeconds})$$

With `initialDelaySeconds: 15`, `periodSeconds: 10`, `failureThreshold: 3` and `timeoutSeconds: 2`, kubelet executes probes at `t=15s`, `t=25s`, and `t=35s` (failing by `t=37s–45s` depending on probe start jitter and timeout). Under a 12-pod simultaneous cold start sharing 600 MB/s of gateway bandwidth, each 420 MB download requires roughly `(12 * 420) / 600 = 8.4s` of transfer time plus decompression, index construction and TLS handshakes — pushing total warm-up to 57 seconds. Every pod dies 12 seconds short of readiness, drops its partially built index, and repeats the cycle.

## 4. Stabilize without amplifying the restart storm

1. **Halt concurrent churn first.** Pause the node-pool drain (`kubectl uncordon` unaffected nodes and suspend the upgrade controller) and freeze the Deployment rollout so no new pods pile onto object-storage bandwidth.
2. **Fix the probe budget before replacing pods.** Keep the image pinned to verified `3.18.1` and patch the Deployment to add a `startupProbe` with a 150-second ceiling (`periodSeconds: 5`, `failureThreshold: 30`). Because a Deployment template edit creates a new ReplicaSet with fresh pods, it also bypasses the 160–300 second `CrashLoopBackOff` waiting timers accumulated on the stuck pods.
3. **Stagger recovery waves.** With `maxSurge: 3` and `maxUnavailable: 0`, only three pods warm up concurrently. Snapshot loading drops back to 24 seconds per pod, and healthy replicas recover without dropping the six working pods.
4. **Verify backoff reset.** Confirm all 16 pods remain `1/1 Ready` with `RESTARTS: 0` past the 10-minute kubelet reset window and drain the warehouse classification queue cleanly.

Never raise `livenessProbe.initialDelaySeconds` to 180 seconds as a lazy workaround. Doing so blinds kubelet to genuine deadlocks for three full minutes on every future start while still coupling startup timing to steady-state health checks.

## 5. Permanent controls for startup, config and probes

Separate the three probe contracts explicitly, and fail fast on missing configuration keys before the main binary starts:

```yaml
spec:
  containers:
    - name: tariff-api
      image: registry.internal/logistics/customs-tariff-api@sha256:9f2a...
      env:
        - name: TARIFF_SIGNING_KEY
          valueFrom:
            secretKeyRef:
              name: tariff-signing
              key: signing.pem
              optional: false
      startupProbe:
        httpGet:
          path: /healthz/startup
          port: 8080
        periodSeconds: 5
        timeoutSeconds: 2
        failureThreshold: 30        # 150s max cold-start window
      livenessProbe:
        httpGet:
          path: /healthz/live
          port: 8080
        periodSeconds: 10
        timeoutSeconds: 2
        failureThreshold: 3          # runs only after startupProbe succeeds
      readinessProbe:
        httpGet:
          path: /healthz/ready
          port: 8080
        periodSeconds: 5
        timeoutSeconds: 2
        failureThreshold: 2
```

Pair the manifest changes with four operational safeguards:

- **Decouple slow initialization with `startupProbe`:** Kubelet suppresses liveness and readiness probes until `startupProbe` succeeds once, giving slow cold starts up to 150 seconds while preserving a tight 30-second liveness detection window during steady state.
- **Keep `livenessProbe` strictly local:** Check only that the HTTP loop or worker thread pool is responsive. Never probe object storage, databases or upstream brokers inside liveness, or a transient dependency outage will restart the entire fleet simultaneously.
- **Explicit key contracts:** Use `optional: false` on required `secretKeyRef`/`configMapKeyRef` items (or a lightweight `initContainer` config-validator that prints clear missing-key errors) and run a CI schema diff between the image's required keys and the target environment's manifest before promotion.
- **Pre-warm or cache large artifacts:** Cache immutable tariff snapshots in a node-local volume or sidecar/DaemonSet mirror so concurrent pod restarts do not contend for a single regional gateway.

## 6. Hands-on lab A — Model kubelet CrashLoopBackOff progression and recovery delay

Save the following script as `crashloop_backoff.py` and run `python3 crashloop_backoff.py`. It uses only the Python standard library to simulate kubelet's exponential restart backoff (`10s`, `20s`, `40s`, `80s`, `160s`, capped at `300s`, reset after `600s` of continuous uptime). It compares a pod that crashes on startup, a pod killed by a 45-second liveness budget during a 57-second warm-up, an in-place fix applied while a pod sits in 300-second backoff versus a rollout replacement, and a pod protected by a 150-second `startupProbe`.

```python
from dataclasses import dataclass

BACKOFF_STEPS = [10, 20, 40, 80, 160, 300]
RESET_UPTIME_S = 600

@dataclass(frozen=True)
class PodOutcome:
    restarts: int
    ready_at_s: int | None
    last_exit_code: int | None
    final_backoff_s: int

def simulate_pod(warmup_s, probe_budget_s, config_ok_at_s=0,
                 max_time_s=900, startup_probe_budget_s=None):
    t = 0
    restarts = 0
    backoff_idx = 0
    last_exit = None
    effective_budget = startup_probe_budget_s or probe_budget_s

    while t < max_time_s:
        if t < config_ok_at_s:
            # App crashes immediately due to missing secret key (exit 1)
            t += 1
            restarts += 1
            last_exit = 1
        elif warmup_s > effective_budget:
            # Kubelet liveness/startup probe kills container (SIGTERM -> 143)
            t += effective_budget
            restarts += 1
            last_exit = 143
        else:
            ready_at = t + warmup_s
            if ready_at <= max_time_s:
                # Backoff resets after 600s of healthy uptime
                healthy_run = max_time_s - t
                final_bo = 0 if healthy_run >= RESET_UPTIME_S else BACKOFF_STEPS[min(backoff_idx, len(BACKOFF_STEPS) - 1)]
                return PodOutcome(restarts, ready_at, last_exit, final_bo)
            break
        wait = BACKOFF_STEPS[min(backoff_idx, len(BACKOFF_STEPS) - 1)]
        backoff_idx += 1
        t += wait

    return PodOutcome(restarts, None, last_exit, BACKOFF_STEPS[min(backoff_idx - 1, len(BACKOFF_STEPS) - 1)])

# 1. Missing secret key throughout window
bad_cfg = simulate_pod(warmup_s=24, probe_budget_s=45, config_ok_at_s=1000)
# 2. Config fixed, but 57s cold start exceeds 45s liveness budget
probe_kill = simulate_pod(warmup_s=57, probe_budget_s=45)
# 3. Secret key fixed at t=350s on existing pod (must wait out 300s backoff)
late_fix_existing = simulate_pod(warmup_s=24, probe_budget_s=45, config_ok_at_s=350)
# 4. Secret key fixed at t=350s via fresh pod replacement (backoff starts at 0)
fresh_pod_at_350 = simulate_pod(warmup_s=24, probe_budget_s=45, config_ok_at_s=0)
# 5. Cold start 57s protected by 150s startupProbe
with_startup = simulate_pod(warmup_s=57, probe_budget_s=45, startup_probe_budget_s=150)

for name, res in [
    ("bad_cfg", bad_cfg),
    ("probe_kill", probe_kill),
    ("late_fix_existing", late_fix_existing),
    ("fresh_pod_at_350", fresh_pod_at_350),
    ("with_startup", with_startup),
]:
    print(f"{name:18s} -> {res}")

assert bad_cfg.ready_at_s is None and bad_cfg.last_exit_code == 1 and bad_cfg.final_backoff_s == 300
assert probe_kill.ready_at_s is None and probe_kill.last_exit_code == 143
assert late_fix_existing.restarts == 6 and late_fix_existing.ready_at_s == 640
assert 350 + fresh_pod_at_350.ready_at_s == 374
assert with_startup.restarts == 0 and with_startup.ready_at_s == 57 and with_startup.final_backoff_s == 0
print("PASS")
```

### Interpret the output

The missing-config pod hits the 300-second backoff cap after six crashes (`1+10+1+20+1+40+1+80+1+160+1+300 = 616s`). Fixing the underlying Secret at `t=350s` does not wake that pod immediately: it remains parked until `t=616s` and only becomes ready at `t=640s`, 266 seconds later than a fresh pod created by a controlled Deployment rollout at `t=350s` (`t=374s`). Meanwhile, the `probe_kill` scenario loops forever with exit code `143` until the 150-second `startupProbe` allows the 57-second initialization to complete on attempt zero.

### Try three variations

1. Change `config_ok_at_s` to `50` and observe how quickly an early secret fix recovers compared to a late fix after backoff hits 300 seconds.
2. Lower `startup_probe_budget_s` to `55` for a 57-second warm-up and verify how a two-second underestimate flips zero restarts into an infinite `143` loop.
3. Extend `max_time_s` to `1500` for `late_fix_existing` and confirm `final_backoff_s` resets to `0` once healthy uptime exceeds 600 seconds.

## 7. Hands-on lab B — Probe budget versus cold-start contention

Save the following script as `probe_budget_sim.py` and run `python3 probe_budget_sim.py`. It models `n` pods starting concurrently while sharing a 600 MB/s object-storage gateway to download a 420 MB tariff snapshot (`base_init_s = 15s`, plus linear transfer and decompression overhead under concurrency). It compares an unthrottled 12-pod restart wave with no `startupProbe`, an unthrottled wave with a 150-second `startupProbe`, and a staggered wave capped at 3 warming pods (`maxSurge: 3`).

```python
SNAPSHOT_MB = 420.0
GATEWAY_MBPS = 600.0
BASE_INIT_S = 15.0
DECOMPRESS_PER_POD_S = 5.0

def warmup_time_s(concurrent_pods):
    # Shared download time + base process init + per-pod decompression/index build
    transfer_s = (concurrent_pods * SNAPSHOT_MB) / GATEWAY_MBPS
    # Simulate CPU/GC contention factor when many pods build indexes at once
    contention_s = max(0, concurrent_pods - 3) * 3.2
    return round(BASE_INIT_S + DECOMPRESS_PER_POD_S + transfer_s + contention_s, 1)

def run_wave(total_pods, max_concurrent, probe_budget_s):
    remaining = total_pods
    ready = 0
    elapsed = 0.0
    killed = 0
    while remaining > 0:
        batch = min(remaining, max_concurrent)
        w = warmup_time_s(batch)
        if w > probe_budget_s:
            killed += batch
            return {"ready": ready, "killed": killed, "elapsed_s": elapsed + probe_budget_s, "batch_warmup_s": w}
        elapsed += w
        ready += batch
        remaining -= batch
    return {"ready": ready, "killed": killed, "elapsed_s": round(elapsed, 1), "batch_warmup_s": warmup_time_s(min(total_pods, max_concurrent))}

unthrottled_tight = run_wave(total_pods=12, max_concurrent=12, probe_budget_s=45.0)
unthrottled_startup = run_wave(total_pods=12, max_concurrent=12, probe_budget_s=150.0)
staggered_tight = run_wave(total_pods=12, max_concurrent=3, probe_budget_s=45.0)
staggered_startup = run_wave(total_pods=12, max_concurrent=3, probe_budget_s=150.0)

for label, out in [
    ("unthrottled_tight", unthrottled_tight),
    ("unthrottled_startup", unthrottled_startup),
    ("staggered_tight", staggered_tight),
    ("staggered_startup", staggered_startup),
]:
    print(f"{label:22s} -> {out}")

assert unthrottled_tight["ready"] == 0 and unthrottled_tight["killed"] == 12
assert unthrottled_tight["batch_warmup_s"] == 57.2
assert unthrottled_startup["ready"] == 12 and unthrottled_startup["killed"] == 0
assert staggered_tight["ready"] == 12 and staggered_tight["batch_warmup_s"] == 22.1
assert staggered_startup["ready"] == 12 and staggered_startup["elapsed_s"] == 88.4
print("PASS")
```

### Interpret the output

Launching all 12 pods at once stretches each pod's warm-up to 57.2 seconds, causing a 100% kill rate against a 45-second liveness probe. Adding a 150-second `startupProbe` allows all 12 pods to survive in one wave (57.2 seconds total), while staggering restarts to 3 concurrent pods keeps per-pod warm-up at 22.1 seconds and brings the first 3 pods into production traffic in 22.1 seconds rather than waiting nearly a minute for all 12. Combining `startupProbe` with bounded surge protects both time-to-first-capacity and resilience against unexpected storage slowdowns.

### Try three variations

1. Cut `GATEWAY_MBPS` in half (`300.0`) to simulate regional storage degradation and check which combinations still achieve 12 ready pods.
2. Increase `SNAPSHOT_MB` to `900.0` (annual tariff catalog growth) and compute the minimum `startupProbe` `failureThreshold` needed at `periodSeconds: 5`.
3. Set `max_concurrent` to `4` and `6` to find the fastest safe wave size that restores 12 pods without exceeding a 45-second per-batch budget.

## 8. Five interview questions and model answers

### 1. A production pod is in `CrashLoopBackOff`. What are the first three commands you run?

I would run `kubectl describe pod` to inspect `Last State`, the termination exit code and recent kubelet events, then `kubectl logs <pod> -c <container> --previous` to capture stdout/stderr from the dead process, and `kubectl get events --sort-by=.lastTimestamp` scoped to the namespace. That sequence immediately separates an application crash from a probe kill or a config mount failure.

### 2. How do you distinguish an application crash from a liveness probe kill?

I would check `Last State.Exit Code` and the pod's Events list together. An application crash typically exits quickly with code `1` or `2` and logs a stack trace or config error with no kubelet `Killing` event. A liveness probe kill emits `Unhealthy` followed by `Killing` from kubelet and terminates the process with exit code `143` (`SIGTERM`) or `137` (`SIGKILL` after grace period).

### 3. Why did fixing the broken Secret not recover the `CrashLoopBackOff` pods immediately?

Because kubelet already placed those containers in exponential backoff up to 300 seconds, and volume-mounted Secret updates propagate asynchronously without interrupting an active backoff timer. I would trigger a controlled rollout or delete a bounded wave of pods once the configuration is verified, rather than waiting up to five minutes per pod or deleting the entire fleet at once.

### 4. Why use a `startupProbe` instead of setting a large `livenessProbe.initialDelaySeconds`?

I would use a `startupProbe` so kubelet can tolerate slow cold starts under contention while keeping steady-state deadlock detection fast once initialization completes. A large `initialDelaySeconds` delays liveness protection on every start even when the pod boots in five seconds, and still breaks if a cold start occasionally exceeds the fixed delay.

### 5. What is the difference between `CreateContainerConfigError`, `Init:CrashLoopBackOff` and `CrashLoopBackOff`?

`CreateContainerConfigError` means kubelet could not construct the container environment before starting any process, usually due to a missing required Secret or ConfigMap key. `Init:CrashLoopBackOff` means an init container ran and exited non-zero, blocking the main container from starting. `CrashLoopBackOff` means the main container started and exited or was killed repeatedly. I would inspect init container logs first whenever `Init:` appears in status.

## 9. Closing the incident

The brokerage platform adds a `startupProbe` to every service that loads external reference data and enforces explicit `optional: false` key contracts in CI. During the next node-pool upgrade, six pods reschedule onto cold nodes simultaneously, finish loading their tariff snapshots in 31 seconds and join the Service with zero restarts.

The post-incident review replaces the generic "`CrashLoopBackOff` alert" runbook link with a two-line decision tree: read `Last State.Exit Code` first, then read `Events`. Looking at the exit code before touching `rollout undo` would have cut nineteen minutes off the outage.

**Next chapter — Production Pods Were Repeatedly OOMKilled.** Every pod passes its startup probe, stays ready and serves healthy traffic for nine hours. Why does the Linux kernel suddenly terminate them with exit code 137?

## Technical references

- [Kubernetes — Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Kubernetes — Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Kubernetes — Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)
- [Kubernetes — Init Containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
- [Kubernetes — Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
