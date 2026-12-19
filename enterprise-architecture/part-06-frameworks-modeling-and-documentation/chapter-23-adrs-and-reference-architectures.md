# Chapter 23 — Recording Decisions (ADRs) and Reference Blueprints

*Enterprise Architecture: From Zero to Expert · Part 6 — The Architect’s Toolkit: Frameworks, Diagrams, Decisions, and Automated Checks*  
**Bhawani Shanker**

> **Where we are:** Step 23 of 34 · Part 6 (The Architect’s Toolkit) · Previously: Drawing Clear Architecture Diagrams: ArchiMate and C4 (Ch 22) · Now: Recording Decisions (ADRs) and Reference Blueprints · Next: Automated Architecture Checks (Fitness Functions) (Ch 24)  
> **One-sentence big idea:** Diagrams show **what** you built, **ADRs** capture **why** you built it that way (so future teams don’t break old safeguards), and **Reference Blueprints** give every team proven starter recipes so they stop reinventing common solutions.

---

## Why Teams Accidentally Break Old Work: Chesterton’s Fence

Imagine you join a company and notice a weird, clunky queue sitting between the Order Service and the Billing Service. You think, *"Why is this extra step even here? Let’s delete it and call Billing directly — it’ll be way cleaner!"*

Two days after you delete it, a flash sale hits. Billing crashes, customers get double-charged, and a veteran engineer sighs: *"Oh no — we put that queue there three years ago specifically to absorb flash-sale spikes!"*

This classic trap has a famous name: **Chesterton’s Fence**. The writer G.K. Chesterton gave a timeless rule: **never tear down a fence across a road until you understand why someone bothered to build it in the first place.**

In fast-growing companies, people switch teams and leave jobs every couple of years. If the *reasons* behind your architecture live only in someone’s head or in forgotten chat threads, every new engineer will accidentally tear down your fences.

---

## Architecture Decision Records (ADRs): A 1-Page Memory Bank in Git

An **Architecture Decision Record (ADR)** (popularized by Michael Nygard) is a **short, 1-page markdown file saved right inside your Git repository** that records one important technical decision and *why* you made it.

Think of an ADR like a **flight logbook or a signed note taped to Chesterton’s Fence** explaining: *"Here is why this fence is here, what else we considered, and what trade-offs we accepted."*

Every great ADR fits on one screen and has just **five plain sections**:

1. **Status:** Is it `Proposed`, `Accepted`, `Deprecated`, or `Superseded by ADR-XXXX`?
2. **Context:** What problem or business pressure are we facing right now?
3. **Options Considered:** What 2–3 realistic choices did we compare (including "do nothing")?
4. **Decision:** Which option did we pick, stated in one crisp sentence?
5. **Consequences:** What gets *better*, what gets *harder* (honest trade-offs!), and what follow-up work is needed?

### One Crystal-Clear Real Example ADR

```markdown
# ADR-0012: Use Idempotency Keys and Outbox Pattern for Payment Events

- **Date:** 2026-03-14
- **Status:** Accepted
- **Owner:** Payments Platform Squad

## Context
During flash sales, mobile clients retry timed-out checkout requests, and our
message broker can deliver events more than once. Without safeguards, customers
get charged twice or orders stay stuck in "Pending."

## Options Considered
1. **Direct REST call + hope retries are rare** — Fast to code, fails under spikes.
2. **Distributed 2-Phase Commit (2PC) across services** — Complex, slow, locks DBs.
3. **Idempotency Keys + Transactional Outbox** — Proven, works with Postgres + Kafka.

## Decision
We will require a client-generated `Idempotency-Key` header on all payment writes
and publish payment events through a Transactional Outbox table in Postgres.

## Consequences
- **Good:** Zero duplicate charges even under heavy network retries.
- **Trade-off:** Adds ~15ms write overhead and requires a small outbox relay worker.
- **Guardrail:** CI fitness check verifies every payment POST endpoint checks Idempotency-Key.
```

> **The Golden Rule of ADRs — Never Rewrite History!** Once an ADR is `Accepted`, treat it like an entry in an accounting ledger: **do not silently edit it later**. If your needs change two years from now, write a new `ADR-0041` and simply change `ADR-0012`’s status to `Superseded by ADR-0041`. That way, anyone can read the full story of how the system evolved.

```mermaid
flowchart LR
    P["Proposed<br/>(Open PR for Review)"] --> A["Accepted<br/>(Merged in Git)"]
    P --> R["Rejected<br/>(Kept for Learning)"]
    A --> S["Superseded<br/>(Replaced by Newer ADR)"]
    A --> D["Deprecated<br/>(System Retired)"]
```

---

## One-Way Doors vs. Two-Way Doors: When to Write an ADR

