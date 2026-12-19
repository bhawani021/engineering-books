# Chapter 21 — EA Frameworks Made Simple: TOGAF, Zachman, FEAF, and Pragmatic EA

*Enterprise Architecture: From Zero to Expert · Part 6 — The Architect’s Toolkit: Frameworks, Diagrams, Decisions, and Automated Checks*  
**Bhawani Shanker**

> **Where we are:** Step 21 of 34 · Part 6 (The Architect’s Toolkit) · Previously: Platform Engineering and Observability (Ch 20, completing all four B-D-A-T pillars) · Now: EA Frameworks Made Simple · Next: Drawing Clear Architecture Diagrams: ArchiMate and C4 (Ch 22)  
> **One-sentence big idea:** An Enterprise Architecture framework is a **recipe book and toolbox, never a law book** — borrow the few pieces that prevent blind spots and skip every heavy form that slows down shipping.

---

## What Is an EA Framework, Really?

Over the last sixteen chapters, you mastered all four core pillars of Enterprise Architecture: **Business, Data, Application, and Technology (B-D-A-T)**. Now comes the practical question: *how do you organize all that work in a real company without reinventing the wheel?*

That is where **EA Frameworks** come in. An EA framework is simply a **pre-built starter kit** of steps, checklists, and shared vocabulary created by architects who already solved big messy problems before you.

Think of it like a **professional chef’s cookbook and kitchen toolbox**. A great chef does not cook every single recipe in a 600-page book just to make dinner for four people. They open the right page, grab the knife they need, and leave the rest on the shelf.

The biggest mistake beginners make is treating a framework like a **law book** where every box and template is mandatory. That turns architecture into slow, hated paperwork.

---

## TOGAF Made Simple: The Step-by-Step Playbook

**TOGAF** (*The Open Group Architecture Framework*) is the world’s most widely used EA playbook. Think of TOGAF like a **step-by-step home renovation guide** — it tells you *what order* to plan, design, budget, and build so you do not lay tile before installing the plumbing.

At the heart of TOGAF is the **ADM (Architecture Development Method)** — a repeating loop of phases labeled **A through H**, wrapped around **Requirements** in the center. Ignore the heavy textbook jargon; here is the entire loop in plain everyday English:

1. **Preliminary (Setup):** Agree on basic ground rules before starting (who decides what, and which tools we use).
2. **Phase A — Vision:** Write a 1-page picture of *why* we are doing this project and who needs to sign off.
3. **Phases B, C, D — B-D-A-T Design:** Design the target **Business** (B), **Data & Applications** (C), and **Technology** (D) — comparing *where we are today* against *where we want to go*.
4. **Phase E — Options & Solutions:** Group the work into realistic building blocks (buy vs. build, cloud vs. on-prem).
5. **Phase F — Migration Plan:** Put the work on a real timeline with costs, risks, and safe transition steps.
6. **Phase G — Build & Check:** Stay close to delivery teams while they build so the real system matches the intent.
7. **Phase H — Change & Update:** Watch how the live system performs and trigger the next small improvement loop.

```mermaid
flowchart LR
    Pre["Preliminary<br/>(Ground Rules)"] --> A["A: Vision<br/>(Why & Goals)"]
    A --> BCD["B, C, D: Design<br/>(Business, Data, Apps, Tech)"]
    BCD --> E["E: Options<br/>(Build vs. Buy Blocks)"]
    E --> F["F: Plan<br/>(Roadmap & Budget)"]
    F --> G["G: Check<br/>(Guide Delivery)"]
    G --> H["H: Update<br/>(Monitor & Evolve)"]
    H -. "Next Iteration" .-> A
    Req["Requirements<br/>(Always Updated)"] -.-> A
    Req -.-> BCD
    Req -.-> F
```

### Two Bonus TOGAF Gems Worth Keeping

Even if you skip 80% of the TOGAF manual, steal these two practical ideas:

