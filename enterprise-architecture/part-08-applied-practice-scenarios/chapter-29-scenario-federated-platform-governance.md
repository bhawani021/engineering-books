# Chapter 29 — Practice 1 (Level 1) — Fixing a Slow Architecture Review Board

*Enterprise Architecture: From Zero to Expert · Part 8 — Step-by-Step Practice Scenarios*  
**Bhawani Shanker**

> **Where we are:** Step 29 of 34 · Part 8 (Practice Scenarios — Level 1 of 6) · Skills practiced: Ch 3, Ch 20, Ch 23, Ch 24, Ch 25 · Next: Modernizing a 20-Year Monolith (Ch 30)  
> **One-sentence big idea:** When a central Architecture Review Board inspects every change by hand, teams either stall or sneak around it — the fix is a **3-tier risk ladder** backed by **IDP Golden Paths**, **automated CI guardrails**, and **expiring waivers**.

---

## Welcome to Part 8: Putting Your Skills to Work

You have now learned the full Enterprise Architecture toolkit across Parts 1 through 7. In Part 8, we practice using those tools on six realistic company problems, starting with a focused **Level 1** governance challenge and building up to a full **Level 6** Chief Architect capstone.

Each chapter points straight back to the earlier chapters you are applying so the whole book clicks into one practical mental model.

---

## 1. The Situation (Plain Brief)

Meet **FinFlow**, a fast-growing financial SaaS company with **600 engineers** organized into 75 product squads. Three years ago, when FinFlow had only 90 engineers, a weekly **Architecture Review Board (ARB)** kept systems clean and safe.

Today, that exact same weekly meeting has turned into a traffic jam:
- **Wait times exploded:** Getting a design approved jumped from **4 days to 38 days**.
- **Senior architects are buried:** Principal and Enterprise Architects spend **70% of their week** reading slide decks and sitting in review meetings instead of coaching teams or improving standards.
- **Shadow IT is spreading:** Frustrated by the 38-day wait, **31% of product teams** quietly ship changes straight to production without telling the board.

The CTO gives you **two quarters (24 weeks)** to fix governance. You must bring typical wait times under 2 days, drop shadow bypasses under 5%, and keep FinFlow audit-ready for financial regulators.

---

## 2. What Is Broken Today (As-Is)

Why did a well-meaning board collapse at 600 engineers? Let's diagnose it using the lenses we built earlier:

1. **Everything is treated like a one-way door (Ch 23):** A squad adding a harmless internal field waits in the exact same queue as a squad adopting a brand-new database engine.
2. **Blurry role boundaries (Ch 3):** Enterprise Architects are reviewing local code-level choices that belong to Software and Solution Architects inside the squads.
3. **Human gates instead of automated guardrails (Ch 24 & Ch 25):** Architects manually check TLS settings, logging formats, and cloud tags inside PowerPoint slides instead of letting CI pipelines verify real code.
4. **No paved road (Ch 20):** Teams have to wire up security, observability, and deployment pipelines from scratch, so every team invents a slightly different setup.

```mermaid
flowchart LR
    Squads["75 Product Squads (600 Engineers)"] -->|"69% wait in line"| Queue["Single Weekly ARB Queue (38-Day Wait)"]
    Squads -->|"31% sneak around"| Shadow["Shadow Changes (Unchecked in Production)"]
    Queue -->|"Eats 70% of week"| Arch["Central Architects (Burned Out)"]
    Arch --> Prod["Approved Production Releases"]
    Shadow --> Prod
```

Notice the painful irony: the stricter and slower the board became, the *less* safe FinFlow actually got, because nearly a third of changes bypassed review completely.

---

## 3. Our Target Plan & Key ADR

Instead of hiring 15 more bureaucrats to read more slide decks, we apply **Guardrails Over Gates (Ch 25)** and write our core decision as a crisp **Architecture Decision Record (Ch 23)**.

### ADR-029: Replace Central ARB with 3-Tier Federated Governance

- **Status:** Accepted
- **Context:** A single weekly ARB cannot review 100+ monthly changes across 600 engineers without causing 38-day delays and 31% shadow bypasses.
- **Decision:** Route every architecture change into **one of three risk tiers** based on blast radius and reversibility, backed by **IDP Golden Paths (Ch 20)**, **CI Fitness Functions (Ch 24)**, and **90-day expiring waivers**.
- **Consequences:** Roughly 75% of changes clear automatically in minutes with zero meetings. Senior architects reclaim 50%+ of their week to build reusable standards and coach teams on genuinely hard problems.