Wait — should engineers write an ADR every time they rename a variable or pick a button color? **Absolutely not!** That would create boring paperwork.

Use Jeff Bezos’s famous **One-Way Door vs. Two-Way Door** mental model:

- **Two-Way Door (Easy to reverse):** Walk through, see if you like it, and walk right back out in a day if you don’t. *Examples:* Picking a logging library inside one service, choosing a CSS helper, or tuning an internal cache size. **Action:** Decide fast in your team — no formal ADR needed.
- **One-Way Door (Hard or expensive to reverse):** Once you walk through, going back takes months of painful migration. *Examples:* Picking your primary cloud region, changing your database engine, setting a company-wide auth standard, or splitting a core domain. **Action:** Always write a crisp 1-page ADR and review it before building!

```mermaid
flowchart TD
    Choice["Architecture Choice"] --> Rev{"Can we undo this<br/>in < 1 week?"}
    Rev -- "Yes (Two-Way Door)" --> Fast["Decide Fast in Team<br/>(Code Comment or PR Note)"]
    Rev -- "No (One-Way Door)" --> ADR["Write 1-Page ADR in Git<br/>(Context + Options + Trade-offs)"]
    ADR --> Share["Review Across Affected Teams<br/>& Link to Automated Check"]
```

---

## Reference Blueprints: Reusable Starter Recipes

Now imagine five different product squads all need to build an **event-driven data pipeline** or a **public partner API**. If every squad invents its own design from scratch, your company ends up maintaining five fragile, incompatible designs.

That is why strong EA teams publish **Reference Blueprints** (also called **Reference Architectures**).

Think of a Reference Blueprint like a **master chef’s proven base recipe** — or a **home builder’s tested standard kitchen layout**. It does not dictate every paint color, but it hands teams a battle-tested pattern for a common problem:
- **Public API Blueprint:** API Gateway + OIDC Auth + Rate Limiter + OpenAPI Spec + Standard Error Format.
- **Event Pipeline Blueprint:** Transactional Outbox + Kafka Topic + Schema Registry + Dead-Letter Queue (DLQ).
- **Payments Processing Blueprint:** Idempotency Keys + PCI Token Vault + Ledger DB + Reconciliation Job.

### Pairing Blueprints with a Simple Tech Radar

Every Reference Blueprint works best alongside a lightweight **Technology Standards list** (popularized by ThoughtWorks’ Tech Radar) with just four clear buckets:
- **Adopt:** Proven default — use this first! (e.g., Postgres, OpenTelemetry, OIDC)
- **Trial:** Promising — safe for a controlled pilot team.
- **Assess:** Interesting — research in a sandbox, not in production yet.
- **Hold:** Do **not** start new projects with this (old, insecure, or retiring).

```mermaid
flowchart LR
    Tech["Tech Standards<br/>(Adopt / Trial / Assess / Hold)"] --> BP["Reference Blueprints<br/>(API, Event Pipeline, Payments)"]
    ADR["Past ADRs<br/>(Why We Chose It)"] --> BP
    BP --> T1["Squad A<br/>(Ships Faster & Safely)"]
    BP --> T2["Squad B<br/>(Consistent Patterns)"]
```

---

## Easy way to remember this

Remember **"Fence, Door, Recipe" (F-D-R)**:

- **F — Chesterton’s Fence:** Never delete an old safeguard until you read **why** it was built.
- **D — One-Way Door = 1-Page ADR:** Save a short Git note (*Status, Context, Options, Decision, Consequences*) for hard-to-reverse choices — and never erase old history (`Superseded`, never overwritten).
- **R — Reference Blueprint = Proven Recipe:** Give squads reusable starter blueprints backed by `Adopt / Trial / Assess / Hold` standards so nobody reinvents common plumbing.

---

## Hands-On Python Labs

Both labs use Python 3’s standard library only. Run them to lint ADRs and check One-Way Door rules, and to match team projects against approved Reference Blueprints and Tech Standards.

### Lab A — ADR Linter, Door Classifier & Supersede-Chain Validator

This script checks whether a decision is a One-Way Door requiring an ADR, validates that every ADR includes all five required sections, and verifies that superseded ADRs point to real, valid replacements.