- **Architecture Repository (The Shared Filing Cabinet):** One searchable place (often a Git repo + wiki) where everyone finds approved principles, standards, diagrams, and past decisions instead of digging through old slide decks.
- **Architecture Partitioning (Divide and Conquer):** Splitting a huge company into smaller chunks — by business line, region, or domain — so teams can work in parallel without stepping on each other’s toes.

---

## Zachman Made Simple: The 6-Question Blind-Spot Checklist

**The Zachman Framework** (created by John Zachman in 1987) is **not** a step-by-step process like TOGAF. Instead, it is a **6×6 checklist grid** for spotting missing details before you build.

Think of it like a **newspaper reporter’s notepad crossed with a building’s floor-by-floor blueprints**.

Across the top are **6 simple journalist questions** every project must answer:
- **What** (Data & things)
- **How** (Processes & functions)
- **Where** (Locations & networks)
- **Who** (People, teams, and roles)
- **When** (Timing, schedules, and events)
- **Why** (Goals, rules, and motivation)

Down the side are **6 different audiences** looking at the same company from different heights:
1. **Executive (CEO / Board):** High-level scope and business goals.
2. **Business Leader:** Core processes and business rules.
3. **Architect:** Logical system design and data models.
4. **Engineer:** Physical databases, APIs, and cloud servers.
5. **Builder / Technician:** Exact code, config files, and scripts.
6. **Live Enterprise:** The real working company running every day.

```mermaid
flowchart TB
    subgraph Top["6 Simple Questions (Columns)"]
        Q["What (Data) | How (Process) | Where (Location) | Who (People) | When (Timing) | Why (Goals)"]
    end
    subgraph Side["6 Zoom Levels (Rows)"]
        R1["1. Executive (Scope)"] --> R2["2. Business Leader (Concepts)"]
        R2 --> R3["3. Architect (Logical Design)"]
        R3 --> R4["4. Engineer (Physical Tech)"]
        R4 --> R5["5. Builder (Code & Config)"]
        R5 --> R6["6. Live System (Running Business)"]
    end
    Top --> Side
```

> **Golden rule for Zachman:** **NEVER try to fill all 36 boxes!** Teams that try to complete every cell spend two years making spreadsheets while the business moves on. Use Zachman as a **5-minute blind-spot check**: *"Wait — we planned What, How, and Where, but did anyone check Who owns this and When the batch job runs?"*

---

## FEAF: The Government Budget-to-Mission Catalog

**FEAF** (*Federal Enterprise Architecture Framework*) was built for the U.S. federal government, and similar versions are used by public agencies around the world.

Think of FEAF like a **giant government shopping catalog that stops twenty departments from buying twenty different payroll systems**. Its main goal is connecting taxpayer budgets directly to public missions using **shared reference catalogs** (common lists of citizen services, shared data definitions, and standard tech platforms).

If you work in government, defense, healthcare, or public utilities, you will see FEAF (or a national equivalent) in funding approvals and audits. If you work at a private tech company, you do not need FEAF — just borrow its core lesson: *reuse shared building blocks before buying duplicate tools.*

---

## Pragmatic / Agile EA: Just Enough, Just in Time

Modern software companies ship code every day, not once every three years. That gave rise to **Pragmatic (Agile) EA** — taking the sharpest tools from TOGAF and Zachman and running them in short, 2-to-6-week cycles alongside product teams.

Think of Pragmatic EA like **packing a carry-on bag instead of a shipping container**. You bring only what keeps you safe on the trip:
- A 1-page **Vision & Goals** note (from TOGAF Phase A).
- A quick **6-question check** for hidden gaps (from Zachman).
- Clear **diagrams, 1-page decision records (ADRs), and automated CI checks** (which you will master in Chapters 22–24).

### What to Use vs. What to Skip by Company Size

