# Chapter 24 — Automated Architecture Checks (Fitness Functions)

*Enterprise Architecture: From Zero to Expert · Part 6 — The Architect’s Toolkit: Frameworks, Diagrams, Decisions, and Automated Checks*  
**Bhawani Shanker**

> **Where we are:** Step 24 of 34 · Part 6 (The Architect’s Toolkit — Final Chapter of Part 6!) · Previously: Recording Decisions (ADRs) and Reference Blueprints (Ch 23) · Now: Automated Architecture Checks (Fitness Functions) · Next: Lightweight Governance: Guardrails Over Gates (Ch 25, Part 7)  
> **One-sentence big idea:** Architecture rules stored only in PDFs get ignored within 90 days — turn your most important rules and One-Way ADRs into **Fitness Functions** (automated unit tests for architecture) that catch drift automatically in CI/CD and production.

---

## Why PDF Architecture Rules Get Ignored Within 3 Months

Imagine an Enterprise Architect writes a crystal-clear rule in a wiki: *"The Checkout Service must never read directly from the Inventory database — always call the Inventory API."*

Everyone nods in the kickoff meeting. Three months later, a tight holiday deadline hits. A rushed developer notices the Inventory database credentials are handy, writes one "temporary" SQL query across domains, and ships it on Friday afternoon.

Nobody yells because no human architect reads every Pull Request across 40 teams. A year later, twelve services are tangled into that database, and you can no longer upgrade Inventory without breaking the whole company!

This slow, invisible decay is called **architecture drift**. Good intentions cannot stop drift — only **automation** can.

---

## Fitness Functions in Plain English: Unit Tests for Architecture

In *Building Evolutionary Architectures*, Neal Ford, Rebecca Parsons, and Patrick Kua gave automated architecture checks a brilliant name: **Fitness Functions**.

Forget the fancy biology origin of the word. In plain everyday English, **a Fitness Function is simply an automated test that checks whether your system still obeys an architecture rule**.

Think of it like **a modern car’s lane-keep sensor and automatic braking**. A printed driving manual sitting in the glovebox (a PDF architecture policy) does nothing when a tired driver drifts into the wrong lane at 2 a.m. A lane-keep sensor (a Fitness Function) beeps and gently steers the car back *the exact second* drift happens!

Developers already write unit tests to prove their *features* still work. Fitness Functions are unit tests that prove your *architecture* still works.

---

## A Simple 2-Way Map of Fitness Functions

You do not need to memorize ten academic categories. Just ask **two plain questions** about any automated architecture check:

1. **How wide is the check? (Scope)**
   - **Quick Single-Service Check (*Atomic*):** Inspects one codebase or service in seconds (e.g., *"Are there any circular imports inside this repo?"*).
   - **Whole-System Check (*Holistic*):** Tests how multiple services behave together (e.g., *"Does end-to-end Checkout stay under 400ms p95 under peak load?"*).
2. **When does it run? (Timing)**
   - **Run on Every PR (*Triggered*):** Blocks a bad Pull Request in CI/CD before it ever merges.
   - **Run Continuously (*Continual*):** Watches live production 24/7 (like synthetic probes, cloud drift scanners, or SLO monitors).

```mermaid
flowchart TB
    subgraph Triggered["Run on Every PR (CI/CD Gate)"]
        TA["Quick Check (Atomic)<br/>No Circular Imports · Secret Scan<br/>OpenAPI Compatibility"]
        TH["Whole-System Check (Holistic)<br/>Integration Load Test<br/>Contract Test Across Services"]
    end
    subgraph Continual["Run Continuously (Live Production)"]
        CA["Quick Check (Atomic)<br/>Cloud Region Residency Audit<br/>TLS Certificate Expiry Monitor"]
        CH["Whole-System Check (Holistic)<br/>End-to-End p95 Latency SLO<br/>Chaos Failover Drill"]
    end
```

---

## 6 Practical Architecture Rules to Automate in CI/CD Today

If you want immediate value tomorrow morning, start with these **six high-impact Fitness Functions**:

| # | Architecture Rule | Plain-English Failure It Prevents | How to Automate It |
|---|---|---|---|
| **1** | **No circular dependencies** | Module A imports B, B imports A — tangled "big ball of mud" | Dependency graph check (e.g., ArchUnit, import-linter, or Python script) on every PR |
| **2** | **No direct DB sharing across domains** | Checkout querying Inventory’s private tables directly | Manifest/IaC check verifying each service only holds credentials to its own DB |
| **3** | **Data residency check** | EU customer data accidentally deployed to a US cloud bucket | Policy-as-Code scan (OPA/Terraform check) validating `region` starts with `eu-` |
| **4** | **API backward compatibility** | Renaming or deleting a JSON field and crashing mobile apps | Automated OpenAPI/Protobuf schema diff in CI rejecting breaking changes |
| **5** | **Speed budget** | Slow queries or giant JS bundles creeping in one PR at a time | Automated benchmark failing the build if `p95_ms > budget` or bundle grows too big |
| **6** | **Security & secret scan** | Hardcoded API keys, open S3 buckets, or weak TLS shipped live | Automated secret scanner + IaC security check on every commit |

```mermaid
flowchart LR
    PR["Developer Opens<br/>Pull Request"] --> C1["1. No Cycles &<br/>No Shared DB"]
    C1 --> C2["2. Residency &<br/>Security Scan"]
    C2 --> C3["3. API Compatibility &<br/>Speed Budget"]
    C3 --> Gate{"All Fitness<br/>Checks Pass?"}
    Gate -- "Yes" --> Merge["Safe to Merge & Deploy"]
    Gate -- "No" --> Fix["Block PR + Print Exact<br/>Violated Rule & ADR Link"]
```

---

## The Golden Rule: Tie Every One-Way ADR to a CI Fitness Check

Here is how Part 6 locks together into one unstoppable toolkit:

1. You pick a lightweight framework rhythm (**Ch 21**).
2. You draw clear ArchiMate and C4 Diagrams-as-Code in Git (**Ch 22**).
3. You record every hard-to-reverse **One-Way Door** in a 1-page **ADR** (**Ch 23**).
4. **Right in that ADR**, you link an automated **Fitness Function** that enforces the decision on every Pull Request (**Ch 24**)!

When a build fails six months later, the CI pipeline does not just print a cryptic red `ERROR 42`. It prints:

> `FAIL [ADR-0014]: Service 'checkout-api' tried to connect directly to 'inventory-db'. Call Inventory HTTP API instead. See docs/adrs/ADR-0014.md.`

That one message teaches every new engineer the *rule* AND the *Chesterton’s Fence reason behind it* — without a single angry email or review meeting!

```mermaid
flowchart LR
    ADR["One-Way Door ADR<br/>(Ch 23: Why We Decided)"] --> FF["Automated Fitness Function<br/>(Ch 24: Code Check in CI)"]
    FF --> CI["Runs on Every PR<br/>& In Production"]
    CI -- "Drift Caught!" --> Msg["Blocks Build & Links<br/>Straight Back to ADR"]
```

---

## Easy way to remember this

Remember **"Sensor, Not Manual" (C-D-R-A-S-S)**:

- Think of a Fitness Function as a **car’s lane-keep sensor**, not a dusty manual in the glovebox.
- Automate the **6 core CI checks (C-D-R-A-S-S)**:
  - **C**ircular dependencies banned
  - **D**atabase sharing across domains banned
  - **R**esidency (EU stays in EU) enforced
  - **A**PI backward compatibility checked
  - **S**peed budget protected
  - **S**ecurity & secrets scanned
- **Pair every One-Way ADR with a Fitness Function** so decisions enforce themselves forever.

---

## Hands-On Python Labs

Both labs use Python 3’s standard library only. Run them to execute a real 3-rule CI architecture fitness suite and an ADR-linked API compatibility & speed-budget gate.

### Lab A — CI/CD Architecture Fitness Suite (Cycles, Shared DBs, Data Residency)

This script runs three automated architecture tests against service manifests: (1) detects circular service dependencies, (2) catches illegal cross-domain direct database access, and (3) verifies EU services stay inside approved EU cloud regions.