```python
"""Lab 23A: ADR Linter, One-Way Door Classifier & Supersede-Chain Validator."""
from dataclasses import dataclass

REQUIRED_SECTIONS = ("status", "context", "options", "decision", "consequences")
VALID_STATUSES = {"Proposed", "Accepted", "Deprecated", "Superseded", "Rejected"}


@dataclass(frozen=True)
class ADR:
    adr_id: str
    title: str
    status: str
    context: str
    options: list[str]
    decision: str
    consequences: str
    superseded_by: str | None = None


def needs_formal_adr(reversible_in_days: int, affects_multiple_teams: bool) -> bool:
    """One-Way Door rule: require an ADR if reversal takes > 7 days or crosses teams."""
    return reversible_in_days > 7 or affects_multiple_teams


def lint_adr_registry(adrs: list[ADR]) -> list[str]:
    """Validate structure, minimum options, and supersede links across all ADRs."""
    by_id = {a.adr_id: a for a in adrs}
    errors: list[str] = []

    for a in adrs:
        if a.status not in VALID_STATUSES:
            errors.append(f"{a.adr_id}: invalid status '{a.status}'")
        if not a.context.strip() or not a.decision.strip() or not a.consequences.strip():
            errors.append(f"{a.adr_id}: missing context, decision, or consequences")
        if len(a.options) < 2:
            errors.append(f"{a.adr_id}: list at least 2 options considered (no rubber-stamping)")
        if a.status == "Superseded":
            if not a.superseded_by or a.superseded_by not in by_id:
                errors.append(f"{a.adr_id}: marked Superseded but target '{a.superseded_by}' not found")

    return errors


def main() -> None:
    # 1. Test One-Way vs Two-Way Door check
    assert needs_formal_adr(reversible_in_days=1, affects_multiple_teams=False) is False
    assert needs_formal_adr(reversible_in_days=90, affects_multiple_teams=True) is True

    # 2. Check a healthy ADR supersede chain
    healthy_adrs = [
        ADR(
            adr_id="ADR-0004",
            title="Use Nightly CSV Files for Billing Sync",
            status="Superseded",
            context="Early MVP needed quick billing integration.",
            options=["Nightly CSV export", "Real-time Kafka events"],
            decision="Use nightly CSV exports for phase 1.",
            consequences="Fast launch, but 24-hour billing delay.",
            superseded_by="ADR-0012",
        ),
        ADR(
            adr_id="ADR-0012",
            title="Use Idempotency Keys and Outbox for Payment Events",
            status="Accepted",
            context="Flash sales caused retries and billing lag.",
            options=["Direct REST", "2PC", "Idempotency Keys + Outbox"],
            decision="Adopt Idempotency Keys and Transactional Outbox.",
            consequences="Zero duplicate charges; adds small relay worker.",
        ),
    ]
    healthy_errors = lint_adr_registry(healthy_adrs)
    print("Healthy ADR registry errors:", healthy_errors)

    # 3. Catch a broken ADR (only 1 option + broken supersede link)
    broken_adrs = [
        ADR(
            adr_id="ADR-0099",
            title="Pick Database X",
            status="Superseded",
            context="Need a database.",
            options=["Database X"],  # Missing alternatives!
            decision="Use Database X.",
            consequences="Fast.",
            superseded_by="ADR-9999",  # Does not exist!
        )
    ]
    broken_errors = lint_adr_registry(broken_adrs)
    print("Broken ADR registry errors:", broken_errors)

    assert healthy_errors == []
    assert len(broken_errors) == 2
    print("Lab 23A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** A tiny Python linter in Git CI keeps your ADR history clean — stopping rubber-stamped single-option decisions and making sure every `Superseded` fence points cleanly to the newer decision that replaced it.

### Lab B — Reference Blueprint Matcher & Tech Radar Gate

This script recommends the right company Reference Blueprint for a new project and checks every technology in the team’s stack against the enterprise `Adopt / Trial / Assess / Hold` Tech Radar before coding begins.

```python
"""Lab 23B: Reference Blueprint Matcher & Tech Radar Standards Gate."""

BLUEPRINTS: dict[str, dict] = {
    "public_api": {
        "name": "Standard Public API Blueprint",
        "required_blocks": ["API Gateway", "OIDC Auth", "Rate Limiter", "OpenAPI Spec"],
    },
    "event_pipeline": {
        "name": "Reliable Event Pipeline Blueprint",
        "required_blocks": ["Transactional Outbox", "Kafka", "Schema Registry", "Dead-Letter Queue"],
    },
    "payments": {
        "name": "Safe Payments Blueprint",
        "required_blocks": ["Idempotency Key", "PCI Token Vault", "Ledger DB", "Reconciliation Job"],
    },
}

TECH_RADAR: dict[str, str] = {
    "Postgres": "Adopt",
    "Kafka": "Adopt",
    "OpenTelemetry": "Adopt",
    "OIDC": "Adopt",
    "Rust": "Trial",
    "Custom-Homegrown-Queue": "Hold",
    "TLS-1.0": "Hold",
}