| Company profile | Best mix to use | What to skip (don’t waste time!) |
|---|---|---|
| **Startup (< 100 people)** | Pragmatic EA only: 1-page vision, light C4 diagrams, ADRs for big choices | Full TOGAF ADM phases, Zachman spreadsheets, FEAF catalogs |
| **Mid-size / Scale-up (100–1,000)** | Pragmatic EA + TOGAF light (Vision + B-D-A-T + Migration Plan) + Repository | Heavy review committees, filling all 36 Zachman cells |
| **Large Enterprise (1,000+)** | Tailored TOGAF ADM + Partitioning + Zachman blind-spot checks + Agile delivery | Treating TOGAF as a waterfall checklist; static 200-page PDF specs |
| **Government / Heavy Regulation** | FEAF (or national public framework) + TOGAF ADM + strict traceability | Skipping audit trails or shared-service catalogs required for funding |

```mermaid
flowchart TD
    Start["Choose Your EA Toolkit"] --> Reg{"Public Sector or<br/>Mandated Catalog?"}
    Reg -- "Yes" --> Gov["FEAF + Tailored TOGAF<br/>(Shared Catalogs & Audit Trail)"]
    Reg -- "No" --> Size{"Organization Size<br/>& Complexity?"}
    Size -- "Small (< 100)" --> Small["Pragmatic / Agile EA<br/>(1-Page Vision + ADRs)"]
    Size -- "Mid (100-1,000)" --> Mid["Pragmatic EA + TOGAF Light<br/>(Vision, B-D-A-T, Roadmap)"]
    Size -- "Large (1,000+)" --> Large["Tailored TOGAF + Partitioning<br/>+ Zachman Blind-Spot Checks"]
```

---

## Easy way to remember this

Remember **"Cook, Check, Catalog, Carry-On" (T-Z-F-P)**:

- **T — TOGAF = The Cookbook (Steps A→H):** Tells you *how* to go from Vision to Build to Update.
- **Z — Zachman = The 6-Question Checklist:** Asks *What, How, Where, Who, When, Why* to catch blind spots — never fill all 36 boxes!
- **F — FEAF = The Government Catalog:** Connects public budgets to shared services so agencies stop buying duplicates.
- **P — Pragmatic EA = The Carry-On Bag:** Pack only the lightweight tools that help teams ship safely this quarter.

---

## Hands-On Python Labs

Both labs use Python 3’s standard library only. Run them to tailor a framework mix without bureaucracy and to run a 6-question Zachman blind-spot check on a real project.

### Lab A — Tailored EA Framework Selector & Anti-Bureaucracy Checker

This script recommends the right framework mix for any organization size and flags "bureaucracy traps" — like a 60-person startup trying to fill all 36 Zachman cells.

