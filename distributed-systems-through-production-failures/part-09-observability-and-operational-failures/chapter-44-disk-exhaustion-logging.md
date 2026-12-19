# Chapter 44 — Logging Exhausted Production Disk Space

*Distributed Systems Through Production Failures · Part 9 — Observability and Operational Failures*  
**Bhawani Shanker**

At 16:41, all six `fulfillment-worker` nodes fail their readiness checks within ninety seconds of one another. Order packing stalls at two regional warehouses.

The engineer who turned on `LOG_LEVEL=DEBUG` thirty-three minutes earlier runs `df -h /` on `worker-01`. The root filesystem is at `100%` (`0` bytes available). `/var/log/fulfillment/app.log` has grown to 28.4 GB.

He runs `rm /var/log/fulfillment/app.log` and checks `df -h /` again.

The file is gone from the directory listing. The root filesystem still reports `100%` used.

Across the cluster, a second node (`webhook-02`) fails with the exact same `No space left on device` error—even though `df -h /` reports `41%` disk usage and 23 GB free.

This fictional incident follows a fulfillment fleet through two classic Linux storage exhaustion failures triggered by unbounded debug logging. The disk sizes, write rates and inode counts are illustrative. The two labs simulate block vs. inode exhaustion with open file descriptors and compare unbounded daily rotation against bounded rate-limited rotation.

## 1. How a diagnostic change took down production

The `fulfillment-worker` service polls shipping labels from an external carrier API and writes structured JSON logs to `/var/log/fulfillment/app.log`. A sibling service (`webhook-receiver`) dumps raw request bodies into per-request files under `/var/log/fulfillment/payloads/` whenever debug mode is enabled.

Both services run on virtual machines provisioned with a single 40 GB root volume (`/`). The OS binaries, container overlay layers, local SQLite checkpoint store, `/tmp` and `/var/log` all share the same block pool and inode table.

```mermaid
flowchart TD
    C[Carrier API 429 rate limit] --> R[Tight retry loop]
    R --> W[fulfillment-worker DEBUG]
    W -->|2.4 MB/s per node| L[/var/log/fulfillment/app.log]
    W --> P[/var/log/fulfillment/payloads/*.json]
    L --> ROOT[(Shared 40 GB root / filesystem)]
    P --> ROOT
    DB[Local checkpoint + /tmp + metrics agent] --> ROOT
    ROOT -->|100% blocks or 100% inodes| FAIL[ENOSPC across every process]
```

A nightly `cron` job runs `logrotate` at 00:00 UTC using `copytruncate` and keeps seven compressed archives. Under normal `INFO` logging (120 MB per node per day), the root volume hovers calmly around 38% full.

Nobody calculated how long 24 GB of free headroom lasts when debug logging meets an upstream retry storm.

### Two independent ways a filesystem runs out of space

| Resource | Checked with | Exhausted by | Symptom when full |
|---|---|---|---|
| Data blocks | `df -h` | Large files, unbounded error loops, unlinked open FDs | `ENOSPC` on writes; `df -h` shows `100%` |
| Inodes | `df -i` | Millions of tiny per-request dump or spool files | `ENOSPC` on file creation while `df -h` still shows free GB |
| Reserved root blocks | `tune2fs -l` | Non-root user hits 95% (default 5% reserved for `root`) | App gets `ENOSPC` while `root` shell still writes |

## 2. Thirty-three minutes from debug flag to `ENOSPC`

At 16:08, an engineer flips `LOG_LEVEL=DEBUG` and `DUMP_RAW_PAYLOADS=true` across the fulfillment fleet to inspect intermittent TLS resets from a parcel carrier. At 16:12, the carrier enforces a burst rate limit and returns `429 Too Many Requests`.

The worker's retry loop has a 50 ms backoff and no log deduplication. Each failed retry emits a 1.4 KB debug record plus stack context at ~1,800 records per second (~2.4 MB/s per node, or ~8.6 GB/hour). Combined with verbose HTTP header dumps, every worker node consumes its remaining 28 GB in just under 30 minutes.