### The 3-Tier Governance Ladder

| Risk Tier | Share of Changes | What Qualifies? | Who Reviews? | Target SLA |
|---|---|---|---|---|
| **Tier 1 (Low / Two-Way Door)** | ~75% | Uses an IDP Golden Path; no new DB engine; no cross-domain PII movement | **Nobody (CI Bot only)** | **< 15 minutes** |
| **Tier 2 (Medium / Domain)** | ~20% | New internal service, API contract change, or approved-list library inside one domain | **Domain Architect + Peer Squad (Async 1-page ADR)** | **48 hours** |
| **Tier 3 (High / One-Way Door)** | ~5% | New database tech, external PII sharing, core ledger change, or >\$250k vendor lock-in | **Focused Architecture Council (Pre-read ADR)** | **5 business days** |

```mermaid
flowchart TD
    PR["Squad Opens PR or 1-Page ADR"] --> Router["Automated Tier Router in CI"]
    Router -->|"Tier 1 (75%): Golden Path + Low Risk"| CI["CI Fitness Functions (Security, Tags, OTel)"]
    CI -->|"All Checks Pass"| Ship1["Auto-Approved in Minutes"]
    Router -->|"Tier 2 (20%): Domain Scope"| Guild["Domain Architect Async Review (48h SLA)"]
    Guild --> Ship2["Approved via Git Comment"]
    Router -->|"Tier 3 (5%): Enterprise / One-Way Door"| Council["Focused Architecture Council (5-Day SLA)"]
    Council --> Ship3["Recorded Enterprise ADR"]
```

### The Secret Weapon: Expiring Waivers

Real businesses sometimes need a temporary exception to hit a vital launch date. Under old governance, "temporary" exceptions lived forever and turned into permanent security holes.

Under our new rule, every exception is stored as a tiny YAML/JSON record in Git with four mandatory fields: **ADR link**, **named Director/VP owner**, **mitigating control**, and a hard **90-day expiry date**. On Day 91, the CI pipeline automatically blocks deployments until the team either fixes the debt or gets an explicit executive renewal.

---

## 4. Step-by-Step Rollout (2 Quarters / 24 Weeks)

You cannot flip a switch overnight without panicking auditors and engineers. Here is the clean 4-step rollout:

```mermaid
flowchart LR
    S1["Weeks 1-4: Publish 3 Tiers & Clear Backlog"] --> S2["Weeks 5-12: Launch 3 IDP Golden Paths + CI Checks"]
    S2 --> S3["Weeks 13-20: Start Domain Guilds + Waiver Expiry Gate"]
    S3 --> S4["Weeks 21-24: Measure Results & Retire Old ARB"]
```

- **Weeks 1–4 (Stop the Bleeding):** Publish the 3-tier rubric on one page. Immediately auto-clear every Tier 1 item stuck in the 38-day backlog. Cut the weekly ARB meeting down to Tier 3 items only.
- **Weeks 5–12 (Build the Paved Road — Ch 20 & Ch 24):** Partner with Platform Engineering to launch 3 high-demand IDP Golden Paths (Backend API, Async Worker, Web Frontend) with pre-wired TLS, OpenTelemetry, and CI fitness checks.
- **Weeks 13–20 (Federate & Enforce — Ch 3 & Ch 25):** Empower 6 Domain Architects (embedded in product groups) to handle Tier 2 reviews asynchronously in Git with a strict 48-hour SLA. Turn on the automated **Expired Waiver Blocker** in CI.
- **Weeks 21–24 (Prove the Win):** Publish a live Governance Health Dashboard showing median wait time (**38d -> 1.4d**), bypass rate (**31% -> 2%**), Golden Path adoption (**82%**), and architect meeting load (**70% -> 18%**).

---

## Easy way to remember this