```python
"""Lab 21A: Tailored EA Framework Selector & Anti-Bureaucracy Checker."""
from dataclasses import dataclass


@dataclass(frozen=True)
class OrgProfile:
    name: str
    headcount: int
    public_sector: bool
    planned_artifacts: tuple[str, ...]


def recommend_framework(org: OrgProfile) -> dict:
    # Step 1: Pick the right-sized framework mix
    if org.public_sector:
        mix = ["FEAF Reference Catalogs", "Tailored TOGAF ADM"]
        max_light_artifacts = 12
    elif org.headcount < 100:
        mix = ["Pragmatic / Agile EA"]
        max_light_artifacts = 4
    elif org.headcount < 1000:
        mix = ["Pragmatic EA", "TOGAF Light (Vision + B-D-A-T + Roadmap)"]
        max_light_artifacts = 7
    else:
        mix = ["Tailored TOGAF ADM + Partitioning", "Zachman Blind-Spot Checklist"]
        max_light_artifacts = 10

    # Step 2: Catch common bureaucracy traps
    warnings: list[str] = []
    if "fill-all-36-zachman-cells" in org.planned_artifacts:
        warnings.append("Trap: Never fill all 36 Zachman cells; use it as a blind-spot check.")
    if "200-page-static-pdf" in org.planned_artifacts:
        warnings.append("Trap: Replace static 200-page PDFs with living Git docs and ADRs.")
    if len(org.planned_artifacts) > max_light_artifacts:
        warnings.append(
            f"Too heavy: {len(org.planned_artifacts)} artifacts exceeds recommended max ({max_light_artifacts})."
        )

    return {"org": org.name, "mix": mix, "warnings": warnings}


def main() -> None:
    orgs = [
        OrgProfile(
            name="SwiftCart Startup",
            headcount=65,
            public_sector=False,
            planned_artifacts=("1-page-vision", "c4-diagrams", "adrs", "fill-all-36-zachman-cells"),
        ),
        OrgProfile(
            name="GlobalBank Corp",
            headcount=8500,
            public_sector=False,
            planned_artifacts=("vision", "capability-map", "bdat-deltas", "migration-roadmap", "adrs"),
        ),
        OrgProfile(
            name="National Health Agency",
            headcount=4200,
            public_sector=True,
            planned_artifacts=("feaf-service-catalog", "vision", "bdat-deltas", "audit-trace"),
        ),
    ]

    results = [recommend_framework(o) for o in orgs]
    for r in results:
        print(f"{r['org']} -> Mix: {r['mix']} | Warnings: {len(r['warnings'])}")
        for w in r["warnings"]:
            print(f"  - {w}")

    assert results[0]["mix"] == ["Pragmatic / Agile EA"]
    assert len(results[0]["warnings"]) == 1
    assert "36 Zachman" in results[0]["warnings"][0]
    assert "Tailored TOGAF ADM + Partitioning" in results[1]["mix"]
    assert results[1]["warnings"] == []
    assert "FEAF Reference Catalogs" in results[2]["mix"]
    print("Lab 21A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Matching your framework to your real company size keeps architecture light and useful. The startup gets warned immediately for falling into the 36-cell Zachman trap, while the large bank and public agency get structured plans with zero wasted paperwork.

### Lab B — Zachman 6-Question Blind-Spot Checker & TOGAF Phase Tracker

This script runs a fast Zachman 6-question check (*What, How, Where, Who, When, Why*) on a project proposal and checks whether a lightweight TOGAF ADM cycle has the basics covered before coding starts.

```python
"""Lab 21B: Zachman 6-Question Blind-Spot Checker & Light TOGAF ADM Validator."""

ZACHMAN_QUESTIONS = ("what", "how", "where", "who", "when", "why")
LIGHT_TOGAF_PHASES = ("A_vision", "B_business", "C_data_apps", "D_tech", "F_migration_plan")


def check_blind_spots(project_brief: dict[str, str]) -> list[str]:
    """Return any of the 6 Zachman questions left unanswered."""
    return [q for q in ZACHMAN_QUESTIONS if not project_brief.get(q, "").strip()]


def check_togaf_readiness(completed_phases: set[str]) -> tuple[bool, list[str]]:
    """Verify minimum TOGAF phases are done before starting delivery (Phase G)."""
    missing = [p for p in LIGHT_TOGAF_PHASES if p not in completed_phases]
    return (len(missing) == 0, missing)