### Incident timeline

| Time (UTC) | Observation | Decision |
|---|---|---|
| 16:08 | `LOG_LEVEL=DEBUG` and `DUMP_RAW_PAYLOADS=true` deployed fleet-wide | Monitor carrier TLS resets |
| 16:12 | Carrier API begins returning `429`; tight retry loop accelerates logging | No alert fires because disk alert checks once every 15 minutes |
| 16:39 | `worker-01` hits 95% (non-root `ENOSPC`); local checkpoint writes fail | Readiness probe fails; load balancer shifts load to peers |
| 16:41 | Remaining five workers cross 95–100% full; warehouse label printing halts | Page fulfillment and infrastructure on-call |
| 16:44 | Responder runs `rm /var/log/fulfillment/app.log` on `worker-01` | `df -h` stays at 100% (`app.log` still open in running worker) |
| 16:47 | `lsof +L1` reveals 28.4 GB deleted-but-open FD on PID 4182 | Revert debug flag and truncate/reload safely across workers |
| 16:51 | `webhook-02` still returns `ENOSPC` despite `df -h` showing 41% used | Run `df -i`; discover 2,621,440 of 2,621,440 inodes exhausted |
| 17:04 | Batch-delete payload dump files on webhooks; restart workers cleanly | Warehouse label printing resumes; backlog drains |

### The CLI output that fooled the first responder

```text
$ df -h /
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1   40G   40G     0 100% /

$ ls -lh /var/log/fulfillment/app.log
ls: cannot access '/var/log/fulfillment/app.log': No such file or directory

$ sudo lsof +L1 | grep fulfillment
worker   4182 appuser    7w   REG  259,1 30494269440     0 131902 /var/log/fulfillment/app.log (deleted)

$ df -i /   # on webhook-02
Filesystem       Inodes   IUsed IFree IUse% Mounted on
/dev/nvme0n1p1  2621440 2621440     0  100% /
```

## 3. Investigate why `rm` failed and why free GB still errored

### Step 1 — Understand deleted-but-open file descriptors

In POSIX filesystems, `rm` invokes `unlink(2)`. Unlinking removes the directory entry and decrements the inode's link count (`nlink`), but the kernel does **not** free the data blocks while any process holds an open file descriptor referencing that inode.

```mermaid
flowchart TD
    A[ENOSPC reported] --> B{df -h at 95-100%?}
    B -->|No| C{df -i at 100%?}
    C -->|Yes| D[Locate directory with millions of tiny files]
    C -->|No| E[Check per-user quotas or container overlay limit]
    B -->|Yes| F{du -sh / matches df -h?}
    F -->|No| G[Run lsof +L1 for deleted-but-open FDs]
    G --> H[Signal log reopen SIGHUP/USR1 or controlled restart]
    F -->|Yes| I[Truncate active log safely or clear rotated archives]
```

Because `worker` (PID 4182) kept file descriptor `7` open, `app.log` kept growing *invisibly* even after `rm` succeeded. Every new log line continued consuming blocks from the unlinked inode, which also explains why `du -sh /*` reported only 11.6 GB used while `df -h /` showed 40 GB used.

### Step 2 — Separate inode exhaustion from block exhaustion

On `webhook-02`, each debug payload file was only 1.8 KB, occupying one 4 KB block and one inode. Two million tiny files took under 10 GB of blocks—leaving `df -h` comfortably green—yet consumed every single inode in the ext4 table. Once `IFree` hit zero, neither the application nor `systemd` could create a single lock file, temporary file, or rotated log.

### Step 3 — Audit `logrotate`: `copytruncate` vs. atomic rename + reopen

Even if `logrotate` had fired mid-storm, its `copytruncate` directive carried two severe flaws:

| Rotation strategy | How it works | Failure mode under load |
|---|---|---|
| Daily cron + `copytruncate` | Copies `app.log` to `app.log.1`, then truncates `app.log` to 0 | Temporarily **doubles** disk usage during copy (fails on full disk) and loses lines written between copy and truncate |
| Size-based `create` + signal reopen (`SIGUSR1`/`SIGHUP`) | Atomically renames `app.log` to `app.log.1`, creates new `app.log`, signals process to reopen FD | Zero data loss, zero double-space spike; requires process to handle reopen signal |
| Structured stdout + runtime log driver | App writes to `stdout`/`stderr`; container runtime or `journald` enforces `max-size` and `max-file` | Decouples app from local filesystems; bounded strictly by host runtime budget |

## 4. Stabilize and recover safely

### Step 1 — Stop the write flood before reclaiming space

Revert `LOG_LEVEL` to `INFO` and disable `DUMP_RAW_PAYLOADS` first. Reclaiming 2 GB while a tight loop writes 2.4 MB/s buys less than fourteen minutes before the node fills again.

### Step 2 — Reclaim blocks without triggering an unlinked-FD trap

If the file has **not** been unlinked yet and you cannot restart the process immediately, truncate it in place (`: > /var/log/fulfillment/app.log` or `truncate -s 0 ...`)—only if the file was opened with `O_APPEND`, otherwise the process's file offset creates a sparse file until reopened. Better yet, send the process its log-reopen signal (`SIGUSR1`/`SIGHUP`) or perform a rolling restart one node at a time. For already-unlinked files like `worker-01`'s PID 4182, a controlled process restart (or reopening FD 7) is the clean way to release the kernel blocks.

### Step 3 — Clear inode-exhausted directories without blowing shell `ARG_MAX`

Do not run `rm /var/log/fulfillment/payloads/*.json` on two million files; glob expansion fails with `Argument list too long`. Use `find /var/log/fulfillment/payloads -type f -delete` (or `rsync -a --delete empty_dir/ payloads/`) while throttling I/O if disks are shared. Verify both `df -h` and `df -i` drop below 60% before re-admitting traffic.

## 5. Build hard boundaries into log management

Logging should never be able to kill the host it observes. The team installs five permanent controls:

1. **Isolate `/var/log` on a dedicated volume** (separate filesystem and inode table from `/`, `/tmp`, and application data). If logging hits its cap, application checkpoints, SSH and systemd keep running.
2. **Enforce strict size- and count-based rotation** via `maxsize` (e.g., 200 MB per file, `rotate 5`, total cap 1.2 GB) paired with `postrotate` signal reopen—or emit structured JSON to `stdout` managed by a bounded container log driver (`max-size: 100m`, `max-file: 5`) and `journald` (`SystemMaxUse=2G`).
3. **Rate-limit and deduplicate repetitive errors at the logger.** Keep the first N occurrences of a given `(error_code, callsite)` per window and emit a single summary record (`suppressed=1795`) rather than repeating the same stack trace 1,800 times per second.
4. **Time-box debug mode automatically.** Require a TTL (e.g., 15 minutes) and single-host or single-canary scope on any dynamic `DEBUG` override so debug logging automatically reverts to `INFO`.
5. **Alert on both burn rate and dual dimensions** (`disk_bytes_used > 70%`, `disk_inodes_used > 70%`, and `time_to_full < 4h`), plus an emergency disk-pressure shedder that drops `DEBUG` records automatically above 85% log-volume usage.

A hardened `logrotate` configuration paired with a systemd timer running every five minutes replaces nightly `copytruncate`:

```text
# /etc/logrotate.d/fulfillment
/var/log/fulfillment/app.log {
    maxsize 200M
    rotate 5
    compress
    delaycompress
    missingok
    notifempty
    create 0640 appuser appgroup
    postrotate
        systemctl kill -s USR1 fulfillment-worker.service
    endscript
}
```

On the same host, `/etc/systemd/journald.conf` caps system logs independently with `SystemMaxUse=2G`, `SystemKeepFree=4G` and `RateLimitBurst=5000` so journal storms cannot compete with application files.