Think of **Airport Security Lanes** — and remember the four-letter playbook **T-G-A-W**:
- **T — Tier the risk:** Do not put a traveler with a backpack (Tier 1) in the same inspection line as a cargo freight container (Tier 3).
- **G — Golden Path the default:** Give 75% of travelers a smooth **TSA PreCheck lane** (the IDP) so the safe path is also the fastest path.
- **A — Automate the checks:** Let X-ray machines (CI fitness functions) inspect bags in seconds instead of asking senior architects to unpack every suitcase by hand.
- **W — Waivers always expire:** Every temporary pass has a printed expiration date enforced by the boarding gate (CI).

---

## Hands-On Labs

Both labs below use only Python 3's standard library. Copy either script into a `.py` file and run it with `python3`.

### Lab 29A — Slow Central ARB vs. 3-Tier Fast Governance Queue Simulator

This simulation pushes **120 realistic architecture changes** (90 Tier 1, 24 Tier 2, 6 Tier 3) over 12 weeks through both the old **Central ARB** and our new **3-Tier Federated Model**, comparing average wait time, remaining backlog, and senior architect hours spent reviewing.

```python
"""Lab 29A: Compare a bottlenecked Central ARB against 3-Tier Federated Governance."""

from collections import deque


def build_quarter_workload():
    """Return 12 weeks of changes: 10 changes per week (75% T1, 20% T2, 5% T3)."""
    workload = []
    change_id = 1
    for week in range(1, 13):
        # Every week brings 7-8 Tier 1, 2 Tier 2, and 0-1 Tier 3 changes
        tiers = ["T1"] * 7 + ["T2"] * 2 + (["T3"] if week % 2 == 0 else ["T1"])
        for tier in tiers:
            workload.append({"id": change_id, "week": week, "tier": tier})
            change_id += 1
    return workload


def simulate_central_arb(workload, weekly_slots=5, hours_per_review=4.0, total_arch_hours=40.0):
    """Old world: every change waits for one weekly ARB with 5 slots."""
    queue = deque()
    wait_days = []
    arch_hours_used = 0.0

    for week in range(1, 13):
        for item in workload:
            if item["week"] == week:
                queue.append(item)

        reviewed = 0
        while queue and reviewed < weekly_slots:
            item = queue.popleft()
            # Minimum 4 days to prepare slides + 7 days per week spent waiting
            waited = 4 + (week - item["week"]) * 7
            wait_days.append(waited)
            arch_hours_used += hours_per_review
            reviewed += 1

    avg_wait = round(sum(wait_days) / len(wait_days), 1)
    arch_load_pct = round((arch_hours_used / (12 * total_arch_hours)) * 100, 1)
    return {
        "reviewed": len(wait_days),
        "backlog": len(queue),
        "avg_wait_days": avg_wait,
        "arch_load_pct": arch_load_pct,
    }


def simulate_tiered_governance(workload, total_arch_hours=40.0):
    """New world: T1 auto-clears in CI, T2 async domain review, T3 focused council."""
    wait_days = []
    central_arch_hours = 0.0

    for item in workload:
        if item["tier"] == "T1":
            wait_days.append(0.1)         # ~2 hours in automated CI checks
        elif item["tier"] == "T2":
            wait_days.append(1.5)         # 48h async Domain Architect SLA
            central_arch_hours += 0.5     # Light spot-check only
        else:
            wait_days.append(4.0)         # Focused Council with 5-day SLA
            central_arch_hours += 3.0     # Deep focus on true one-way doors

    avg_wait = round(sum(wait_days) / len(wait_days), 1)
    arch_load_pct = round((central_arch_hours / (12 * total_arch_hours)) * 100, 1)
    return {
        "reviewed": len(wait_days),
        "backlog": 0,
        "avg_wait_days": avg_wait,
        "arch_load_pct": arch_load_pct,
    }


def main():
    workload = build_quarter_workload()
    old = simulate_central_arb(workload)
    new = simulate_tiered_governance(workload)

    print("Old Central ARB      :", old)
    print("New 3-Tier Governance:", new)

    assert len(workload) == 120
    assert old["backlog"] == 60
    assert old["avg_wait_days"] >= 20.0
    assert new["backlog"] == 0
    assert new["avg_wait_days"] <= 1.0
    assert new["arch_load_pct"] < 15.0
    print("Lab 29A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** When 10 changes arrive every week and a central board only has 5 review slots, the queue grows forever — leaving **60 unreviewed changes** in backlog by Week 12 while consuming 50%+ of central architect capacity. Splitting the exact same 120 changes into 3 tiers clears **all 120 changes** with **zero backlog**, drops average wait time under **1 day**, and frees over **90%** of central architect review hours.

---

### Lab 29B — Automatic PR Tier Router & Expired-Waiver Blocker

This lab builds the exact CI guardrail script FinFlow puts into GitHub Actions or GitLab CI. It inspects every change, assigns Tier 1/2/3 automatically, checks required fitness rules, and blocks deployments if a temporary waiver has expired.

```python
"""Lab 29B: Automated PR Tier Router and Expiring-Waiver CI Gate."""

