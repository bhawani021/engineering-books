# Chapter 15 — Engineering Organization, Hiring, and Sourcing Strategy

*Technology Strategy: From Zero to Expert · Part 4 — Money, Portfolio Bets, and Talent Strategy*  
**Bhawani Shanker**

> **Where we are:** Step 15 of 24 · Part 4 (Money & Talent) · Previously: Portfolio Investing: The 70-20-10 Rule (Ch 14) · Now: Engineering Organization, Hiring, and Sourcing Strategy · Next: Vendor, Licensing, and Exit Strategy (Ch 16)  
> **One-sentence big idea:** Great talent strategy puts full-time engineers on your core secret sauce, uses contractors only for clean bursts, gives global hubs real ownership, and obeys Brooks's Law before throwing bodies at late projects.

---

## The Six-Week Delay That Cost Four Months

PaySwift, a growing payments startup, was six weeks behind schedule on rebuilding its checkout engine. Panicking before a big retail conference, the VP of Engineering signed an emergency check to bring in **12 external contractors** overnight. On a spreadsheet, tripling the 6-person team looked like a guaranteed shortcut.

In reality, disaster struck immediately. PaySwift's 6 senior full-time engineers stopped coding to explain business rules, set up laptops, untangle merge conflicts, and review unfamiliar pull requests. Communication exploded from 15 one-on-one links to 153!

Instead of recovering six weeks, the launch slipped by **four extra months**. PaySwift had just learned the most famous lesson in software history the hard way: **Brooks's Law**.

---

## Full-Time Staff vs. Contractors vs. Global Hubs

Every growing tech leader faces the same three talent choices: hire **full-time employees (FTEs)**, bring in **contractors or agencies**, or open a **global engineering hub** (such as Bengaluru, Warsaw, or Bogotá).

Think of running a beloved restaurant:
- **Full-Time Staff (Your Head Chef & Core Cooks):** They own your secret recipes, taste every dish, and improve the kitchen year after year. Use **FTEs** for your **core intellectual property (IP)**—the systems that make customers pick you over rivals.
- **Contractors & Agencies (Specialist Plumbers & Party Caterers):** Fantastic when you need a rare skill for 3 months (like a one-time database migration, accessibility audit, or seasonal surge) with a clear start and finish line. Never let contractors own your core architecture long-term, or all your system memory walks out the door the day the contract ends!
- **Global Engineering Hubs (Opening a Second Flagship Kitchen):** A global hub gives you incredible engineering talent and smart cost leverage—**if** you give that hub **complete end-to-end ownership** of real products (engineers, tech leads, product managers, and designers sitting together). If you treat a global hub like a "ticket-taking factory" waiting overnight for HQ instructions, time-zone ping-pong will kill speed and your best people will quit.

```mermaid
flowchart TD
    Q1["Is this Core Long-Term IP (Your Secret Sauce)?"]
    Q1 -->|"Yes"| A1["Hire Full-Time Staff (HQ or Autonomous Global Hub)"]
    Q1 -->|"No"| Q2["Is it a Short Burst or Rare One-Time Skill?"]
    Q2 -->|"Yes"| A2["Hire Contractors (Clear Boundary + Clean Handoff)"]
    Q2 -->|"No"| A3["Buy Off-the-Shelf SaaS (Chapter 9!)"]
```

| Talent Model | Everyday Analogy | Best Used For | Biggest Hidden Risk | Golden Rule |
|---|---|---|---|---|
| **Full-Time (HQ)** | Core kitchen chefs | Core IP, product discovery, architecture | Slow hiring & high fixed payroll | Protect senior focus; balance seniors + juniors |
| **Contractors** | Specialist plumber or caterer | 3–6 month bursts, migrations, niche audits | Knowledge walks out the door | Keep scope isolated; demand clean docs & tests |
| **Global Hub** | Second flagship restaurant | Scaling core & adjacent products globally | "Time-zone ping-pong" ticket factory | Give full local ownership (Eng + PM + Tech Lead) |

---

## Brooks's Law: Why Adding People Late Makes Projects Later

In 1975, IBM software pioneer Fred Brooks wrote a timeless law: **"Adding manpower to a late software project makes it later."**

Why? Think of nine cooks squeezing into a tiny food truck, or remember the old joke that *nine people cannot make a baby in one month*. Adding people mid-project triggers two invisible taxes:

1. **Ramp-Up Tax:** Newcomers cannot ship safely on day one. Your fastest existing engineers must stop writing code to train, pair, and review for weeks.
2. **Communication Tax:** Every pair of people who must stay in sync creates a communication link. With `n` people, total links grow as $n(n - 1) / 2$: a **5-person** squad has just **10 links**, while a **15-person** crowd has **105 links**! Everyone spends their day in Slack threads and alignment meetings instead of building.

```mermaid
flowchart LR
    subgraph Small["One Two-Pizza Team (5 People)"]
        S1["10 Communication Links -> Fast Shipping"]
    end
    subgraph Bloated["Panic-Expanded Team (15 People)"]
        B1["105 Communication Links + Ramp-Up Drain -> Gridlock!"]
    end
    subgraph Split["Two Split Teams + Clean API (5 + 5)"]
        P1["Checkout Team (10 Links)"] <-->|"Clean API Contract"| P2["Billing Team (10 Links)"]
    end
```

So what *should* you do when a critical project is behind schedule? You have two smart strategic moves: **trim scope** (ship the 80% that matters most on time) or **split the work along a clean API boundary** so a second small, self-contained team can run in parallel without bumping elbows.

---

## Designing Teams That Scale: Two-Pizza Squads & Team Topologies

Hiring brilliant people is wasted if your org chart forces them to wait in line for approvals. **Conway's Law** (Chapter 4) reminds us that software mirrors team communication—so smart leaders design the org chart *deliberately* to make software clean.

Two simple patterns from **Team Topologies** and Amazon's **two-pizza team** rule work for almost every company from 20 to 2,000 engineers:
- **Stream-Aligned Teams (5 to 8 people):** Small cross-functional squads (backend, frontend, QA, PM) that own one clear customer journey end-to-end—such as *Search*, *Checkout*, or *Mobile App*—and can deploy without begging five other teams for permission.
- **Platform Team (Small force-multiplier):** A dedicated internal team that builds paved roads—CI/CD pipelines, cloud guardrails, monitoring templates—so stream teams ship fast and safely without reinventing plumbing.

```mermaid
flowchart TD
    subgraph Streams["Stream-Aligned Teams (Own Customer Journeys End-to-End)"]
        T1["Checkout Squad (6 People)"]
        T2["Search Squad (6 People)"]
        T3["Global Hub: Mobile Squad (7 People)"]
    end
    P["Shared Platform Team (CI/CD, Cloud Templates, Auth Guardrails)"]
    P -->|"Self-Service Paved Road"| T1
    P -->|"Self-Service Paved Road"| T2
    P -->|"Self-Service Paved Road"| T3
```

Finally, watch your **seniority pyramid**. Hiring ten junior engineers without senior anchors stalls quality and burns out reviewers. Hiring ten principal architects with nobody to build everyday features creates endless design debates and zero shipped code. A healthy squad usually pairs **1–2 strong seniors** with **3–5 mid-level and junior builders**.

---

## Easy way to remember this

- **Match talent to IP:** Put **full-time staff** on your secret sauce, **contractors** on short clean bursts, and **global hubs** on full end-to-end products.
- **Respect Brooks's Law:** Never panic-hire onto a late, tightly coupled project—trim scope or split work along a clean API first.
- **Count the links:** Communication links explode with team size (`5` people = `10` links; `15` people = `105` links)—keep squads small ("two-pizza" size).
- **Build paved roads:** Pair autonomous **stream-aligned teams** with a lean **platform team** so growth adds speed instead of bureaucracy.

---

## Hands-On Labs

### Lab A — Brooks's Law & Team-Splitting Simulator

This script calculates communication links and mentoring drain when you panic-add 8 newcomers to a late 6-person project—and compares that against splitting the work cleanly into two independent 5-person teams connected by a stable API.

