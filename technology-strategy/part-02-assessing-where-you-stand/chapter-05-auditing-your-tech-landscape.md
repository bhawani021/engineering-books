# Chapter 5 — Auditing Your Current Tech Landscape Honestly

*Technology Strategy: From Zero to Expert · Part 2 — Assessing Where You Stand Today*  
**Bhawani Shanker**

> **Where we are:** Step 5 of 24 · Part 2 (Diagnosis) · Previously: Technology strategy foundations and tying tech to business goals (Ch 1–4) · Now: Running a blunt 2-week health check across your real tech stack · Next: Wardley Mapping Made Simple (Ch 6)  
> **One-sentence big idea:** Good strategy starts with brutal honesty, and a quick 2-week checkup across five plain lenses exposes the hidden tech problems that shiny executive slides cover up.

---

## The green dashboard that lied

On a Monday morning in April, the engineering VP of a fast-growing logistics company walked into the boardroom with a spotless status deck. Every single box on the technology slide glowed bright **green**. Uptime looked healthy, cloud spending looked steady, and the roadmap looked packed with exciting features.

Three hours later, a tiny one-line tax change broke customer invoicing across four countries. It took six engineers two full days just to figure out which server ran the billing script, because nobody dared touch a 9-year-old codebase with zero automated tests.

Inside tech circles, leaders call that a **watermelon metric**: **green on the outside, bright red on the inside**.

Think of auditing your tech landscape like buying a used car. If you only stare at a freshly waxed hood and trust the seller's smile, you will buy a lemon. A smart buyer pops the hood, checks the oil, tests the brakes, and looks underneath for rust—**before** planning a cross-country road trip.

---

## Why 6-month audits fail (and why 2 weeks is enough)

Many companies hear "tech audit" and picture a team of external consultants billing for six months to produce a 300-page PDF nobody ever reads. By the time that binder lands on the CEO's desk, half the facts are already stale.

A **blunt 2-week tech health check** works much better. You do not need to inspect every single line of code in the company. You only need enough **hard, verifiable evidence** to see what is helping the business win and what is quietly dragging it down.

Think of it like an emergency room triage check: pulse, blood pressure, fever, and X-ray. In 15 minutes a doctor knows whether you need rest, stitches, or surgery.

```mermaid
flowchart TD
    S["Start: Plan Next Year's Tech Strategy"] --> Q{"How Do We Assess Today?"}
    Q -->|"Executive Slide Deck & Gut Feel"| B1["Watermelon Illusion (Green Outside, Red Inside)"]
    Q -->|"Blunt 2-Week Evidence Health Check"| G1["Pull Raw System Facts & Shadow Real Work"]
    B1 --> B2["Strategy Built on Wishful Thinking"]
    G1 --> G2["One-Page Honest Diagnosis Across 5 Lenses"]
```

---

## The 5 honest lenses of a tech health check

To get past rosy opinions, look at your technology through **five plain lenses**. Together, they tell you how fast you move, how fragile you are, how safe you are, how trapped you are, and where your money actually goes.

```mermaid
flowchart LR
    L1["1. Delivery Speed (Idea to Live Users)"] --> R["Honest 1-Page Tech Health Report"]
    L2["2. Reliability & Tech Debt (Breaks & Duct Tape)"] --> R
    L3["3. Security & Compliance (Locks & Fire Exits)"] --> R
    L4["4. Vendor Lock-In (Cost to Walk Away)"] --> R
    L5["5. Cost & KTLO (Lights On vs. New Value)"] --> R
```

Here is what each lens means in everyday English:

1. **Delivery Speed:** How long does it take to ship a small, safe change—like tweaking a checkout button—from an engineer's laptop to real customers? Think of a restaurant kitchen: if frying one egg takes 45 minutes because three managers must sign a clipboard first, the kitchen is clogged.
2. **Reliability & Tech Debt:** How often do systems break at 2:00 a.m., and how much messy "duct tape" slows down daily work? **Tech debt** is just like credit-card debt: taking shortcuts today gets you something fast, but you pay painful "interest" every week afterward in extra bugs and slow fixes.
3. **Security & Compliance:** Are your doors locked, your software patched, and customer data protected from leaks or fines? Think of smoke alarms and fire exits—skipping them feels cheap until the day a fire starts.
4. **Vendor Lock-In:** What happens if your main cloud provider, payment platform, or software vendor doubles its prices tomorrow? **Vendor lock-in** is like buying a cheap printer that only accepts \$200 proprietary ink cartridges—once you are inside, switching out hurts badly.
5. **Cost & KTLO ("Keep The Lights On"):** **KTLO** is the share of your budget and engineering hours spent merely keeping existing systems running—patching servers, answering alerts, and renewing licenses. If 80% of your paycheck goes to fixing leaks in an old roof, you have almost nothing left to remodel the kitchen.