## 6. Hands-on Lab A — Simulate block exhaustion, unlinked open FDs and inode exhaustion

Save the following script as `disk_and_inode_sim.py` and run `python3 disk_and_inode_sim.py`. It models a POSIX-like filesystem with separate block and inode pools plus open file descriptors, demonstrating why `rm` failed on `worker-01` and why `webhook-02` hit `ENOSPC` with 59% of its blocks still free.

```python
from dataclasses import dataclass, field

@dataclass
class Inode:
    ino: int
    size_mb: float = 0.0
    nlink: int = 1
    open_fds: int = 0

@dataclass
class Filesystem:
    max_mb: float
    max_inodes: int
    inodes: dict = field(default_factory=dict)
    directory: dict = field(default_factory=dict)
    next_ino: int = 1

    def used_mb(self):
        return sum(node.size_mb for node in self.inodes.values())

    def used_inodes(self):
        return len(self.inodes)

    def create_and_open(self, path):
        if self.used_inodes() >= self.max_inodes:
            raise OSError("ENOSPC: inode table exhausted")
        ino = self.next_ino
        self.next_ino += 1
        self.inodes[ino] = Inode(ino=ino, size_mb=0.0, nlink=1, open_fds=1)
        self.directory[path] = ino
        return ino

    def write(self, ino, mb):
        if self.used_mb() + mb > self.max_mb:
            raise OSError("ENOSPC: data blocks exhausted")
        self.inodes[ino].size_mb += mb

    def unlink(self, path):
        ino = self.directory.pop(path)
        node = self.inodes[ino]
        node.nlink -= 1
        if node.nlink == 0 and node.open_fds == 0:
            del self.inodes[ino]

    def close(self, ino):
        node = self.inodes[ino]
        node.open_fds -= 1
        if node.nlink == 0 and node.open_fds == 0:
            del self.inodes[ino]

# Scenario 1: worker-01 fills root blocks and operator runs rm while FD is open
fs1 = Filesystem(max_mb=100.0, max_inodes=1000)
app_fd = fs1.create_and_open("/var/log/fulfillment/app.log")
fs1.write(app_fd, 99.5)
fs1.unlink("/var/log/fulfillment/app.log")  # rm removes directory entry only
assert "/var/log/fulfillment/app.log" not in fs1.directory
assert fs1.used_mb() == 99.5  # Blocks NOT reclaimed while app_fd stays open!

# Closing FD (e.g., via process restart or reopen) immediately frees blocks
fs1.close(app_fd)
assert fs1.used_mb() == 0.0 and fs1.used_inodes() == 0

# Scenario 2: webhook-02 dumps tiny files and exhausts inodes with blocks free
fs2 = Filesystem(max_mb=100.0, max_inodes=50)
for i in range(50):
    fd = fs2.create_and_open(f"/var/log/fulfillment/payloads/{i}.json")
    fs2.write(fd, 0.2)  # 50 * 0.2 MB = 10 MB used (only 10% of blocks!)
    fs2.close(fd)

inode_error = False
try:
    fs2.create_and_open("/tmp/healthcheck.lock")
except OSError as exc:
    inode_error = "inode" in str(exc)

print(f"Scenario 1 after rm+close: used_mb={fs1.used_mb()}")
print(f"Scenario 2 df -h={fs2.used_mb()}/{fs2.max_mb}MB, df -i={fs2.used_inodes()}/{fs2.max_inodes}")
assert inode_error is True and fs2.used_mb() == 10.0
print("PASS")
```

### Read the results

In Scenario 1, `unlink()` removes `/var/log/fulfillment/app.log` from the directory listing while `used_mb()` remains pinned at `99.5` MB until `close(app_fd)` releases the final reference. In Scenario 2, creating `/tmp/healthcheck.lock` raises `ENOSPC` even though 90% of data blocks are free because all 50 inodes are occupied.

### Try three variations

