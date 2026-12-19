# Chapter 18 — Turning Strategy into a Multi-Horizon Roadmap

*Technology Strategy: From Zero to Expert · Part 5 — Writing, Selling, and Executing the Strategy*  
**Bhawani Shanker**

> **Where we are:** Step 18 of 24 · Part 5 (Writing & Execution) · Previously: Writing a 5-Page Tech Strategy (Ch 17) · Now: Multi-Horizon Roadmaps & Architecture Runway · Next: Defending Strategy to the Board (Ch 19)  
> **One-sentence big idea:** Ditch brittle 24-month date promises for a Now / Next / Later roadmap that sequences hidden dependencies early and builds Architecture Runway before product teams need to take off.

---

## The Two-Year Gantt Chart That Broke in Week Three

FleetFlow built delivery software for local trucking companies. After signing off on a brand-new tech strategy, the leadership team asked for a 24-month project plan. Engineering produced a dazzling wall-sized Gantt chart promising exact launch dates—right down to *"Launch Instant Driver Payouts on Friday, October 17 next year."*

Three weeks later, a major enterprise customer asked for a custom billing export, pushing the first team back by a month. Then in Month 5, the Payouts squad opened the old accounting database and froze: the database could only run batch updates once per night at 2:00 AM. Real-time payouts were impossible without four months of ledger groundwork first.

Every single date on the wall chart tumbled like dominoes. Sales was furious, engineers felt like liars, and leadership lost faith in planning. FleetFlow's mistake was not poor coding—it was pretending they could predict exact Fridays two years away while ignoring the hidden foundation underneath.

---

## Why Now / Next / Later Beats Date-Packed Gantt Charts

Predicting software delivery works just like weather forecasting. You can confidently pack an umbrella for **tomorrow afternoon**, pick a coat for **next week**, and only guess the rough season **nine months from now**.

In software, this is called the **Cone of Uncertainty**—the further out a project sits, the wider the range of surprises (changing customer needs, vendor delays, hidden legacy code). A **Multi-Horizon Roadmap** matches your level of promise to what you can actually know today using three clean buckets: **Now**, **Next**, and **Later**.

```mermaid
flowchart LR
    NOW["NOW: 0-3 Months (Committed) - Staffed, scoped, dependencies cleared"]
    NEXT["NEXT: 3-9 Months (Planned) - Rough sizing, architecture prep underway"]
    LATER["LATER: 9-24 Months (Directional) - Strategic bets, adapts as we learn"]
    NOW --> NEXT --> LATER
```

| Horizon | Time Window | Commitment Level | What Belongs Here | How Dates Are Communicated |
|---|---|---|---|---|
| **Now** | 0–3 months | **Committed** (high confidence) | Fully staffed work with cleared dependencies and clear finish lines | Specific month or target sprint window |
| **Next** | 3–9 months | **Planned** (medium confidence) | Top upcoming bets undergoing technical discovery and early prep | Quarter range (e.g., "Late Q2 / Q3") |
| **Later** | 9–24 months | **Directional** (low confidence) | Big strategic ambitions tied to the 5-page strategy; still flexible | Theme & sequence only—never exact dates |

This simple shift cures two painful habits at once. Product and Sales still see *where* the company is headed over the next two years, while engineers stop getting punished for missing imaginary dates invented 18 months too early.

---

## Sequencing Hidden Dependencies & Building Architecture Runway

Even a great Now / Next / Later roadmap collapses if you schedule a shiny customer feature before its invisible plumbing is ready. Think of building a house: you cannot hang kitchen cabinets before pouring the concrete foundation and pulling electrical wires through the walls.

In technology strategy, that advance foundation is called **Architecture Runway**—the shared technical groundwork (APIs, clean data pipelines, identity systems, scalable databases) built *one horizon ahead* of the product features that need it.

Picture a busy airport. You do not wait for a brand-new jumbo jet to circle overhead running low on fuel before you start pouring asphalt for a longer runway. You pave the runway **now** so the jumbo jet lands smoothly **next quarter**.