| Lens | Plain Question to Ask | Sugar-Coated Slide Claim | Hard Evidence to Pull in 2 Weeks | Red Flag |
|---|---|---|---|---|
| **Delivery Speed** | How fast does a small safe fix reach users? | *"We are agile and sprint every 2 weeks!"* | Median time from code commit to live production (**lead time**) | Takes > 14 days for a tiny change |
| **Reliability & Debt** | How stable is production and how messy is the code? | *"99.9% uptime on our main homepage!"* | Incident count, pages per week, % of releases causing bugs | > 15% of releases break production |
| **Security & Compliance** | Could one mistake leak data or fail an audit? | *"We passed our annual checklist last year."* | Count of unpatched critical flaws, shared admin passwords, backup restore test | Critical flaws open > 30 days or untested backups |
| **Vendor Lock-In** | How hard is it to leave our biggest vendors? | *"Our cloud partner loves us!"* | Contract renewal traps, proprietary data formats, estimated exit months | > 18 months & huge fees to switch one core vendor |
| **Cost & KTLO** | How much money builds new value vs. old upkeep? | *"IT spend is right on budget!"* | Split of engineering hours & cloud bills: KTLO vs. new features | > 70% of budget stuck in KTLO |

---

## Running the 2-week checkup without drama

A good audit is **blameless**. If engineers think you are hunting for someone to fire, they will hide every skeleton in the closet. Tell everyone upfront: *"We are inspecting the plumbing, not grading people."*

Follow a simple 10-working-day rhythm:

- **Days 1–3 (Pull raw numbers):** Grab real logs—release timestamps, incident tickets, cloud invoices, vulnerability scans, and vendor contracts. Zero surveys allowed yet.
- **Days 4–7 (Walk the floor):** Sit next to two engineers and watch them ship one real bug fix from start to finish. Sit with an on-call responder and read last month's five worst outage notes. Ten minutes of watching beats ten hours of slide decks.
- **Days 8–10 (Write the blunt one-pager):** Rate each of the 5 lenses **Green, Amber, or Red** based strictly on the facts you saw, list the top three scary risks, and share it openly with business and tech leaders together.

Notice what happens when you show the CEO that **78% of engineering time goes to KTLO** and a 5-line bug fix takes **19 days to ship**. Suddenly, executives stop asking *"Why are engineers so slow?"* and start asking *"How do we clear this mess so we can grow?"*

---

## Easy way to remember this

Keep one short acronym and two quick rules in your head:

- **D-R-S-V-C** (the 5 audit lenses): **D**elivery Speed, **R**eliability & Debt, **S**ecurity & Compliance, **V**endor Lock-In, **C**ost & KTLO.
- **Watch for watermelons:** Green executive slides often hide bright-red daily pain underneath.
- **Pop the hood in 2 weeks:** Logs, live shadowing, and contracts beat 6-month consulting binders every time.

---

## Hands-on Python labs

Both scripts use only the Python 3 standard library. Run them in your terminal to expose watermelon slides and measure how much KTLO drains your strategy capacity.

### Lab A — Watermelon Slide Detector & 5-Lens Health Scorer

This script compares executive RAG ("Red / Amber / Green") slide claims against hard telemetry across all five lenses and flags hidden watermelon illusions.