1. **In-place truncation.** Add a `truncate(path)` method that sets `size_mb = 0.0` on the open inode without unlinking it. Verify `used_mb()` drops immediately while the FD stays valid.
2. **Separate `/var/log` mount.** Instantiate two `Filesystem` objects (`root_fs` and `log_fs`). Fill `log_fs` to 100% and verify `root_fs.create_and_open("/tmp/healthcheck.lock")` still succeeds.
3. **Reserved root blocks.** Reject non-root writes when `used_mb() > 0.95 * max_mb` while allowing `uid=0` writes up to `1.0 * max_mb`.

## 7. Hands-on Lab B — Bound an error storm with rate-limited logging and atomic rotation

Save the following script as `log_budget_and_rotation.py` and run `python3 log_budget_and_rotation.py`. It replays a 60-second `429` error storm (1,800 errors/sec) against an unbounded daily `copytruncate` logger and a rate-limited, size-rotated logger with disk-pressure shedding.

```python
from dataclasses import dataclass, field

@dataclass
class UnboundedLogger:
    disk_budget_mb: float
    used_mb: float = 0.0
    lines_written: int = 0
    out_of_space: bool = False

    def emit(self, size_kb):
        mb = size_kb / 1024.0
        if self.used_mb + mb > self.disk_budget_mb:
            self.out_of_space = True
            return False
        self.used_mb += mb
        self.lines_written += 1
        return True

@dataclass
class BoundedLogger:
    max_file_mb: float = 5.0
    max_files: int = 4          # Strict ceiling: 20 MB total
    burst_per_sec: int = 5      # Max full records per error key per second
    files: list = field(default_factory=lambda: [0.0])
    suppressed: dict = field(default_factory=dict)
    emitted_records: int = 0
    rotations: int = 0

    def total_mb(self):
        return sum(self.files)

    def _write_mb(self, mb):
        if self.files[-1] + mb > self.max_file_mb:
            # Atomic rename + reopen: append new active file, evict oldest
            self.files.append(0.0)
            self.rotations += 1
            if len(self.files) > self.max_files:
                self.files.pop(0)
        self.files[-1] += mb
        self.emitted_records += 1

    def log_second(self, error_key, count, size_kb, debug_count=0):
        # Emit up to burst_per_sec full lines + 1 summary line for suppressed repeats
        kept = min(count, self.burst_per_sec)
        dropped = count - kept
        for _ in range(kept):
            self._write_mb(size_kb / 1024.0)
        if dropped > 0:
            self.suppressed[error_key] = self.suppressed.get(error_key, 0) + dropped
            self._write_mb(0.25 / 1024.0)  # Compact summary line
        # Shed DEBUG logs automatically if log volume exceeds 85% of cap
        cap = self.max_file_mb * self.max_files
        if self.total_mb() < 0.85 * cap:
            for _ in range(debug_count):
                self._write_mb(size_kb / 1024.0)

unbounded = UnboundedLogger(disk_budget_mb=100.0)
bounded = BoundedLogger(max_file_mb=5.0, max_files=4, burst_per_sec=5)

for _second in range(60):
    for _ in range(1800):
        unbounded.emit(size_kb=1.4)
    bounded.log_second("carrier_429", count=1800, size_kb=1.4, debug_count=50)

print(f"Unbounded: used={unbounded.used_mb:.1f}MB, out_of_space={unbounded.out_of_space}")
print(f"Bounded:   used={bounded.total_mb():.2f}MB, emitted={bounded.emitted_records}, "
      f"suppressed={bounded.suppressed['carrier_429']}")

assert unbounded.out_of_space is True
assert bounded.total_mb() <= 20.0
assert bounded.suppressed["carrier_429"] == 60 * (1800 - 5)
assert bounded.emitted_records > 300  # Error visibility fully preserved
print("PASS")
```

### Read the results

Sixty seconds of an unbounded `429` storm writes nearly 148 MB and blows past the 100 MB budget before the first minute ends. The bounded logger captures five full error examples every second plus an exact suppressed count (`107,700` repeats accounted for), keeping total disk usage under 5 MB while guaranteeing it can never exceed the 20 MB rotation ceiling.