```mermaid
flowchart LR
    subgraph Now["NOW (0-3 Months)"]
        R1["Runway: Real-Time Ledger Service"]
        R2["Runway: Unified Auth & KYC API"]
    end
    subgraph Next["NEXT (3-9 Months)"]
        F1["Product: Instant Driver Payouts"]
        F2["Product: Self-Serve Fleet Onboarding"]
    end
    subgraph Later["LATER (9-24 Months)"]
        E1["Expansion: Fuel Card & Credit Line"]
    end
    R1 --> F1
    R2 --> F1
    R2 --> F2
    F1 --> E1
```

To keep your runway healthy without turning into a science-fair engineering team that never ships customer value, follow three plain rules:

1. **Trace every Next feature backward:** Ask *"What shared data, API, security, or scale limit will slap us in the face when we start this in 4 months?"* Pull that exact foundation into **Now**.
2. **Reserve a steady 15–25% runway slice:** Just like setting aside a fixed slice of your paycheck for car maintenance, dedicate roughly one-fifth of every quarter's capacity to runway so you never hit a sudden full-stop rewrite.
3. **Tie every runway item to a named future bet:** Never pave a runway to nowhere. If a proposed platform project cannot name the exact **Next** or **Later** business goal it unlocks, cut it.

---

## Easy way to remember this

- **Weather-forecast your roadmap:** Exact commitments for **Now** (0–3m), rough quarters for **Next** (3–9m), direction only for **Later** (9–24m).
- **Pour the concrete before hanging cabinets:** Map hidden dependencies backward so prerequisites finish one horizon early.
- **Pave the Architecture Runway early:** Dedicate 15–25% of every quarter to shared foundations that unlock upcoming product launches.
- **No runways to nowhere:** Every technical foundation item must link directly to a real future customer or business bet.

---

## Hands-On Labs

### Lab A — Dependency Sequencer & Horizon Validator

This script checks a multi-horizon roadmap for two fatal planning bugs: **circular dependencies** (A waits on B, B waits on A) and **Cart-Before-Horse errors** (scheduling a customer feature in `NOW` while its Architecture Runway prerequisite is still stuck in `NEXT` or `LATER`), then outputs a valid execution order.

```python
# Lab A: Roadmap dependency sequencer and Architecture Runway validator
from collections import deque
from dataclasses import dataclass

HORIZON_ORDER = {"NOW": 1, "NEXT": 2, "LATER": 3}


@dataclass
class RoadmapItem:
    id: str
    title: str
    horizon: str               # NOW, NEXT, LATER
    kind: str                  # RUNWAY or PRODUCT
    depends_on: list[str]


def validate_and_sequence(items: list[RoadmapItem]) -> tuple[list[str], list[str]]:
    """Return (valid_execution_order, horizon_warnings)."""
    by_id = {item.id: item for item in items}
    warnings: list[str] = []

    # 1. Check for Cart-Before-Horse horizon ordering
    for item in items:
        for dep_id in item.depends_on:
            dep = by_id[dep_id]
            if HORIZON_ORDER[dep.horizon] > HORIZON_ORDER[item.horizon]:
                warnings.append(
                    f"Cart-Before-Horse: '{item.title}' ({item.horizon}) "
                    f"depends on '{dep.title}' ({dep.horizon})"
                )

    # 2. Kahn's topological sort to find valid sequence & detect cycles
    indegree = {item.id: len(item.depends_on) for item in items}
    dependents: dict[str, list[str]] = {item.id: [] for item in items}
    for item in items:
        for dep_id in item.depends_on:
            dependents[dep_id].append(item.id)

    ready = deque(sorted(i for i, deg in indegree.items() if deg == 0))
    order: list[str] = []
    while ready:
        current = ready.popleft()
        order.append(current)
        for nxt in sorted(dependents[current]):
            indegree[nxt] -= 1
            if indegree[nxt] == 0:
                ready.append(nxt)

    if len(order) != len(items):
        warnings.append("Cycle detected: roadmap contains circular dependencies.")
    return order, warnings


if __name__ == "__main__":
    broken_plan = [
        RoadmapItem("payouts", "Instant Driver Payouts", "NOW", "PRODUCT", ["ledger"]),
        RoadmapItem("ledger", "Real-Time Ledger Service", "NEXT", "RUNWAY", []),
    ]
    _, broken_warnings = validate_and_sequence(broken_plan)
    print("Broken Plan Warnings:", broken_warnings)

    fixed_plan = [
        RoadmapItem("ledger", "Real-Time Ledger Service", "NOW", "RUNWAY", []),
        RoadmapItem("auth", "Unified Auth & KYC API", "NOW", "RUNWAY", []),
        RoadmapItem("payouts", "Instant Driver Payouts", "NEXT", "PRODUCT", ["ledger", "auth"]),
        RoadmapItem("onboard", "Self-Serve Fleet Onboarding", "NEXT", "PRODUCT", ["auth"]),
        RoadmapItem("credit", "Fuel Card & Credit Line", "LATER", "PRODUCT", ["payouts"]),
    ]
    seq, fixed_warnings = validate_and_sequence(fixed_plan)
    print("Fixed Plan Sequence :", seq)
    print("Fixed Plan Warnings :", fixed_warnings)

    assert len(broken_warnings) == 1 and "Cart-Before-Horse" in broken_warnings[0]
    assert len(fixed_warnings) == 0
    assert seq.index("ledger") < seq.index("payouts") < seq.index("credit")
    print("Lab A: PASS")
```