```python
# Lab A: Compare sugar-coated executive slides against hard 2-week audit metrics

def grade_metrics(metrics: dict[str, float]) -> dict[str, str]:
    """Turn raw operational numbers into blunt Green / Amber / Red grades."""
    grades = {}
    # 1. Delivery Speed: median days from commit to live production
    lead_days = metrics["lead_time_days"]
    grades["Delivery"] = "Green" if lead_days <= 3 else ("Amber" if lead_days <= 14 else "Red")

    # 2. Reliability & Debt: % of releases causing a production bug or rollback
    fail_pct = metrics["change_failure_pct"]
    grades["Reliability"] = "Green" if fail_pct <= 5 else ("Amber" if fail_pct <= 15 else "Red")

    # 3. Security: count of critical unpatched vulnerabilities older than 30 days
    crit_vulns = metrics["open_critical_vulns"]
    grades["Security"] = "Green" if crit_vulns == 0 else ("Amber" if crit_vulns <= 2 else "Red")

    # 4. Vendor Lock-In: estimated months required to leave top critical vendor
    exit_months = metrics["vendor_exit_months"]
    grades["VendorLockIn"] = "Green" if exit_months <= 6 else ("Amber" if exit_months <= 18 else "Red")

    # 5. Cost & KTLO: % of tech budget spent just keeping the lights on
    ktlo_pct = metrics["ktlo_budget_pct"]
    grades["CostKTLO"] = "Green" if ktlo_pct <= 45 else ("Amber" if ktlo_pct <= 70 else "Red")
    return grades


def detect_watermelons(slide_claims: dict[str, str], actual_grades: dict[str, str]) -> list[str]:
    """Flag lenses claimed Green on executive slides that are actually Red."""
    watermelons = []
    print(f"{'Lens':14s} | {'Exec Slide':10s} | {'Real Fact':10s} | Diagnosis")
    print("-" * 58)
    for lens, claimed in slide_claims.items():
        real = actual_grades[lens]
        if claimed == "Green" and real == "Red":
            note = "WATERMELON! (Green outside, Red inside)"
            watermelons.append(lens)
        elif claimed != real:
            note = "Sugar-coated (Needs honest update)"
        else:
            note = "Honest match"
        print(f"{lens:14s} | {claimed:10s} | {real:10s} | {note}")
    return watermelons


def main() -> None:
    # Executive deck from our opening logistics story
    exec_slides = {
        "Delivery": "Green",
        "Reliability": "Green",
        "Security": "Green",
        "VendorLockIn": "Amber",
        "CostKTLO": "Green",
    }
    raw_audit_facts = {
        "lead_time_days": 19.0,
        "change_failure_pct": 22.0,
        "open_critical_vulns": 5.0,
        "vendor_exit_months": 14.0,
        "ktlo_budget_pct": 78.0,
    }

    actual = grade_metrics(raw_audit_facts)
    watermelons = detect_watermelons(exec_slides, actual)
    print(f"\nWatermelon illusions exposed: {len(watermelons)} -> {watermelons}")

    assert actual == {
        "Delivery": "Red",
        "Reliability": "Red",
        "Security": "Red",
        "VendorLockIn": "Amber",
        "CostKTLO": "Red",
    }
    assert watermelons == ["Delivery", "Reliability", "Security", "CostKTLO"]
    print("Lab A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Four of the five lenses looked "Green" on the board slide while hard telemetry screamed **Red**. Grading from real numbers instead of opinions kills wishful thinking in seconds.

### Lab B — KTLO Tax & True Strategy Capacity Calculator

This script shows how much engineering capacity is truly left to build new business value after subtracting KTLO upkeep, tech-debt drag, and emergency firefighting.

```python
# Lab B: Measure how KTLO and tech debt shrink real capacity for new strategy bets

def calculate_capacity(
    total_engineers: int,
    ktlo_pct: float,
    firefighting_pct: float,
    debt_drag_pct: float,
) -> dict[str, float]:
    """Split engineering headcount into upkeep, firefighting, debt drag, and net new value."""
    ktlo_eng = total_engineers * (ktlo_pct / 100.0)
    fire_eng = total_engineers * (firefighting_pct / 100.0)
    remaining = max(0.0, total_engineers - ktlo_eng - fire_eng)
    # Tech debt acts like friction on the remaining builders
    debt_lost = remaining * (debt_drag_pct / 100.0)
    net_strategy = remaining - debt_lost
    return {
        "ktlo": round(ktlo_eng, 1),
        "firefighting": round(fire_eng, 1),
        "debt_drag": round(debt_lost, 1),
        "net_strategy": round(net_strategy, 1),
        "effective_pct": round((net_strategy / total_engineers) * 100.0, 1),
    }