from datetime import date


def classify_and_gate(change, today):
    """Assign risk tier, verify CI fitness checks, and enforce waiver expiry."""
    reasons = []

    # 1. Determine Risk Tier (highest risk rule wins)
    if change["new_db_engine"] or change["cross_domain_pii"] or change["annual_cost_usd"] > 250_000:
        tier = "TIER_3_COUNCIL"
    elif (not change["uses_golden_path"]) or change["new_public_api"]:
        tier = "TIER_2_DOMAIN_ASYNC"
    else:
        tier = "TIER_1_AUTO_CI"

    # 2. Run automated fitness checks (Ch 24)
    missing_checks = [k for k, ok in change["ci_checks"].items() if not ok]
    waiver = change.get("waiver")

    if not missing_checks:
        return {"id": change["id"], "tier": tier, "status": "ALLOW", "reason": "All CI guardrails passed"}

    # 3. If a check failed, allow ONLY with a valid, unexpired waiver
    if waiver:
        expiry = date.fromisoformat(waiver["expires_on"])
        if expiry >= today and waiver.get("owner") and waiver.get("adr_id"):
            days_left = (expiry - today).days
            return {
                "id": change["id"],
                "tier": tier,
                "status": "ALLOW_WITH_WAIVER",
                "reason": f"Waiver {waiver['adr_id']} valid ({days_left}d left) for {missing_checks}",
            }
        reasons.append(f"Waiver expired on {waiver['expires_on']} for {missing_checks}")
    else:
        reasons.append(f"Failed CI fitness checks without waiver: {missing_checks}")

    return {"id": change["id"], "tier": tier, "status": "BLOCK", "reason": "; ".join(reasons)}