**What just happened:** The validator immediately caught FleetFlow's mistake—putting `Instant Driver Payouts` in `NOW` while its `Real-Time Ledger Service` runway sat in `NEXT`. Once the runway moved ahead of the product launch, the sequencer produced a clean, dependency-safe execution order.

**Three quick practice ideas:**
1. Add a deliberate cycle (`A -> B -> A`) and confirm the script flags `"Cycle detected"`.
2. Add a check that warns if any `RUNWAY` item has zero downstream `PRODUCT` items depending on it ("runway to nowhere").
3. Extend `validate_and_sequence` to print a warning when a `NOW` item depends on another `NOW` item (tight same-quarter handoff risk).

---

### Lab B — Architecture Runway Capacity Simulator (0% vs. 20% Reserve)

This script simulates 6 quarters of feature delivery comparing a team that spends **0%** on Architecture Runway (chasing short-term launches until congestion stalls them) against a team that protects a steady **20%** runway reserve.

```python
# Lab B: Simulate 6 quarters of delivery with 0% vs. 20% Architecture Runway reserve
def simulate_delivery(runway_share: float, quarters: int = 6) -> tuple[float, list[float]]:
    """Return (total_features_shipped, quarterly_outputs)."""
    base_capacity = 100.0
    runway_health = 1.0          # 1.0 = smooth pavement; drops when neglected
    outputs: list[float] = []

    for _ in range(quarters):
        # Product output depends on remaining capacity AND pavement smoothness
        product_effort = base_capacity * (1.0 - runway_share)
        shipped = round(product_effort * runway_health, 1)
        outputs.append(shipped)

        # Neglecting runway degrades health fast; steady 20% investment grows/keeps it strong
        if runway_share < 0.15:
            runway_health = max(0.35, runway_health - 0.18)
        else:
            runway_health = min(1.15, runway_health + 0.04)

    return round(sum(outputs), 1), outputs


if __name__ == "__main__":
    total_zero, q_zero = simulate_delivery(runway_share=0.0, quarters=6)
    total_steady, q_steady = simulate_delivery(runway_share=0.20, quarters=6)

    print(f"0% Runway Reserve  -> Quarterly: {q_zero} | 6Q Total: {total_zero}")
    print(f"20% Runway Reserve -> Quarterly: {q_steady} | 6Q Total: {total_steady}")

    assert q_zero[0] > q_steady[0]     # Skipping runway looks faster in Q1...
    assert total_steady > total_zero   # ...but steady runway wins decisively over 6 quarters!
    assert q_steady[-1] > q_zero[-1] * 2
    print("Lab B: PASS")
```