```python
# Lab A: Model Brooks's Law vs. splitting work into two independent two-pizza teams


def comm_links(n: int) -> int:
    """Pairwise communication channels among n people: n * (n - 1) / 2."""
    return n * (n - 1) // 2


def effective_weekly_output(
    seniors: int,
    newcomers: int,
    ramp_penalty_per_newcomer: float = 0.25,
    comm_tax_per_link: float = 0.015,
) -> float:
    """Estimate net effective engineer-weeks shipped per week during ramp-up."""
    total_people = seniors + newcomers
    # Newcomers produce 35% of normal output during ramp and consume senior mentoring time
    raw_output = seniors * 1.0 + newcomers * 0.35 - newcomers * ramp_penalty_per_newcomer
    overhead = comm_links(total_people) * comm_tax_per_link
    return round(max(0.5, raw_output - overhead), 2)


def weeks_to_finish(remaining_work: float, weekly_output: float) -> float:
    return round(remaining_work / weekly_output, 1)


if __name__ == "__main__":
    remaining_eng_weeks = 48.0

    # Option 1: Keep the original 6-person team focused
    out_stay = effective_weekly_output(seniors=6, newcomers=0)
    wks_stay = weeks_to_finish(remaining_eng_weeks, out_stay)

    # Option 2: Panic-add 8 newcomers to the exact same monolithic team (14 people!)
    out_panic = effective_weekly_output(seniors=6, newcomers=8)
    wks_panic = weeks_to_finish(remaining_eng_weeks, out_panic)

    # Option 3: Split cleanly into two 5-person teams (each has only 10 links; 4% API sync tax)
    team_output = effective_weekly_output(seniors=4, newcomers=1)
    out_split = round(2 * team_output * 0.96, 2)
    wks_split = weeks_to_finish(remaining_eng_weeks, out_split)

    print(f"Stay at 6 people        | links={comm_links(6):3d} | output={out_stay:4.2f}/wk | finish={wks_stay:4.1f} wks")
    print(f"Panic-add to 14 people  | links={comm_links(14):3d} | output={out_panic:4.2f}/wk | finish={wks_panic:4.1f} wks")
    print(f"Two split 5-person pods | links={comm_links(5):3d}x2| output={out_split:4.2f}/wk | finish={wks_split:4.1f} wks")

    assert comm_links(14) == 91
    assert wks_panic > wks_stay    # Brooks's Law: adding 8 people made the project LATER!
    assert wks_split < wks_stay    # Clean API split beats both!
    print("Lab A: PASS")
```

**What just happened:** Adding 8 newcomers to a 6-person team exploded communication channels from `15` to `91` and crushed effective weekly output from `5.78` to `5.44`, making the project finish *later*! Splitting into two autonomous 5-person squads with a clean API lifted output to `7.58/wk` and cut delivery time cleanly.

**Three quick practice ideas:**
1. Simulate week-by-week over 16 weeks where newcomers ramp from 35% productivity in Month 1 to 90% in Month 3 to find the exact break-even week.
2. Test what happens if the API boundary between the two split teams is messy (`25%` sync tax instead of `4%`).
3. Add a "scope trim" option that drops 25% low-value features from the 6-person team and compare finish dates.

---

### Lab B — Talent Sourcing Mix & IP Risk Scorecard

This script evaluates a company's staffing plan across projects, calculates annual blended talent cost, and catches two classic strategy failures: **Core IP Contractor Leakage** and **Global Hub Time-Zone Ping-Pong**.

```python
# Lab B: Audit talent sourcing plan for cost, Core IP leakage, and Global Hub autonomy
from dataclasses import dataclass

ANNUAL_RATE_USD = {
    "hq_fte": 185_000.0,
    "hub_fte": 75_000.0,
    "contractor": 220_000.0,
}


@dataclass
class StaffingLine:
    project: str
    is_core_ip: bool
    model: str              # "hq_fte", "hub_fte", or "contractor"
    headcount: int
    duration_months: int
    has_local_pm_and_lead: bool = True


def audit_sourcing_plan(lines: list[StaffingLine]) -> dict[str, object]:
    total_cost = 0.0
    warnings: list[str] = []

    for line in lines:
        cost = ANNUAL_RATE_USD[line.model] * line.headcount * (line.duration_months / 12.0)
        total_cost += cost

        if line.is_core_ip and line.model == "contractor" and line.duration_months > 6:
            warnings.append(f"IP LEAK RISK: {line.project} puts long-term Core IP on contractors.")
        if line.model == "hub_fte" and not line.has_local_pm_and_lead:
            warnings.append(f"PING-PONG RISK: {line.project} global hub lacks local PM & tech lead.")

    return {"total_cost_usd": round(total_cost, 2), "warnings": warnings}


if __name__ == "__main__":
    risky_plan = [
        StaffingLine("Core Checkout Engine", True, "contractor", headcount=8, duration_months=12),
        StaffingLine("Mobile App (Hub)", True, "hub_fte", headcount=6, duration_months=12, has_local_pm_and_lead=False),
        StaffingLine("One-Off SAP Migration", False, "contractor", headcount=4, duration_months=4),
    ]
    healthy_plan = [
        StaffingLine("Core Checkout Engine", True, "hq_fte", headcount=6, duration_months=12),
        StaffingLine("Mobile App (Hub)", True, "hub_fte", headcount=8, duration_months=12, has_local_pm_and_lead=True),
        StaffingLine("One-Off SAP Migration", False, "contractor", headcount=4, duration_months=4),
    ]

    r = audit_sourcing_plan(risky_plan)
    h = audit_sourcing_plan(healthy_plan)

    print(f"Risky Plan   | cost=${r['total_cost_usd']:10,.0f} | warnings={len(r['warnings'])}")
    for w in r["warnings"]:
        print("  -", w)
    print(f"Healthy Plan | cost=${h['total_cost_usd']:10,.0f} | warnings={len(h['warnings'])}")

    assert len(r["warnings"]) == 2
    assert len(h["warnings"]) == 0
    assert h["total_cost_usd"] < r["total_cost_usd"]  # Healthier AND cheaper!
    print("Lab B: PASS")
```