def main():
    today = date(2026, 6, 15)
    changes = [
        {
            "id": "PR-101-invoice-field",
            "uses_golden_path": True, "new_public_api": False,
            "new_db_engine": False, "cross_domain_pii": False, "annual_cost_usd": 0,
            "ci_checks": {"tls_enforced": True, "otel_enabled": True, "owner_tag": True},
        },
        {
            "id": "PR-102-custom-worker",
            "uses_golden_path": False, "new_public_api": True,
            "new_db_engine": False, "cross_domain_pii": False, "annual_cost_usd": 12_000,
            "ci_checks": {"tls_enforced": True, "otel_enabled": False, "owner_tag": True},
            "waiver": {"adr_id": "ADR-312", "owner": "vp-payments", "expires_on": "2026-07-15"},
        },
        {
            "id": "PR-103-stale-exception",
            "uses_golden_path": True, "new_public_api": False,
            "new_db_engine": False, "cross_domain_pii": False, "annual_cost_usd": 0,
            "ci_checks": {"tls_enforced": True, "otel_enabled": False, "owner_tag": True},
            "waiver": {"adr_id": "ADR-205", "owner": "dir-billing", "expires_on": "2026-05-01"},
        },
        {
            "id": "PR-104-new-graph-db",
            "uses_golden_path": False, "new_public_api": False,
            "new_db_engine": True, "cross_domain_pii": True, "annual_cost_usd": 310_000,
            "ci_checks": {"tls_enforced": True, "otel_enabled": True, "owner_tag": True},
        },
    ]

    results = {c["id"]: classify_and_gate(c, today) for c in changes}
    for res in results.values():
        print(f"{res['id']:24s} -> {res['tier']:20s} | {res['status']:17s} | {res['reason']}")

    assert results["PR-101-invoice-field"]["tier"] == "TIER_1_AUTO_CI"
    assert results["PR-101-invoice-field"]["status"] == "ALLOW"
    assert results["PR-102-custom-worker"]["tier"] == "TIER_2_DOMAIN_ASYNC"
    assert results["PR-102-custom-worker"]["status"] == "ALLOW_WITH_WAIVER"
    assert results["PR-103-stale-exception"]["status"] == "BLOCK"
    assert results["PR-104-new-graph-db"]["tier"] == "TIER_3_COUNCIL"
    print("Lab 29B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Governance stops relying on human memory. `PR-101` clears automatically in Tier 1, `PR-102` ships safely under a valid 30-day waiver, `PR-103` gets blocked automatically because its waiver expired in May, and `PR-104` routes straight to the Tier 3 Council.

**3 Quick Practice Ideas:**
1. In Lab 29A, increase weekly changes from 10 to 20 (simulating FinFlow doubling to 1,200 engineers) and see how both models behave.
2. In Lab 29B, add a 14-day warning status (`ALLOW_EXPIRING_SOON`) so teams get alerted in Slack *before* their waiver blocks a Friday release.
3. Look at the last five changes your own team shipped and classify each one into Tier 1, Tier 2, or Tier 3.

---

## 5 Realistic Executive & Panel Questions (Plain Answers)

**Q1 (Chief Risk Officer): "If 75% of changes skip the Architecture Board, won't we fail our financial audit?"**  
**A:** Actually, audits get *stronger*. Today, 31% of teams bypass the board completely, leaving zero audit trail. Under Tier 1, 100% of changes run through automated CI checks that produce tamper-proof logs proving encryption, tracing, and ownership on every single deploy.

**Q2 (VP of Engineering): "What stops a clever team from lying and marking a Tier 3 database change as Tier 1?"**  
**A:** Humans do not pick their own tier by honor system. Our CI pipeline scans Terraform and dependency files directly — if a PR adds a new database module, touches a PII tag, or crosses a cost threshold, the bot automatically escalates it to Tier 3.

**Q3 (Principal Architect): "If Domain Architects do Tier 2 reviews, won't our six domains drift apart?"**  
**A:** No, because all Domain Architects meet for 45 minutes once a week in a lightweight **Architecture Guild**. They review patterns, share tricky Tier 2 ADRs, and feed common needs back into the shared IDP Golden Paths.

**Q4 (CFO): "How much does building an Internal Developer Platform cost, and when does it pay back?"**  
**A:** A small 4-engineer Platform squad costs roughly \$800k/year, while 38-day review delays across 600 engineers waste over \$4M/year in idle waiting and rework. Even a 10-day drop in lead time pays back the platform investment in under a quarter.

**Q5 (Product Manager): "What if a Domain Architect goes on vacation and misses the 48-hour Tier 2 SLA?"**  
**A:** Every domain names a rotating backup reviewer. If nobody responds within 48 business hours, the PR automatically escalates to the backup or clears with a logged SLA-breach alert — governance is never allowed to silently stall delivery.

---

## 30-second chapter cheat sheet

- **Slow boards create shadow IT:** A 38-day wait does not create safety; it drives 31% of teams to bypass governance completely.
- **Sort changes into 3 risk tiers:** Tier 1 (75%, auto-CI in minutes), Tier 2 (20%, async Domain Architect in 48h), Tier 3 (5%, focused Council in 5 days).
- **Pair guardrails with Golden Paths:** Make the compliant path 10x faster via the IDP (Ch 20) and verify rules automatically in CI (Ch 24).
- **Enforce expiring waivers:** Every exception needs a named owner, an ADR, and a hard 90-day expiry date enforced by CI.
- **Measure governance like a product:** Track wait time, bypass rate, Golden Path adoption, and architect coaching time — never count meetings held.

**Next chapter — Practice 2 (Level 2) — Modernizing a 20-Year Monolith Without Stopping Work.**

---

## References

- Neal Ford, Rebecca Parsons, Patrick Kua & Pramod Sadalage, *Building Evolutionary Architectures* (2nd ed., O'Reilly, 2022)
- Gregor Hohpe, *The Software Architect Elevator* (O'Reilly, 2020)
- Matthew Skelton & Manuel Pais, *Team Topologies* (IT Revolution, 2019)
- Michael Nygard, *Documenting Architecture Decisions* (Cognitect Blog, 2011)
- CNCF App Delivery TAG, *Platform Engineering Maturity Model* — https://tag-app-delivery.cncf.io/
