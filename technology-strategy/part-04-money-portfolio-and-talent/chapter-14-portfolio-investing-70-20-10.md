# Chapter 14 — Portfolio Investing: The 70-20-10 Rule

*Technology Strategy: From Zero to Expert · Part 4 — Money, Portfolio Bets, and Talent Strategy*  
**Bhawani Shanker**

> **Where we are:** Step 14 of 24 · Part 4 (Money & Talent) · Previously: Tech Budgeting, CapEx vs. OpEx, and FinOps (Ch 13) · Now: Portfolio Investing: The 70-20-10 Rule · Next: Engineering Organization, Hiring, and Sourcing Strategy (Ch 15)  
> **One-sentence big idea:** Treating your engineering time like a balanced investment portfolio—70% Core, 20% Adjacent, and 10% Transformational—protects today's revenue while steadily funding tomorrow's breakthroughs.

---

## Two Retail Rivals, Two Opposite Mistakes

Consider two competing grocery chains with identical 100-engineer tech teams: **SafeMart** and **HypeLabs**.

SafeMart's leadership hated risk. They put **100%** of their engineers into polishing their existing web checkout and store inventory software. For three years, SafeMart ran like clockwork—until mobile 20-minute delivery reshaped the market and SafeMart had zero mobile expertise ready to respond.

HypeLabs made the exact opposite mistake. Dazzled by buzzwords, they pulled **60%** of their engineers onto drone delivery, VR shopping aisles, and experimental crypto loyalty points. Meanwhile, their main website slowed to a crawl and crashed every weekend. Customers left long before a single drone ever took off.

Both companies failed for the same reason: they treated engineering time like an all-or-nothing gamble instead of a **balanced investment portfolio**.

---

## The 70-20-10 Rule Explained Like Personal Savings

Imagine you are investing your own retirement savings. Would you keep 100% under a mattress where inflation eats it? No. Would you bet 100% on one unproven lottery ticket? Definitely not! You spread your money across safe steady earners, growing expansions, and a tiny slice of high-upside bets.

The **70-20-10 Rule**—popularized by Google and Harvard Business Review's classic innovation research—applies that exact same wisdom to your engineering time and budget:

1. **70% Core (Protect today's cash cow):** Improving the main product that already pays everyone's salaries—making it faster, more reliable, easier to use, and paying down tech debt. Low risk, dependable return.
2. **20% Adjacent (Expand into nearby wins):** Taking what you already do well and stretching it to a neighboring market or customer need—like a home-cleaning app adding laundry pickup, or an invoicing tool adding payroll. Medium risk, strong growth.
3. **10% Transformational (Bold bets on the future):** Creating genuinely new products or business models that could become your *next* Core in 3 to 5 years—like an AI-native assistant or a brand-new marketplace. High risk: most ideas will fail, and that is okay because one big winner pays for ten small experiments!

```mermaid
flowchart TD
    P["Engineering Capacity Portfolio (100%)"]
    P --> C["70% Core (Cash Cow): Speed, Reliability, Top Customer Requests"]
    P --> A["20% Adjacent (Nearby Growth): New Segments, Add-On Products"]
    P --> T["10% Transformational (Future Bets): Breakthrough Tech & New Models"]
```

Notice the surprising payoff pattern found in real corporate studies: while **70%** of effort goes to Core, those projects protect steady profit—whereas the smaller **20% Adjacent** and **10% Transformational** slices often generate a huge share of long-term company value growth!

---

## How the Ratio Shifts from Startup to Mature Enterprise

A common trap is treating `70-20-10` like a rigid law carved in stone. In real life, your right mix depends heavily on **what stage your company is in**—just like a 25-year-old invests differently from someone retiring next month.

- **Early Startup (90-10-0 or 85-15-0):** You do not have a proven cash cow yet! Put almost every engineer into finding product-market fit, keeping only a tiny slice for quick customer experiments.
- **Scale-Up / Growth Company (70-20-10):** Your main engine works and revenue is climbing. This is the sweet spot for the classic 70-20-10 mix—defend the core, launch adjacent modules, and plant one or two future seeds.
- **Mature Enterprise Facing Disruption (60-25-15 or 55-25-20):** Your legacy business is steady today, yet AI or nimbler rivals threaten to eat it over the next five years. You must deliberately shift extra talent into Adjacent and Transformational bets before your Core declines.
- **Turnaround / Reliability Crisis (85-15-0 temporarily):** If outages are bleeding customers today, pause moonshots for two quarters and fix the burning house first!

| Company Stage | Suggested Mix (Core / Adj / Trans) | Main Strategic Goal | Biggest Trap to Avoid |
|---|---|---|---|
| **Early Startup** | `90 / 10 / 0` | Find product-market fit fast | Building side quests before Core works |
| **Growth Scale-Up** | `70 / 20 / 10` | Scale cash cow + build next engine | Letting urgent bugs steal the 20% and 10% |
| **Mature (Disrupted)** | `60 / 25 / 15` | Reinvent before legacy shrinks | Comfortably sitting at `95 / 5 / 0` (SafeMart) |
| **Crisis / Turnaround** | `85 / 15 / 0` | Stop outages and customer churn | Chasing shiny demos while Core burns (HypeLabs) |

```mermaid
flowchart LR
    S1["Early Startup (90/10/0)"] --> S2["Scale-Up (70/20/10)"]
    S2 --> S3["Mature Enterprise (60/25/15)"]
    S2 -. "If Core Breaks!" .-> S4["Short Crisis Reset (85/15/0)"]
    S4 -. "Stabilized" .-> S2
```

---

## Protecting Your 10% Bets: Ring-Fencing and Clean Kill Rules

Writing "10% Transformational" on a slide is easy. Actually keeping it alive is hard because two silent killers attack every portfolio:

1. **Silent Core Creep (Peanut-Buttering):** You tell 10 engineers to spend "10% of their Friday" on a bold new idea. Every Friday, an urgent customer bug shows up, and the 10% quietly becomes 0%. **Fix:** **Ring-fence** a tiny dedicated squad (even just 2 or 3 full-time builders) for a fixed 6-to-12-week window so Core fires cannot steal their calendar.
2. **Zombie Moonshots:** A flashy 10% project misses every customer goal for 18 months, yet nobody wants to cancel it out of embarrassment. **Fix:** Use **stage-gate funding**—just like a gardener starting 10 seeds in small cups and moving only the 2 strongest sprouts into big garden beds! Every transformational bet gets small initial funding, clear **kill criteria** (e.g., "at least 15 paying pilot users in 90 days"), and public praise for clean lessons even when a bet is sunsetted.

```mermaid
flowchart LR
    I["Idea Pitch"] --> G1["Gate 1: 6-Week Prototype (2 Engineers)"]
    G1 -->|"Users Love It"| G2["Gate 2: Paid Customer Pilot"]
    G1 -->|"No Demand"| K1["Clean Sunset & Share Lessons"]
    G2 -->|"Hits Revenue Target"| G3["Graduate into 20% Adjacent!"]
    G2 -->|"Stalls"| K2["Stop Early & Free Capacity"]
```

---

## Easy way to remember this

- **Think like a portfolio manager:** Split engineering time across **70% Core** (cash cow), **20% Adjacent** (nearby expansion), and **10% Transformational** (bold future bets).
- **Match your stage:** Early startups focus `90/10/0`; scale-ups run `70/20/10`; mature firms facing disruption shift toward `60/25/15`.
- **Ring-fence the 10%:** Two dedicated builders for 8 weeks beat twenty engineers giving "spare Friday hours" that vanish during bug spikes.
- **Seed small, kill cleanly:** Use stage gates and clear proof points so winning bets graduate to Adjacent and weak bets stop early without shame.

---

## Hands-On Labs

### Lab A — Engineering Portfolio Allocation & Drift Detector

This script measures how an engineering organization *actually* spent its engineer-weeks over a quarter, compares that against its company-stage target (`Startup`, `Scale-Up`, or `Mature`), and flags hidden **Core Creep** or **Hype Over-Betting**.

```python
# Lab A: Detect engineering portfolio drift against stage-based 70-20-10 targets
from dataclasses import dataclass

STAGE_TARGETS: dict[str, tuple[float, float, float]] = {
    "startup": (90.0, 10.0, 0.0),
    "scale_up": (70.0, 20.0, 10.0),
    "mature_disrupted": (60.0, 25.0, 15.0),
}


@dataclass
class QuarterAllocation:
    team_name: str
    stage: str
    core_weeks: float
    adjacent_weeks: float
    transform_weeks: float


def audit_portfolio(q: QuarterAllocation) -> dict[str, object]:
    total = q.core_weeks + q.adjacent_weeks + q.transform_weeks
    actual = (
        round(100.0 * q.core_weeks / total, 1),
        round(100.0 * q.adjacent_weeks / total, 1),
        round(100.0 * q.transform_weeks / total, 1),
    )
    target = STAGE_TARGETS[q.stage]
    core_drift = round(actual[0] - target[0], 1)
    trans_drift = round(actual[2] - target[2], 1)

    if core_drift > 10.0:
        diagnosis = "CORE CREEP: Future bets are being starved!"
    elif core_drift < -15.0:
        diagnosis = "OVER-BETTING: Core reliability is at risk!"
    else:
        diagnosis = "BALANCED: Aligned with company stage."

    return {
        "actual_pct": actual,
        "target_pct": target,
        "core_drift": core_drift,
        "trans_drift": trans_drift,
        "diagnosis": diagnosis,
    }


if __name__ == "__main__":
    cases = [
        QuarterAllocation("SafeMart", "mature_disrupted", core_weeks=920, adjacent_weeks=60, transform_weeks=20),
        QuarterAllocation("HypeLabs", "scale_up", core_weeks=400, adjacent_weeks=150, transform_weeks=450),
        QuarterAllocation("SteadyScale", "scale_up", core_weeks=680, adjacent_weeks=210, transform_weeks=110),
    ]

    results = {}
    for c in cases:
        res = audit_portfolio(c)
        results[c.team_name] = res
        print(f"{c.team_name:12s} | actual={res['actual_pct']} vs target={res['target_pct']} -> {res['diagnosis']}")

    assert results["SafeMart"]["diagnosis"].startswith("CORE CREEP")
    assert results["HypeLabs"]["diagnosis"].startswith("OVER-BETTING")
    assert results["SteadyScale"]["diagnosis"].startswith("BALANCED")
    print("Lab A: PASS")
```

**What just happened:** The auditor caught `SafeMart` starving its future (`92%` Core when a disrupted mature firm needs `60%`), caught `HypeLabs` starving its cash cow (`40%` Core), and confirmed `SteadyScale` stayed cleanly within its `70/20/10` guardrails.

**Three quick practice ideas:**
1. Add a `"crisis"` stage target (`85/15/0`) and test how a temporary turnaround changes the audit diagnosis.
2. Calculate the exact number of engineers to move between buckets to restore the target mix next quarter.
3. Split `core_weeks` into `unplanned_bugs` vs. `planned_core_features` so teams can spot when tech debt is eating Core too.

---

### Lab B — Stage-Gate Innovation Portfolio Expected-Value Simulator

This script models why a 10% transformational bucket works mathematically: even if 4 out of 5 bold bets fail, killing weak ideas early at **Gate 1** keeps losses tiny so the single big winner lifts total company return dramatically.

```python
# Lab B: Compare Stage-Gate disciplined killing vs. "Never Kill a Zombie" portfolios
from dataclasses import dataclass


@dataclass
class Bet:
    name: str
    bucket: str
    gate1_cost: float
    full_build_cost: float
    passes_gate1: bool
    payoff_if_built: float


def run_portfolio(bets: list[Bet], use_stage_gates: bool) -> dict[str, float]:
    total_cost = 0.0
    total_payoff = 0.0
    killed_early = 0

    for bet in bets:
        if use_stage_gates and not bet.passes_gate1:
            total_cost += bet.gate1_cost
            killed_early += 1
        else:
            total_cost += bet.gate1_cost + bet.full_build_cost
            total_payoff += bet.payoff_if_built

    net_value = round(total_payoff - total_cost, 2)
    roi = round(net_value / total_cost, 2)
    return {
        "total_cost": round(total_cost, 2),
        "total_payoff": round(total_payoff, 2),
        "net_value": net_value,
        "roi": roi,
        "killed_early": killed_early,
    }


if __name__ == "__main__":
    portfolio = [
        # Core & Adjacent steady wins
        Bet("Core Checkout Speed", "Core", 100_000, 600_000, True, 1_100_000),
        Bet("Adjacent B2B Portal", "Adjacent", 100_000, 400_000, True, 1_200_000),
        # Five small 10% transformational bets: 4 fail early, 1 becomes a breakout hit!
        Bet("AI Voice Reorder", "Transform", 50_000, 450_000, True, 2_800_000),
        Bet("VR Store Aisle", "Transform", 50_000, 450_000, False, 0),
        Bet("Drone Roof Drop", "Transform", 50_000, 450_000, False, 0),
        Bet("Crypto Points", "Transform", 50_000, 450_000, False, 0),
        Bet("Smart Fridge App", "Transform", 50_000, 450_000, False, 0),
    ]

    zombies = run_portfolio(portfolio, use_stage_gates=False)
    gated = run_portfolio(portfolio, use_stage_gates=True)

    print(f"No Kill Rules (Zombies): cost=${zombies['total_cost']:,.0f} | net=${zombies['net_value']:,.0f} | ROI={zombies['roi']}x")
    print(f"Stage-Gate Discipline:   cost=${gated['total_cost']:,.0f} | net=${gated['net_value']:,.0f} | ROI={gated['roi']}x (killed {gated['killed_early']} early)")

    assert gated["killed_early"] == 4
    assert gated["net_value"] - zombies["net_value"] == 1_800_000.0
    assert gated["roi"] > zombies["roi"] * 2
    print("Lab B: PASS")
```

**What just happened:** Both portfolios discovered the exact same breakout winner (`AI Voice Reorder`). Yet keeping four zombie bets alive wasted `$1.8 million` and dragged ROI down—while disciplined **Gate 1** checks killed the four duds for `$50k` each and boosted total portfolio ROI from `0.38x` to `1.68x`!

**Three quick practice ideas:**
1. Remove the `Transform` bucket completely (Core + Adjacent only) to compare the safe baseline return against the stage-gated portfolio.
2. Add a `false_negative` risk where a strict Gate 1 accidentally kills a future winner, and see how cheap prototypes reduce that risk.
3. Add a `time_to_payoff_years` field so you can see why Core funds the company in Year 1 while Transform pays off in Year 3.

---

## Plain-English Review & Interview Q&A

**Q1. What is the 70-20-10 rule in technology strategy?**  
It is a simple portfolio guideline for engineering time and budget: spend **70%** protecting and improving your **Core** business, **20%** expanding into **Adjacent** nearby wins, and **10%** testing **Transformational** future bets.

**Q2. Should a 12-person seed startup follow 70-20-10 strictly?**  
No! An early startup does not have a stable cash cow yet. It should run closer to **90-10-0**—putting almost all energy into proving the core product before branching into multi-year moonshots.

**Q3. Why do 10% transformational initiatives usually die quietly inside busy companies?**  
Because leaders try to fund them with "leftover Friday time" instead of ring-fenced capacity. Whenever an urgent bug or sales request lands on the Core team, those spare hours disappear first.

**Q4. If 8 out of 10 transformational ideas fail, doesn't that mean the 10% bucket is a waste of money?**  
Not if you use **stage gates**! Starting each idea as a tiny, cheap 6-week experiment keeps failure costs low—and just one breakout product that grows into a new Core business can pay back twenty small experiments many times over.

**Q5. How do you know when an Adjacent or Transformational bet should be moved into Core?**  
Once a bet has repeat paying customers, predictable revenue, and clear operational needs (uptime SLAs, support tickets, regular upgrades), it graduates! At that point, fund it inside your Core or Adjacent roadmap and open a fresh 10% slot for the next bold seed.

---

## 30-second chapter cheat sheet

- **Balance three horizons:** **70% Core** (cash cow), **20% Adjacent** (nearby expansion), and **10% Transformational** (future bets).
- **Avoid both extremes:** `100% Core` leaves you disrupted tomorrow; `60% Moonshots` breaks your business today.
- **Adapt to your stage:** Startups lean `90/10/0`; scale-ups run `70/20/10`; mature firms under threat shift toward `60/25/15`.
- **Ring-fence small squads:** Protect 10% builders from daily Core firefighting instead of hoping for "spare hours."
- **Use stage gates & kill criteria:** Start bets tiny, double down on real customer pull, and celebrate clean early sunsets.

---

**Next chapter — Engineering Organization, Hiring, and Sourcing Strategy.**  
You now have a clear budget and a balanced 70-20-10 portfolio—next, let's build the team to execute it by deciding when to hire full-time staff, when to use contractors, how to run global hubs, and how to avoid Brooks's Law.

---

## Technical References

1. Bansi Nagji & Geoff Tuff, *Managing Your Innovation Portfolio* (Harvard Business Review, 2012) — https://hbr.org/2012/05/managing-your-innovation-portfolio
2. McKinsey & Company, *Enduring Ideas: The Three Horizons of Growth* — https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/enduring-ideas-the-three-horizons-of-growth
3. Steve Blank, *McKinsey's Three Horizons Model Defined Innovation for Years. Here's Why It No Longer Applies* (Harvard Business Review, 2019) — https://hbr.org/2019/02/mckinseys-three-horizons-model-defined-innovation-for-years-heres-why-it-no-longer-applies
4. Eric Schmidt & Jonathan Rosenberg, *How Google Works* (70-20-10 Resource Allocation Principle) — https://www.howgoogleworks.com/
5. Atlassian, *How to Use the 70-20-10 Model to Balance Product Roadmaps* — https://www.atlassian.com/agile/product-management/product-roadmaps