```python
"""Lab 24A: Automated CI Fitness Suite (Cycles, DB Ownership, Data Residency)."""
from dataclasses import dataclass


@dataclass(frozen=True)
class ServiceManifest:
    name: str
    domain: str
    region: str
    eu_customer_data: bool
    depends_on: tuple[str, ...]
    db_connections: tuple[str, ...]  # Format: "<owner-domain>-db"


def find_dependency_cycles(services: list[ServiceManifest]) -> list[str]:
    """Check #1: Ban circular dependencies between services using DFS."""
    graph = {s.name: list(s.depends_on) for s in services}
    visiting: set[str] = set()
    visited: set[str] = set()
    cycles: list[str] = []

    def dfs(node: str, path: list[str]) -> None:
        visiting.add(node)
        for nxt in graph.get(node, []):
            if nxt in visiting:
                cycles.append(" -> ".join(path + [nxt]))
            elif nxt not in visited:
                dfs(nxt, path + [nxt])
        visiting.remove(node)
        visited.add(node)

    for svc in graph:
        if svc not in visited:
            dfs(svc, [svc])
    return cycles


def run_fitness_suite(services: list[ServiceManifest]) -> list[str]:
    violations: list[str] = []

    # Rule 1: No circular dependencies (ADR-0005)
    for cycle in find_dependency_cycles(services):
        violations.append(f"[ADR-0005] Circular dependency detected: {cycle}")

    for s in services:
        # Rule 2: No direct cross-domain DB sharing (ADR-0014)
        for db in s.db_connections:
            if not db.startswith(f"{s.domain}-"):
                violations.append(
                    f"[ADR-0014] '{s.name}' (domain={s.domain}) directly accesses foreign DB '{db}'"
                )
        # Rule 3: EU customer data must stay in EU regions (ADR-0019)
        if s.eu_customer_data and not s.region.startswith("eu-"):
            violations.append(
                f"[ADR-0019] '{s.name}' handles EU data in non-EU region '{s.region}'"
            )

    return violations


def main() -> None:
    # A clean architecture passes all 3 fitness checks
    clean_services = [
        ServiceManifest("checkout-api", "checkout", "eu-central-1", True, ("inventory-api",), ("checkout-db",)),
        ServiceManifest("inventory-api", "inventory", "eu-central-1", False, (), ("inventory-db",)),
    ]
    assert run_fitness_suite(clean_services) == []

    # A drifted PR breaks all 3 rules at once!
    drifted_services = [
        ServiceManifest(
            "checkout-api", "checkout", "us-east-1", True, ("inventory-api",), ("checkout-db", "inventory-db")
        ),
        ServiceManifest("inventory-api", "inventory", "eu-central-1", False, ("checkout-api",), ("inventory-db",)),
    ]
    failures = run_fitness_suite(drifted_services)
    print("Caught CI fitness violations:")
    for f in failures:
        print(" ", f)

    assert len(failures) == 3
    assert any("ADR-0005" in f for f in failures)
    assert any("ADR-0014" in f for f in failures)
    assert any("ADR-0019" in f for f in failures)
    print("Lab 24A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Before bad code ever reaches production, a 50-line CI script catches a circular dependency (`checkout-api <-> inventory-api`), an illegal cross-domain DB shortcut (`inventory-db`), and an EU privacy residency violation (`us-east-1`), printing the exact ADR for each one.

### Lab B — ADR-Linked API Compatibility, Speed Budget & Security Fitness Gate

This script checks three more practical CI rules on every Pull Request: (1) backward-compatible API schemas (no removed fields or changed types), (2) p95 latency within the team’s speed budget, and (3) zero hardcoded secrets.

```python
"""Lab 24B: API Backward Compatibility, Speed Budget & Secret-Scan Fitness Gate."""


def check_api_backward_compatibility(
    v1_fields: dict[str, str],
    v2_fields: dict[str, str],
) -> list[str]:
    """Adding optional fields is safe; removing or changing existing field types breaks clients."""
    errors: list[str] = []
    for field, old_type in v1_fields.items():
        if field not in v2_fields:
            errors.append(f"[ADR-0021] Breaking API change: removed field '{field}'")
        elif v2_fields[field] != old_type:
            errors.append(
                f"[ADR-0021] Breaking API change: '{field}' changed type {old_type} -> {v2_fields[field]}"
            )
    return errors


def check_speed_and_security(
    p95_ms: int,
    budget_ms: int,
    config_lines: list[str],
) -> list[str]:
    errors: list[str] = []
    if p95_ms > budget_ms:
        errors.append(f"[ADR-0024] Speed budget exceeded: p95={p95_ms}ms > limit={budget_ms}ms")
    for line in config_lines:
        if "API_SECRET=" in line and not line.strip().endswith("${VAULT_REF}"):
            errors.append("[ADR-0027] Security fail: hardcoded API_SECRET found in config")
    return errors