def main() -> None:
    # Proposal 1 forgot 'who' owns ops and 'when' cutover runs
    draft_brief = {
        "what": "Customer billing ledger",
        "how": "Event-driven invoice generation",
        "where": "EU-Central cloud landing zone",
        "who": "",
        "when": "",
        "why": "Cut billing errors by 60% before Q4 audit",
    }
    gaps_1 = check_blind_spots(draft_brief)
    print("Draft brief blind spots:", gaps_1)

    # Proposal 2 fills the missing operational answers
    complete_brief = {
        **draft_brief,
        "who": "Billing Platform Squad (24/7 on-call)",
        "when": "Nightly batch at 02:00 UTC + real-time API",
    }
    gaps_2 = check_blind_spots(complete_brief)
    print("Complete brief blind spots:", gaps_2)

    # Check light TOGAF readiness before build phase
    ready_early, missing_early = check_togaf_readiness({"A_vision", "B_business", "D_tech"})
    ready_full, missing_full = check_togaf_readiness(set(LIGHT_TOGAF_PHASES))
    print(f"Early check -> ready={ready_early}, missing={missing_early}")
    print(f"Full check  -> ready={ready_full}, missing={missing_full}")

    assert gaps_1 == ["who", "when"]
    assert gaps_2 == []
    assert not ready_early and missing_early == ["C_data_apps", "F_migration_plan"]
    assert ready_full and missing_full == []
    print("Lab 21B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** In ten lines of code, Zachman catches two classic production disasters — nobody owning on-call (`who`) and an undefined run schedule (`when`) — while a lightweight TOGAF check ensures you did not skip data/app design or migration planning before writing code.

**3 Quick Practice Ideas:**
1. In Lab A, add a new warning if a private startup plans to build a `"feaf-budget-catalog"` it does not need.
2. In Lab B, add a `check_phase_h_feedback` rule that flags any live project older than 90 days with zero post-launch review.
3. Take your current team project and answer the 6 Zachman questions (*What, How, Where, Who, When, Why*) in one sentence each — notice which one takes longest to answer!

---

## Review & Interview Q&A

**Q1: What is the core difference between TOGAF and Zachman?**  
**A:** **TOGAF** is a *step-by-step process* (Phases A→H) that tells you **how** to plan, design, migrate, and update architecture. **Zachman** is a *6×6 checklist grid* that shows **what** questions (*What, How, Where, Who, When, Why*) you should check from different viewpoints so nothing falls through the cracks.

**Q2: Should we fill out every single template in TOGAF or all 36 cells in Zachman?**  
**A:** No! Both frameworks were designed to be tailored. Trying to complete every document creates slow bureaucracy that engineering teams ignore. Pick only the lightweight pieces that reduce real risk for your company’s size.

**Q3: How can TOGAF work inside an Agile company that ships every week?**  
**A:** Run the TOGAF ADM loop in **small, fast iterations** instead of one giant 12-month waterfall project. Spend a few days on Phase A (Vision) and B-D-A-T deltas for one business capability, ship an increment in Phase G, and loop back through Phase H using real production feedback.

**Q4: When would an architect actually use FEAF?**  
**A:** When working in government or public-sector agencies that must tie IT budgets directly to citizen services and reuse shared government reference catalogs to avoid paying for duplicate software across departments.

**Q5: What are TOGAF’s Architecture Repository and Partitioning in plain English?**  
**A:** The **Repository** is your team’s single searchable filing cabinet (like a Git docs repo) for standards, diagrams, and decisions. **Partitioning** is splitting a giant enterprise into smaller domains or regions so multiple teams can architect safely in parallel.

---

## 30-second chapter cheat sheet

- **Treat EA frameworks as a toolbox, not a law book** — use what helps teams ship safely and ruthlessly skip heavy paperwork.
- **TOGAF ADM (A→H)** gives you the repeating rhythm: **Vision → B-D-A-T Design → Options → Migration Plan → Build Check → Update**, plus a shared **Repository** and **Partitioning**.
- **Zachman** is a **6-question blind-spot checklist** (*What, How, Where, Who, When, Why* across 6 zoom levels) — never waste months filling all 36 cells.
- **FEAF** maps government budgets to shared mission catalogs to stop agencies from buying duplicate tools.
- **Pragmatic / Agile EA** packs only the carry-on essentials for your company’s size and delivery speed.

**Next chapter — Drawing Clear Architecture Diagrams: ArchiMate and C4.**

---

## References

- The Open Group, *The TOGAF Standard, 10th Edition* — https://www.opengroup.org/togaf
- John A. Zachman, *A Framework for Information Systems Architecture*, IBM Systems Journal (1987) — https://www.zachman.com/
- U.S. Office of Management and Budget, *Federal Enterprise Architecture Framework (FEAF) v2*
- Tom Graves, *Everyday Enterprise Architecture: Sensemaking, Strategy, Structures and Solutions* (Tetradian Books)
- Scott Ambler & Mark Lines, *Choose Your WoW! A Disciplined Agile Delivery Handbook* (Pragmatic Agile Architecture)