def review_project_plan(use_case: str, proposed_tech: list[str]) -> dict:
    blueprint = BLUEPRINTS.get(use_case)
    blocked = [t for t in proposed_tech if TECH_RADAR.get(t) == "Hold"]
    unknown = [t for t in proposed_tech if t not in TECH_RADAR]
    approved = len(blocked) == 0 and blueprint is not None
    return {
        "blueprint": blueprint["name"] if blueprint else "NONE (Needs Custom Design)",
        "required_blocks": blueprint["required_blocks"] if blueprint else [],
        "blocked_hold_tech": blocked,
        "unknown_tech_to_assess": unknown,
        "ready_to_build": approved,
    }


def main() -> None:
    good_plan = review_project_plan(
        use_case="event_pipeline",
        proposed_tech=["Postgres", "Kafka", "OpenTelemetry"],
    )
    risky_plan = review_project_plan(
        use_case="payments",
        proposed_tech=["Postgres", "Custom-Homegrown-Queue", "TLS-1.0"],
    )

    print("Good plan :", good_plan)
    print("Risky plan:", risky_plan)

    assert good_plan["ready_to_build"] is True
    assert "Dead-Letter Queue" in good_plan["required_blocks"]
    assert risky_plan["ready_to_build"] is False
    assert risky_plan["blocked_hold_tech"] == ["Custom-Homegrown-Queue", "TLS-1.0"]
    print("Lab 23B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Instead of slow manual review meetings, teams immediately get the exact building blocks they need (`Dead-Letter Queue`, `Transactional Outbox`) and get instant feedback if they accidentally pick a `Hold` technology like `TLS-1.0` or a homegrown message queue.

**3 Quick Practice Ideas:**
1. In Lab A, add a rule that warns if an ADR has been stuck in `"Proposed"` status for more than 30 days.
2. In Lab B, add a warning (not a block) whenever a team picks a `"Trial"` technology like `Rust`, reminding them to run a short pilot review.
3. Write one real 1-page ADR for a recent One-Way Door choice on your team — include at least two rejected options and one honest negative consequence.

---

## Review & Interview Q&A

**Q1: What is Chesterton’s Fence, and why do architects talk about it so much?**  
**A:** Chesterton’s Fence says you should never remove an existing rule or system component until you understand *why* it was built. Without written decision history, well-meaning engineers accidentally delete vital safeguards and repeat old outages.

**Q2: What makes a great Architecture Decision Record (ADR)?**  
**A:** Keep it short (1 page), store it in Git alongside the code, and clearly capture five things: **Status, Context, Options Considered, Decision, and Consequences** — especially the honest downsides and trade-offs.

**Q3: Why should you never overwrite an old Accepted ADR when you change your mind?**  
**A:** Because knowing *how* and *why* your architecture evolved is priceless. Mark the old ADR `Superseded by ADR-XXXX` and add a new ADR so future engineers can read the complete timeline.

**Q4: How do you decide which choices need an ADR and which don’t?**  
**A:** Use the **One-Way Door vs. Two-Way Door** rule. If a decision is cheap and fast to undo inside one team (Two-Way Door), decide quickly without paperwork. If it is costly to reverse or affects multiple teams (One-Way Door), write a 1-page ADR.

**Q5: How is a Reference Blueprint different from a strict micromanaging spec?**  
**A:** A Reference Blueprint gives teams a proven, reusable starter pattern for common enterprise problems (like APIs, payments, or event pipelines) without dictating every line of code. It accelerates squads while keeping patterns consistent across the company.

---

## 30-second chapter cheat sheet

- **Respect Chesterton’s Fence:** Always understand *why* an architectural safeguard exists before tearing it down.
- **Record One-Way Doors in 1-page ADRs in Git:** Capture **Status, Context, Options, Decision, and Consequences** — and mark old choices `Superseded` instead of erasing history.
- **Keep Two-Way Doors fast:** Do not burden teams with ADRs for easily reversible local choices.
- **Publish Reference Blueprints + Tech Radar (`Adopt / Trial / Assess / Hold`)** so squads reuse battle-tested recipes instead of reinventing common plumbing.
- **Next step:** An ADR written in markdown is great — but turning that ADR into an **automated CI/CD check** guarantees nobody breaks it by accident!

**Next chapter — Automated Architecture Checks (Fitness Functions).**

---

## References

- Michael Nygard, *Documenting Architecture Decisions* (2011) — https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- MADR (Markdown Any Decision Records) Template — https://adr.github.io/madr/
- ThoughtWorks, *Technology Radar (Adopt, Trial, Assess, Hold)* — https://www.thoughtworks.com/radar
- Jeff Bezos, *2015 Amazon Shareholder Letter* (Type 1 One-Way Doors vs. Type 2 Two-Way Doors)
- Neal Ford, Mark Richards, Pramod Sadalage & Zhamak Dehghani, *Software Architecture: The Hard Parts* (O’Reilly, 2021)