def main() -> None:
    v1_contract = {"order_id": "string", "amount_cents": "int", "currency": "string"}

    # Safe v2: keeps all v1 fields and adds a new optional field
    safe_v2 = {"order_id": "string", "amount_cents": "int", "currency": "string", "coupon_code": "string"}
    safe_errors = check_api_backward_compatibility(v1_contract, safe_v2) + check_speed_and_security(
        p95_ms=210, budget_ms=300, config_lines=["API_SECRET=${VAULT_REF}"]
    )
    print("Safe PR errors:", safe_errors)

    # Risky v2: deletes 'currency', changes 'amount_cents' to string, blows latency, leaks secret!
    bad_v2 = {"order_id": "string", "amount_cents": "string"}
    bad_errors = check_api_backward_compatibility(v1_contract, bad_v2) + check_speed_and_security(
        p95_ms=540, budget_ms=300, config_lines=["API_SECRET=sk_live_987654321"]
    )
    print("Blocked PR errors:")
    for e in bad_errors:
        print(" ", e)

    assert safe_errors == []
    assert len(bad_errors) == 4
    print("Lab 24B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Safe additive API changes (`coupon_code`) sail straight through CI, while breaking contract deletions, latency regressions (`540ms > 300ms`), and hardcoded secrets are blocked instantly with clear ADR references.

**3 Quick Practice Ideas:**
1. In Lab A, add a check that fails if any service depends on more than 5 downstream services (catching overly coupled "god services").
2. In Lab B, add a JavaScript bundle-size budget check that fails if `frontend_bundle_kb > 250`.
3. Pick one One-Way ADR from your workplace (or from Chapter 23) and write down in two sentences how you could test it automatically on every Pull Request.

---

## Review & Interview Q&A

**Q1: What is an architectural Fitness Function in plain English?**  
**A:** It is an automated test (just like a unit test) that verifies an important architectural rule — such as no circular dependencies, fast p95 latency, backward-compatible APIs, or EU data residency — so architecture drift is caught automatically.

**Q2: Why do PDF architecture standards almost always fail over time?**  
**A:** Because developers do not re-read 80-page wikis before every Pull Request, especially under deadline pressure. Without automated guardrails in CI/CD, small shortcuts quietly pile up into painful architecture drift.

**Q3: What is the difference between a Quick (Atomic) check and a Whole-System (Holistic) check?**  
**A:** A **Quick (Atomic)** check runs on one single repo or service in seconds (like checking for circular imports or hardcoded secrets). A **Whole-System (Holistic)** check tests how multiple services work together (like end-to-end checkout latency or failover drills).

**Q4: What is the difference between a PR-Triggered check and a Continuous check?**  
**A:** **PR-Triggered** checks run inside CI/CD on every commit or Pull Request to block bad changes *before* they merge. **Continuous** checks run 24/7 in live production to catch runtime drift, latency spikes, or cloud misconfigurations.

**Q5: How do ADRs (Ch 23) and Fitness Functions (Ch 24) reinforce each other?**  
**A:** Every One-Way Door ADR explains *why* a critical rule exists, and its paired Fitness Function enforces that rule automatically in CI/CD — even linking straight back to the ADR when a build fails.

---

## 30-second chapter cheat sheet

- **PDF rules rot; automated tests protect:** Turn your key architecture rules into **Fitness Functions** — unit tests for architecture.
- **Classify every check two simple ways:** **Quick (Atomic)** vs. **Whole-System (Holistic)**, and **On Every PR (Triggered)** vs. **Continuous in Production**.
- **Automate the big 6 in CI/CD first:** No circular dependencies, no cross-domain DB sharing, data residency, API backward compatibility, speed budgets, and security/secret scans.
- **Pair every One-Way ADR with a CI Fitness Check** so failed builds explain both *what* broke and *why* the rule exists.
- **Part 6 complete!** You now hold the full Architect’s Toolkit: lightweight frameworks, clear ArchiMate/C4 diagrams-as-code, 1-page ADRs, Reference Blueprints, and automated Fitness Functions. Next, in Part 7, we turn these tools into lightweight **Governance, FinOps, Legacy Modernization, and Executive Leadership**.

**Next chapter — Lightweight Governance: Guardrails Over Gates.**

---

## References

- Neal Ford, Rebecca Parsons, Patrick Kua & Pramod Sadalage, *Building Evolutionary Architectures*, 2nd Edition (O’Reilly, 2023)
- ArchUnit (Automated Architecture Fitness Tests for JVM) — https://www.archunit.org/
- Open Policy Agent (OPA) for Policy-as-Code & Cloud Residency Checks — https://www.openpolicyagent.org/
- OpenAPI Diff (`oasdiff`) for Automated API Backward-Compatibility Checks — https://github.com/oasdiff/oasdiff
- Sam Newman, *Building Microservices*, 2nd Edition (Evolutionary Architecture & Automated Guardrails, O’Reilly, 2021)