**What just happened:** The risky plan spent `$2.50 million` while putting core checkout IP on 12-month contractors and starving its global hub of local leadership. The healthy plan put full-time HQ staff on checkout, gave the global hub full local product + tech ownership, kept contractors strictly on the 4-month SAP burst, eliminated every strategic warning, and *saved* half a million dollars!

**Three quick practice ideas:**
1. Add a `senior_ratio` check to warn whenever any full-time team has fewer than 25% senior engineers.
2. Add a 15% annual recruiting fee to new FTE hires so Year-1 hiring costs are realistic alongside Year-2 savings.
3. Add a rule warning if contractor spend exceeds 25% of total annual engineering payroll.

---

## Plain-English Review & Interview Q&A

**Q1. When does it actually make strategic sense to hire contractors instead of full-time engineers?**  
Use contractors for **short, clearly bounded bursts** or **rare one-time skills**—like a 4-month legacy database migration, a security penetration test, or a temporary website redesign. Keep long-term core product systems with full-time employees so institutional knowledge compounds inside your company.

**Q2. What is Brooks's Law in one plain sentence?**  
Adding more people to an already late software project makes it finish even *later*, because existing engineers must pause work to train newcomers and communication overhead grows quadratically.

**Q3. If a critical project is slipping and Brooks's Law says not to add people, what should a leader do?**  
First, **cut non-essential scope** so the existing small team hits the deadline with the highest-value features. Second, if you truly need parallel speed over several months, **split the system along a clean API** so a second small team can work independently without constant meetings.

**Q4. Why do so many global engineering hubs fail to deliver fast results?**  
Because headquarters treats them as low-cost "ticket takers" with no local product manager, designer, or senior architect—forcing 24-hour delays on every tiny question. Successful global hubs own a complete product or platform end-to-end in their own time zone.

**Q5. How big should an ideal engineering squad be?**  
Aim for **5 to 8 people** (Amazon's famous "two-pizza team"). That is large enough to cover backend, frontend, testing, and product skills, yet small enough to keep communication fast and ownership crystal clear.

---

## 30-second chapter cheat sheet

- **Protect core IP with FTEs:** Full-time engineers build compounding product knowledge; contractors handle short, well-boxed bursts.
- **Empower global hubs:** Give remote hubs complete end-to-end product ownership (Eng + PM + Tech Lead), never overnight ticket queues.
- **Obey Brooks's Law:** Panic-hiring onto a late project multiplies communication links (`n(n-1)/2`) and slows down your best seniors.
- **Scale via clean boundaries:** Split large problems into autonomous **5–8 person stream-aligned teams** connected by crisp APIs.
- **Multiply output with a platform team:** Let one lean team build paved CI/CD and cloud roads so every product team moves faster.

---

**Next chapter — Vendor, Licensing, and Exit Strategy.**  
Your budget, portfolio, and engineering teams are now aligned—next, let's protect your company from painful vendor renewal shocks, sneaky licensing traps, and over-engineered "cloud-agnostic" detours.

---

## Technical References

1. Frederick P. Brooks Jr., *The Mythical Man-Month: Essays on Software Engineering* (Addison-Wesley, 1975 / 20th Anniversary Ed.) — https://en.wikipedia.org/wiki/The_Mythical_Man-Month
2. Matthew Skelton & Manuel Pais, *Team Topologies: Organizing Business and Technology Teams for Fast Flow* — https://teamtopologies.com/key-concepts
3. Melvin E. Conway, *How Do Committees Invent?* (Datamation, 1968 — Conway's Law) — https://www.melconway.com/Home/Conways_Law.html
4. Will Larson, *An Elegant Puzzle: Systems of Engineering Management* (Team Sizing & Org Design) — https://lethain.com/elegant-puzzle/
5. AWS Executive Insights, *Amazon's Two-Pizza Teams & Culture of Innovation* — https://docs.aws.amazon.com/whitepapers/latest/introduction-devops-aws/two-pizza-teams.html
