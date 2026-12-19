# Chapter 4 — Boundaries with Non-Architecture Teams

*Enterprise Architecture: From Zero to Expert · Part 1 — Foundations and Boundaries of Enterprise Architecture*  
**Bhawani Shanker**

> **Where we are:** Step 4 of 34 · Previously: The 7 architecture roles and their handoffs · Now: How EA partners with Strategy, Product, PMO, Ops, Engineering, and Risk · Next: Business strategy, goals, and operating models  
> **One-sentence big idea:** Enterprise Architects do not run the company, own the product backlog, or manage schedules—they connect those teams with a shared blueprint so everyone builds the same company.

---

## 1. Why Good Fences Make Great Partners

Knowing the 7 architecture roles from Chapter 3 is only half the boundary story. Every day, Enterprise Architects work side-by-side with six powerful **non-architecture teams**:

1. **Business Strategy** (Executives & strategy leaders)
2. **Product Management** (Product Managers & Product Owners)
3. **Project / Program Management — PMO** (Project & Program Managers; *PMO* stands for **Project Management Office**)
4. **Operations / SRE / ITSM** (The crews who keep systems running 24/7; *SRE* is **Site Reliability Engineering** and *ITSM* is **IT Service Management**)
5. **Engineering Management** (Managers who hire, coach, and guide software engineers)
6. **Procurement, Legal & Risk** (Teams who sign vendor contracts, protect privacy, and keep the company out of legal trouble)

Think of building a new hospital. Architects draw the master plan, **Strategy** decides which medical specialties the hospital will offer, **Product** decides what patients experience in the waiting room, **PMO** tracks construction dates and budgets, **Operations** runs the building's power and maintenance 24/7, **Engineering Managers** hire and lead the builders, and **Procurement & Legal** sign supplier contracts and check safety codes.

If the architect tries to manage the builders' salaries or rewrite vendor contracts, everyone gets frustrated and the hospital opens late.

---

## 2. The One Core Question Each Team Answers

The fastest way to never step on another team's toes is to memorize each team's **one core question** versus **EA's core question**:

> **EA's One Core Question:** *"How do all our business goals, data, apps, and tech fit together cleanly over the next 3–5 years?"*

```mermaid
flowchart TD
    EA["Enterprise Architecture (How do all parts fit together cleanly?)"]

    STRAT["Business Strategy (Where do we play & how do we win?)"]
    PROD["Product Management (What problem do we solve for customers?)"]
    PMO["PMO / Program Mgmt (When does it ship & what does it cost?)"]
    OPS["Ops / SRE / ITSM (Is it up, fast & safe right now?)"]
    ENG["Engineering Mgmt (Who builds it & how healthy is the team?)"]
    RISK["Procurement / Legal / Risk (Is the contract & compliance safe?)"]

    STRAT <-->|"Goals & feasibility"| EA
    PROD <-->|"Customer needs & shared blocks"| EA
    PMO <-->|"Timelines & transition states"| EA
    OPS <-->|"Runbook pain & resilience standards"| EA
    ENG <-->|"Team capacity & tech guardrails"| EA
    RISK <-->|"Rules, contracts & approved vendors"| EA
```

| Partner Team | Their One Core Question | What They Own (Not EA!) | What EA Brings to the Partnership |
|---|---|---|---|
| **Business Strategy** | "Where should we compete and how do we win?" | Company vision, market bets, M&A targets, revenue goals | Honest reality checks ("what we can build in 12 months") and target blueprints |
| **Product Management** | "What should we build next so customers love us?" | Customer research, feature backlog, pricing, product success | Reusable building blocks so Product ships faster without reinventing plumbing |
| **PMO (Project/Program)** | "Are we on schedule, on budget, and managing delivery risks?" | Milestones, timelines, status tracking, resource schedules | Safe **Transition States** and clear dependency maps so plans are realistic |
| **Operations / SRE / ITSM** | "Are our live systems healthy, fast, and recoverable 24/7?" | On-call alerts, incident response, change tickets, uptime | Simple, reliable standards so Ops is not stuck babysitting 40 weird tech stacks |
| **Engineering Management** | "Do we have the right people, skills, and healthy delivery habits?" | Hiring, career growth, sprint execution, team morale | Clear guardrails and approved paved roads so engineers spend time shipping, not guessing |
| **Procurement / Legal / Risk** | "Are our vendor deals fair, legal, and safe from fines?" | Contract negotiation, privacy laws (like GDPR), audit sign-off | Approved vendor lists (**SBBs**), clear data-flow maps, and compliance-ready designs |

---

## 3. Clean Handoffs Across the Whole Company

Watch how all seven teams pass the baton smoothly when launching a new company initiative—for example, expanding an online store into a new country:

```mermaid
sequenceDiagram
    participant STRAT as Business Strategy
    participant EA as Enterprise Architecture
    participant PROD as Product Mgmt
    participant PMO as PMO
    participant ENG as Eng Mgmt & Teams
    participant RISK as Legal & Procurement
    participant OPS as Ops / SRE

    STRAT->>EA: Goal: Enter Europe in 12 months
    EA->>RISK: Check EU data privacy laws & vendor contracts
    EA->>PROD: Share reusable payment & store building blocks
    EA->>PMO: Provide 3 safe Transition States & dependency map
    PMO->>ENG: Coordinate timeline & cross-team milestones
    ENG->>OPS: Build & hand over monitored, reliable services
    OPS-->>EA: Report live bottlenecks to improve next blueprint
```

Notice how nobody duplicates anyone else's work:

- **Strategy** sets the destination (*Europe in 12 months*).
- **EA** maps the route and checks which shared pieces already exist (*payments, data residency, vendor rules*).
- **Product** shapes the local customer experience (*languages, checkout flow*).
- **PMO** tracks the schedule and budget across teams.
- **Procurement & Legal** lock in safe contracts and privacy compliance.
- **Engineering Management** leads the engineers who build the software.
- **Ops / SRE** keeps the European store running smoothly at 3 a.m.—and tells EA what hurts so the blueprint gets better next quarter.

### Mini-Scenario: Buying a New Customer Support Tool Without Drama

Suppose Support wants to buy a shiny new helpdesk app. Here is how clean boundaries turn a slow political fight into a smooth two-week decision:

1. **Product Management** explains the real customer pain: *"Support agents need to see order history in under 3 seconds."*
2. **Enterprise Architecture** checks the catalog, confirms we do not already own a matching tool, and lists two technical rules: *"Must use company Single Sign-On and pull orders from our shared Order Bus."*
3. **Procurement & Legal** negotiate the contract price, check data privacy rules, and remove surprise auto-renewal traps.
4. **Operations / SRE** verify vendor uptime guarantees, audit logs, and alert hooks before launch.
5. **Engineering Management** assigns one engineer for one sprint to connect the shared Order Bus cleanly.
6. **PMO** tracks the rollout dates and agent training so the whole switch finishes on schedule.

Notice that EA never wrote a legal contract, never ran a sprint stand-up, and never picked agent screen colors—yet EA prevented a duplicate tool and guaranteed clean integration from Day 1.

---

## 4. What Breaks When Teams Step on Each Other's Toes