### Try three variations

1. **Multi-signature storm.** Send 1,800 `carrier_429` errors and 2 rare `db_corrupt` errors per second. Verify the per-key rate limiter suppresses `carrier_429` without ever dropping the rare `db_corrupt` errors.
2. **Simulate `copytruncate` spike.** Before rotating in `BoundedLogger`, temporarily require `total_mb() + files[-1] <= 20.0` (the temporary copy). Observe how `copytruncate` fails earlier than atomic rename + reopen.
3. **Log-to-metric shift.** Replace repeated retry log lines with a counter increment and emit only one structured summary on final retry exhaustion. Compare bytes written per minute.

## 8. Five interview questions and model answers

### 1. You ran `rm` on a 28 GB log file, yet `df -h` still shows 100% full. Why, and how do you fix it?

I would explain that `rm` only unlinks the directory entry; the kernel cannot free data blocks while a running process holds an open file descriptor to that inode. I would find the process with `lsof +L1`, then either send its log-reopen signal (`SIGUSR1`/`SIGHUP`) or perform a controlled restart so the descriptor closes and the blocks are reclaimed immediately.

### 2. Why can a service fail with `No space left on device` when `df -h` shows 60% free disk space?

I would immediately run `df -i` to check inode exhaustion, which happens when a process creates millions of tiny files (such as per-request debug dumps or temp files). I would also check whether a non-root user hit the 5% reserved root-block threshold or a container overlay/quota limit.

### 3. Why is `copytruncate` risky in `logrotate` compared to atomic rename plus signal reopen?

I would avoid `copytruncate` for high-volume logs because copying the active file temporarily doubles disk consumption—failing right when space is tight—and drops any log lines written between the end of the copy and the truncation. Atomic rename (`create`) paired with a `postrotate` reopen signal (`SIGUSR1`/`SIGHUP`) avoids both the space spike and data loss.

### 4. How do you prevent a burst of debug logging from taking down a production host?

I would mount `/var/log` on a separate bounded volume, enforce size-based rotation with a strict total retention cap, apply per-signature error rate limiting with suppressed-count summaries, automatically time-box any dynamic `DEBUG` override, and alert on both disk/inode utilization and time-to-full burn rate.

### 5. What should you do before deleting files during a live disk-exhaustion incident?

I would first stop the log storm (revert the debug level or throttle the tight retry loop) so space does not refill seconds later. I would capture a small representative sample of the failing log lines for post-incident diagnosis, avoid unlinking actively held descriptors blindly, and verify both `df -h` and `df -i` recover before restoring traffic.

## 9. Closing the incident

A month later, the shipping carrier throttles requests again during a flash sale. The fulfillment fleet logs five full examples of the `429` error per second plus suppressed counts, rotates cleanly on its isolated 10 GB `/var/log` mount, and keeps packing orders without a single `ENOSPC`.

With logging bounded and alerting tuned, the platform team turns to its next quarterly resilience goal: proving the disaster-recovery backups actually restore the business.

**Next chapter — Backups Existed but Recovery Failed.** On a scheduled recovery drill, the backup dashboard reports ninety-three consecutive green nights and the database restores in twelve minutes, yet an auditor opens an approved invoice and cannot retrieve the right document.

## Technical references

- [Linux man-pages — `unlink(2)` and open file descriptors](https://man7.org/linux/man-pages/man2/unlink.2.html)
- [Linux man-pages — `logrotate(8)` configuration and `copytruncate`](https://man7.org/linux/man-pages/man8/logrotate.8.html)
- [Linux man-pages — `df(1)` disk space and inode reporting](https://man7.org/linux/man-pages/man1/df.1.html)
- [systemd — `journald.conf(5)` storage caps and rate limiting](https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html)
- [Kubernetes — Logging architecture and node-level log rotation](https://kubernetes.io/docs/concepts/cluster-administration/logging/)