**What just happened:** Skipping Architecture Runway won the Q1 sprint (`100.0` vs. `80.0`), which is why impatient teams fall into the trap. By Q6, however, the neglected team slowed to a crawl (`35.0`), while the disciplined 20%-runway team accelerated (`92.0`) and shipped dramatically more total value (`523.2` vs. `362.0`).

**Three quick practice ideas:**
1. Test `runway_share = 0.50` to see the opposite extreme ("over-engineering"—paving gold-plated runways while shipping too few customer features).
2. Add a sudden Q4 "Black Friday Traffic Spike" event that penalizes any team whose `runway_health < 0.70`.
3. Find the exact quarter where cumulative features shipped by the 20% team overtake the 0% team.

---

## Plain-English Review & Interview Q&A

**Q1. Our CEO insists on exact launch dates for the next 12 months. How do I introduce Now / Next / Later without sounding evasive?**  
Give exact dates for **Now** (the next 90 days) so the CEO sees strong accountability, and explain that **Next** and **Later** use ranges so you do not burn credibility promising guesses before discovery is done. Offer to tighten Next dates every quarter as work moves into Now.

**Q2. In plain English, what is Architecture Runway?**  
It is the technical foundation—shared APIs, clean data models, security controls, or database scale—built one step ahead of customer features so product teams can launch smoothly without hitting brick walls.

**Q3. How do I stop engineers from abusing "Architecture Runway" to build cool tech nobody needs?**  
Enforce the **"No Runways to Nowhere"** rule: every runway card on the roadmap must name the exact **Next** or **Later** business initiative it unlocks, and explain what breaks if you skip it.

**Q4. How much of our engineering time should go to Architecture Runway?**  
For most healthy product companies, **15% to 25%** of capacity is the sweet spot. Under 10% usually leads to compounding slowdowns; over 40% (unless rescuing a burning outage crisis) starves customer growth.

**Q5. How often should a Now / Next / Later roadmap be updated?**  
Review it lightly every month and formally roll it forward every quarter: finished **Now** items move off, top **Next** items graduate into **Now** with firm scopes, and new learnings reshape **Later**.

---

## 30-second chapter cheat sheet

- **Match promises to certainty:** Use **Now** (0–3m committed), **Next** (3–9m planned), and **Later** (9–24m directional) instead of brittle 2-year Gantt charts.
- **Map dependencies backward:** Spot hidden database, API, or compliance blockers months before product squads collide with them.
- **Protect 15–25% for Architecture Runway:** Steady pavement maintenance beats sudden emergency rewrites every time.
- **Link every foundation to business value:** Cut any platform work that cannot point to a real upcoming customer bet.
- **Roll forward every quarter:** Keep the roadmap alive as a rolling window, never a frozen poster from January.

---

**Next chapter — Defending Strategy to the CEO, CFO, and Board.**  
Now that you have a clear 5-page strategy and a realistic multi-horizon roadmap, let's walk into the boardroom—and learn how to translate technical investments into the four words executives actually fund.

---

## Technical References

1. Janna Bastow (ProdPad), *Why the Now-Next-Later Roadmap Works* — https://www.prodpad.com/blog/invented-now-next-later-product-roadmap/
2. Scaled Agile Framework (SAFe), *Architectural Runway* — https://scaledagileframework.com/architectural-runway/
3. Martin Fowler, *Design Stamina Hypothesis* — https://martinfowler.com/bliki/DesignStaminaHypothesis.html
4. Steve McConnell, *The Cone of Uncertainty* (Construx) — https://www.construx.com/resources/the-cone-of-uncertainty/
5. Silicon Valley Product Group (Marty Cagan), *The Alternative to Roadmaps* — https://www.svpg.com/the-alternative-to-roadmaps/