Every boundary has a classic failure mode when EA either **overreaches** (tries to steal another team's job) or **disappears** (fails to partner).

| Partner Team | If EA Steps on Their Toes (Overreach) | If EA Stays Out Completely (Missing Partner) |
|---|---|---|
| **Business Strategy** | EA tries to invent business strategy in a vacuum—executives ignore them. | Strategy makes big promises that take 4 years of hidden tech debt to deliver. |
| **Product Management** | EA dictates feature order and UI details—Product feels micromanaged. | Five Product teams build five separate checkout flows that cannot share coupons. |
| **PMO** | EA starts running daily stand-ups and chasing Gantt charts—nobody does long-term architecture. | PMO schedules impossible launch dates that ignore hidden legacy system dependencies. |
| **Operations / SRE** | EA picks shiny, fragile tools without asking Ops how to monitor or fix them. | Ops drowns in midnight pages caused by messy, unstandardized spaghetti apps. |
| **Engineering Mgmt** | EA tells individual engineers what to code today, bypassing their manager. | Teams pick six different programming languages and nobody can move between squads. |
| **Procurement & Legal** | EA signs vendor deals informally without legal review—creating surprise lock-in and fines. | Procurement buys the cheapest vendor tool without checking if it can even connect to our apps. |

---

## 5. Five Simple Habits That Make Non-Architecture Teams Love EA

You do not win trust by waving a job description. You win trust by making your partners' lives noticeably easier:

1. **Speak their language.** Talk revenue and speed with Strategy, customer friction with Product, dates and dependencies with PMO, and on-call pain with SRE.
2. **Bring options, not vetoes.** Never just say *"No, that violates Principle 4."* Say *"Option A is faster today but adds \$200k in duplicate cost; Option B takes two extra weeks and reuses our existing payments block. Which trade-off do you want?"*
3. **Never bypass a manager.** Share architectural direction with Engineering Managers and Solution Architects together—never assign surprise tasks straight to a developer behind their manager's back.
4. **Listen to Ops first.** The fastest way to learn the real **As-Is** truth of any company is to ask the on-call SREs what woke them up last month.
5. **Co-own the early checks.** Sit with Procurement and Legal *before* a vendor demo ends, not after the contract is ready for a signature.

```mermaid
flowchart LR
    REQ["Partner Request (e.g., Buy a new tool fast)"]
    BAD["Old EA Habit: Say 'No!' (Creates secret workarounds)"]
    GOOD["Modern EA Habit: Present Option A vs. Option B"]
    OPT1["Option A: Fast today (+ $200k duplicate cost)"]
    OPT2["Option B: 2 weeks slower (Reuses shared platform)"]
    DEC["Partner Chooses With Eyes Wide Open"]

    REQ --> BAD
    REQ --> GOOD
    GOOD --> OPT1
    GOOD --> OPT2
    OPT1 --> DEC
    OPT2 --> DEC
```

When partners make choices with eyes wide open, they stop seeing EA as a speed bump and start inviting EA into the room early.

### Quick Boundary Self-Check for Everyday Work

Before jumping into a heated debate with another team, pause for ten seconds and ask yourself three simple questions:

1. **Whose core question is this?** If it is about *which customer feature to ship first*, Product leads; if it is about *how systems connect safely across the company*, EA leads.
2. **Did I share the trade-off in plain English?** Replace tech jargon with time, cost, and risk so any partner can make a smart call.
3. **Who needs to be in the room early?** Always loop in Ops/SRE and Legal/Procurement *before* commitments are locked, never the night before launch.

---

## Easy way to remember this

Remember the **6 Partner Questions** with **"S-P-P-O-E-R"** (*Strategy, Product, PMO, Ops, Engineering, Risk*):

> - **S**trategy = **Where** do we win?
> - **P**roduct = **What** do customers need?
> - **P**MO = **When** does it ship & for how much?
> - **O**ps / SRE = **Is it up** right now?
> - **E**ngineering Mgmt = **Who** builds it & how healthy is the team?
> - **R**isk / Legal / Procurement = **Is it safe** & legal to sign?
> - **EA** = **How** do all the pieces fit together cleanly across the whole company?

---

## Hands-on labs (Python 3)

Run both labs with standard Python 3 to practice routing cross-team decisions and catching missing partner sign-offs before a major launch.

### Lab 4A — Partner Boundary Router: Who Owns This Decision?

When a messy question lands in an Enterprise Architect's inbox, the first skill is knowing whether EA owns it—or whether EA should hand the lead to a partner team and simply advise.

```python
# Lab 4A: Identifying the right lead team for common cross-functional decisions

PARTNER_OWNERSHIP = {
    "Choose which new country to enter next year": ("Business Strategy", "EA advises on tech readiness"),
    "Prioritize checkout features for Q2": ("Product Management", "EA shares reusable building blocks"),
    "Track cross-team milestones and budget burn": ("PMO", "EA supplies transition-state dependencies"),
    "Handle a 2 a.m. database outage": ("Operations / SRE", "EA updates resilience standards later"),
    "Approve engineer promotions and hiring plan": ("Engineering Management", "EA stays out of HR decisions"),
    "Negotiate vendor SLA penalty clauses": ("Procurement / Legal", "EA verifies technical fit"),
    "Set company-wide data-sharing and app standards": ("Enterprise Architecture", "Partners are consulted"),
}


def find_lead(decision: str) -> tuple[str, str]:
    """Return (lead_team, ea_role) for a given enterprise decision."""
    assert decision in PARTNER_OWNERSHIP, f"Unknown decision: {decision}"
    return PARTNER_OWNERSHIP[decision]


def main() -> None:
    ea_led_count = 0
    for decision in PARTNER_OWNERSHIP:
        lead, ea_role = find_lead(decision)
        print(f"Decision : {decision}")
        print(f"  Lead   : {lead} | EA role: {ea_role}")
        if lead == "Enterprise Architecture":
            ea_led_count += 1

    assert find_lead("Choose which new country to enter next year")[0] == "Business Strategy"
    assert find_lead("Handle a 2 a.m. database outage")[0] == "Operations / SRE"
    assert find_lead("Negotiate vendor SLA penalty clauses")[0] == "Procurement / Legal"
    assert ea_led_count == 1  # EA leads only architecture-fit decisions!
    print(f"\nEA-led decisions: {ea_led_count} of {len(PARTNER_OWNERSHIP)}")
    print("Lab 4A: PASS")


if __name__ == "__main__":
    main()
```

**What this shows:** Out of seven real company decisions, EA is the **lead** on only one—and a helpful **partner** on the other six. Respecting that boundary is what makes EA effective.

### Lab 4B — Launch Readiness Gate: Catching Skipped Partner Teams

Before buying and launching a new customer-facing vendor tool, this checklist verifies that every required partner team signed off on their piece of the puzzle.

```python
# Lab 4B: Verifying all required partner teams signed off before a major vendor launch

REQUIRED_SIGNOFFS = {
    "Enterprise Architecture": "Fits B-D-A-T blueprint and no duplicate tool",
    "Product Management": "Solves validated customer need",
    "PMO": "Schedule and budget approved",
    "Operations / SRE": "Monitoring, backups, and on-call runbook ready",
    "Procurement / Legal": "Contract, pricing, and privacy terms signed",
}


def check_launch_readiness(completed_signoffs: set[str]) -> list[str]:
    """Return a list of missing partner sign-offs blocking launch."""
    missing: list[str] = []
    for team, reason in REQUIRED_SIGNOFFS.items():
        if team not in completed_signoffs:
            missing.append(f"{team} ({reason})")
    return missing


def main() -> None:
    rushed_launch = {"Enterprise Architecture", "Product Management", "PMO"}
    ready_launch = set(REQUIRED_SIGNOFFS.keys())

    rushed_missing = check_launch_readiness(rushed_launch)
    ready_missing = check_launch_readiness(ready_launch)

    print("Rushed launch blockers:")
    for item in rushed_missing:
        print(f"  - MISSING: {item}")
    print("Ready launch blockers:", ready_missing)

    assert len(rushed_missing) == 2
    assert any("Operations / SRE" in m for m in rushed_missing)
    assert any("Procurement / Legal" in m for m in rushed_missing)
    assert ready_missing == []
    print("\nLab 4B: PASS")


if __name__ == "__main__":
    main()
```

**What this shows:** A launch that skips **Ops/SRE** and **Procurement/Legal** looks fast on paper—right until the first 2 a.m. outage or privacy audit hits.

### 3 quick practice ideas

1. Think of the last stressful project you saw. Which of the 6 partner teams was invited too late, and what broke because of it?
2. Rewrite one "No, you can't do that" message into a helpful **Option A vs. Option B** trade-off message for a Product Manager.
3. In Lab 4B, add `"Engineering Management"` (`"Team capacity and training confirmed"`) to `REQUIRED_SIGNOFFS` and update `ready_launch` so the assertions still pass.

---

## Review and interview questions

1. **Q: How is Enterprise Architecture different from Business Strategy?**  
   **A:** Business Strategy decides *where* the company competes and *how* it wins (markets, goals, investments). Enterprise Architecture translates that strategy into a workable blueprint across business, data, apps, and tech—and tells Strategy honestly what is feasible and how long it will take.

2. **Q: Where does Product Management stop and Enterprise Architecture begin?**  
   **A:** Product Management owns the customer problem, feature priority, and product success. Enterprise Architecture owns how that product connects cleanly to shared company data, login, billing, and other products so teams do not build duplicate silos.

3. **Q: Why shouldn't an Enterprise Architect also act as the Project Manager (PMO)?**  
   **A:** Project Managers focus on schedules, budgets, and hitting this quarter's dates. Enterprise Architects focus on long-term structural health across 3–5 years. Mixing the two almost always forces short-term deadline pressure to crush long-term quality.

4. **Q: How do Enterprise Architecture and Operations / SRE help each other?**  
   **A:** EA sets clean, simple standards so Ops does not have to maintain dozens of fragile one-off systems. In return, Ops shares real incident and performance pain from live traffic so EA improves future blueprints.

5. **Q: Why should EA partner early with Procurement and Legal?**  
   **A:** Because buying software is both a legal contract and a long-term architectural commitment. Early teamwork prevents vendor lock-in, duplicate licenses, and expensive privacy violations before anything is signed.

---

## 30-second chapter cheat sheet

- **Six Everyday Partners:** Business Strategy, Product Management, PMO, Operations/SRE/ITSM, Engineering Management, and Procurement/Legal/Risk.
- **One Core Question Each:** Strategy (*Where?*), Product (*What?*), PMO (*When & how much?*), Ops (*Is it up?*), Eng Mgmt (*Who builds it?*), Risk/Legal (*Is it safe?*), and EA (*How do all parts fit cleanly?*).
- **Avoid Overreach:** EA never takes over feature backlogs, sprint management, hiring, or 2 a.m. incident command.
- **How to Win Partners:** Speak their language, bring clear **Option A vs. Option B** trade-offs instead of vetoes, and involve Ops and Legal early.

**Next chapter — Business Strategy, Goals, and Operating Models.**

---

## References

1. Jeanne W. Ross, Cynthia M. Beath, and Martin Mocker, *Designed for Digital: How to Architect Your Business for Sustained Success* (MIT Press, 2019).
2. Marty Cagan, *Inspired: How to Create Tech Products Customers Love*, 2nd ed. (Wiley, 2017).
3. Betsy Beyer, Chris Jones, Jennifer Petoff, and Niall Richard Murphy, *Site Reliability Engineering: How Google Runs Production Systems* (O'Reilly Media, 2016).
4. Project Management Institute (PMI), *A Guide to the Project Management Body of Knowledge (PMBOK® Guide)*, 7th ed. (2021).
5. The Open Group, *The TOGAF® Standard, 10th Edition — Architecture Governance and Stakeholder Management* (2022).