def main() -> None:
    team_size = 50
    before = calculate_capacity(team_size, ktlo_pct=60.0, firefighting_pct=18.0, debt_drag_pct=40.0)
    after = calculate_capacity(team_size, ktlo_pct=35.0, firefighting_pct=7.0, debt_drag_pct=15.0)

    print("50-Engineer Organization — Before vs. After Paying Down KTLO & Debt:")
    print(f"  Before -> KTLO: {before['ktlo']}, Fires: {before['firefighting']}, "
          f"Debt Drag: {before['debt_drag']} | Net Strategy Builders: {before['net_strategy']} ({before['effective_pct']}%)")
    print(f"  After  -> KTLO: {after['ktlo']}, Fires: {after['firefighting']}, "
          f"Debt Drag: {after['debt_drag']} | Net Strategy Builders: {after['net_strategy']} ({after['effective_pct']}%)")

    gained = round(after["net_strategy"] - before["net_strategy"], 1)
    print(f"  Capacity unlocked without hiring a single person: +{gained} full-time builders!")

    assert before["net_strategy"] == 6.6
    assert after["net_strategy"] == 24.6
    assert gained == 18.0
    print("Lab B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** A 50-engineer company buried in KTLO, fires, and tech debt only has **6.6 effective builders** working on the future. Cleaning up the foundations unlocks **18 extra builders**—without spending a dime on new recruiting!

### Try it yourself (3 quick practice ideas)

1. In Lab A, add a sixth check for **Backup Recovery** (days since the last *tested* database restore) and mark Security automatically **Red** if backups have never been tested in 90 days.
2. In Lab B, multiply `net_strategy` by an average annual engineer cost (say \$150,000) to calculate the exact dollar value of the **KTLO tax** your company pays every year.
3. Pick one system your team owns and run a mini 60-minute audit: write down one real number for Delivery Speed, Reliability, Security, Vendor Lock-In, and KTLO.

---

## Plain-English Q&As

**Q1: What is a "watermelon metric," and why does it happen so often?**  
A watermelon metric looks green on executive dashboards while frontline teams are bleeding red underneath. It happens when leaders punish bad news, so managers quietly massage status colors to avoid getting yelled at in meetings.

**Q2: Isn't 2 weeks too short to audit a complex enterprise tech stack?**  
No! You are running a **strategic health check**, not a courtroom forensic investigation. Two weeks of raw logs, invoices, and watching real engineers ship code gives you 90% of the truth needed to make smart strategic choices.

**Q3: What is a healthy KTLO percentage for a growing company?**  
Most healthy, competitive companies aim to keep **KTLO under 40–50%** of total tech spend so at least half of their investment creates new customer value. Once KTLO crosses 70%, the company feels frozen even with a big budget.

**Q4: Is vendor lock-in always bad?**  
Not always! Sometimes using a vendor's specialized tool saves you two years of work and helps you beat rivals to market. Lock-in only turns dangerous when you accept it *accidentally* without knowing the switching cost or having a backup exit plan.

**Q5: How do I get engineers to be brutally honest during the audit?**  
Make it strictly blameless and act on what they tell you. When engineers see that surfacing ugly tech debt leads to dedicated cleanup time instead of finger-pointing, they will hand you the full truth on Day 1.

---

## 30-second chapter cheat sheet

- **Inspect before you strategize:** Never build a multi-year tech plan on top of sugar-coated green slides.
- **Use the 5 blunt lenses (D-R-S-V-C):** Delivery Speed, Reliability & Tech Debt, Security & Compliance, Vendor Lock-In, and Cost & KTLO.
- **Run a 2-week evidence sprint:** Pull raw logs, watch one live change ship, and publish a plain one-page truth report.
- **Expose watermelons:** Compare leadership opinions side by side with hard operational facts.
- **Shrink the KTLO tax:** Cutting upkeep and firefighting unlocks far more real building power than hiring blindly.

**Next chapter — Wardley Mapping Made Simple.** Now that you have an honest picture of your tech stack's health, Chapter 6 gives you a simple visual map to see which pieces you should custom-build to win customers—and which boring pieces you should stop building and rent instead.

---

## Technical References

1. DORA (DevOps Research and Assessment), *DORA's Software Delivery Metrics*: https://dora.dev/guides/dora-metrics-four-keys/
2. Martin Fowler, *Technical Debt Quadrant*: https://martinfowler.com/bliki/TechnicalDebtQuadrant.html
3. AWS Architecture Center, *AWS Well-Architected Framework*: https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html
4. NIST, *The NIST Cybersecurity Framework (CSF) 2.0*: https://www.nist.gov/cyberframework
5. Gregor Hohpe, *The Software Architect Elevator — Riding the Elevator to Strategy*: https://architectelevator.com/
