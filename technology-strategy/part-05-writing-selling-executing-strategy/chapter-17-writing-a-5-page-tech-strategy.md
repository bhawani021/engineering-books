# Chapter 17 — Writing a Crisp 5-Page Technology Strategy Document

*Technology Strategy: From Zero to Expert · Part 5 — Writing, Selling, and Executing the Strategy*  
**Bhawani Shanker**

> **Where we are:** Step 17 of 24 · Part 5 (Writing & Execution) · Previously: Tech Economics, Org & Governance (Part 4) · Now: Writing a Crisp 5-Page Tech Strategy · Next: Multi-Horizon Roadmaps (Ch 18)  
> **One-sentence big idea:** Nobody reads an 80-slide strategy deck twice; a crisp 5-page plain-English memo forces sharp thinking, names what you will *not* do, and becomes the single document every team actually uses.

---

## The 84-Slide Masterpiece Nobody Opened

Maya joined ShopSwift, a growing online fashion retailer, as VP of Engineering. Excited to make a strong first impression, she spent six weeks building an 84-slide PowerPoint deck packed with glowing boxes, arrows, and big phrases like *"Accelerate Composable Cloud Synergy."*

At the leadership offsite, everyone nodded politely and clapped for ten seconds. Two weeks later, Maya walked down the hall and asked three engineering managers what the company's top two tech priorities were. She got three completely different answers—and discovered two teams were secretly building rival search bars.

The deck looked impressive on a projector, yet it changed nothing in daily work. Next quarter, Maya threw away the slides and wrote a plain-English **5-page strategy memo**. She opened the review meeting with 15 minutes of silent reading. Immediately, hidden disagreements jumped off the page, hard trade-offs got settled in one room, and every squad taped Page 2 and Page 3 above their desks.

---

## Why 80-Slide Decks Collect Dust (and 5-Page Memos Work)

Bullet points on slides are a great hiding place for fuzzy thinking. You can write *"Modernize Data Platform"* on Slide 37 and everyone in the room nods while picturing five totally different projects.

Think of the difference between a **movie trailer** and a **kitchen recipe**. A trailer flashes dramatic scenes to create excitement, while a recipe uses full sentences and exact measurements so any cook can actually make dinner. Strategy slides are trailers; a short written memo is a recipe.

```mermaid
flowchart LR
    subgraph Slides["80-Slide Strategy Deck"]
        S1["Vague Bullet Points"] --> S2["Polite Nodding in Meeting"]
        S2 --> S3["Hidden Disagreements Survive"]
        S3 --> S4["Deck Forgotten in Folder"]
    end
    subgraph Memo["5-Page Narrative Memo"]
        M1["Plain-English Sentences"] --> M2["15-Min Silent Group Read"]
        M2 --> M3["Hard Trade-offs Debated Live"]
        M3 --> M4["Teams Use It Every Week"]
    end
```

Inspired by Amazon's famous 6-page narrative memos, capping your tech strategy at **5 pages** (about 2,000–2,500 words) gives you two superpowers:

1. **You cannot fake clarity in full paragraphs.** If a trade-off makes no sense, you feel it the moment you try to explain it in plain English.
2. **Busy people will actually read it.** A CEO, CFO, and new engineer can read five clean pages in 15 minutes—and refer back to it all year.

---

## The Exact 5-Page Technology Strategy Template

Every strong technology strategy answers five simple questions, one page per question. If a section spills past its page, cut fluff until only the decisions remain.

```mermaid
flowchart TD
    P1["Page 1: Context & Honest Diagnosis (Where it hurts today)"]
    P2["Page 2: Guiding Policies & Explicit Non-Goals (Rules & No's)"]
    P3["Page 3: Top 3-5 Coherent Bets (Big moves that reinforce each other)"]
    P4["Page 4: Budget, Talent & Top Risks (Cost, people & danger zones)"]
    P5["Page 5: Scorecard & Review Cadence (How we measure & adapt)"]
    P1 --> P2 --> P3 --> P4 --> P5
    P5 -.->|"Quarterly Reality Check"| P1
```

| Page | Core Question Answered | What Must Be Inside | Classic Mistake to Avoid |
|---|---|---|---|
| **Page 1: Context & Diagnosis** | Where is the business going, and what tech bottlenecks block it? | 2–3 business goals + 3 honest tech problems backed by real numbers | Sugarcoating broken systems or listing 20 minor complaints |
| **Page 2: Guiding Policies & Non-Goals** | How will teams make daily trade-offs, and what are we saying **NO** to? | 4–5 "Pick X over Y" rules + a bold **Non-Goals** list | Writing motherhood slogans ("Be reliable!") with zero explicit No's |
| **Page 3: Top 3–5 Coherent Bets** | What few big moves will solve the diagnosis over 12–18 months? | 3–5 concrete bets, why they fit together, single named owner each | Cramming in 14 disconnected pet projects |
| **Page 4: Budget, Talent & Risks** | What money and skills do we need, and how could this fail? | Dollar estimate, hiring/upskilling plan, top 3 risks + mitigations | Asking for blank checks or pretending there are zero risks |
| **Page 5: Scorecard & Review Cadence** | How will we know if this is working every quarter? | 5–7 measurable targets + quarterly review owner and calendar | Measuring only "tasks shipped" instead of real business outcomes |

### Why Explicit **Non-Goals** Are the Most Valuable Paragraph

Most bad strategies fail not because the goals are bad, but because nobody ever agreed on what to **stop doing**. When everything is a priority, engineers juggle ten half-finished projects and ship none of them well.

A **Non-Goal** is a crystal-clear, temporary "No" written in ink—for example: *"We will NOT build a custom mobile checkout SDK or expand to multi-cloud this year; we will stay 100% on AWS and use Stripe's hosted checkout."* Think of it like packing a carry-on suitcase: deciding what stays home is the only way the zipper closes.

---

## Working Sample Outline: ShopSwift 12-Month Tech Strategy

Here is how Maya's real 5-page strategy looks when boiled down to its crisp skeleton:

- **Page 1 — Context & Diagnosis:** ShopSwift aims to grow from \$80M to \$120M in annual sales while entering two new countries. Today, three tech bottlenecks block us: (1) checkout crashes during flash sales (`98.9%` peak uptime, costing \$1.4M/year), (2) deploying a small change takes 9 days due to manual testing, and (3) product search misses 28% of misspelled queries.
- **Page 2 — Guiding Policies & Non-Goals:**
  - *Guiding Rules:* Buy mature SaaS over building plumbing; fix checkout reliability before adding new storefront themes; keep one shared product catalog API for web and mobile.
  - *Explicit Non-Goals (Next 12 Months):* No multi-cloud migration; no in-house warehouse robotics software; no custom loyalty app rewrite.
- **Page 3 — Top 3 Coherent Bets:**
  1. **Zero-Downtime Checkout (Owner: Priya):** Split checkout onto an isolated, auto-scaling service with automated load tests.
  2. **Same-Day Safe Releases (Owner: Carlos):** Automated test pipeline + feature flags so squads ship daily instead of every 9 days.
  3. **Smart Managed Search (Owner: Mei):** Replace homegrown SQL search with a managed search engine tuned on shopper click data.
- **Page 4 — Budget, Talent & Top Risks:** Incremental spend of \$950k (\$350k managed search & tooling, \$600k for 3 senior backend/SRE hires). *Top Risk:* Legacy database lockups during checkout migration -> *Mitigation:* Dual-write shadow traffic for 30 days before switching 100% of shoppers.
- **Page 5 — Scorecard & Review Cadence:** Peak checkout uptime `99.95%`, release lead time `< 1 day`, zero-result search rate `< 8%`, cloud cost per 1,000 orders down `15%`. Reviewed every 90 days by CTO, CPO, and CFO.

---

## Easy way to remember this

- **Write a recipe, not a trailer:** Five pages of plain English beat 80 slides of buzzwords every single time.
- **Read silently together:** Start strategy reviews with 15 minutes of silent reading so real debates replace polite clapping.
- **One page per job:** Diagnosis -> Rules & Non-Goals -> Top 3–5 Bets -> Money & Risks -> Scorecard.
- **Protect focus with Non-Goals:** If your strategy never says "No" to a tempting idea, it is a wish list, not a strategy.

---

## Hands-On Labs

### Lab A — 5-Page Strategy Document Linter

This script audits a structured 5-page strategy document for the five most common executive mistakes: buzzword fluff, missing diagnosis metrics, zero explicit non-goals, too many bets (>5), and missing scorecard targets.

```python
# Lab A: Automated linter for a crisp 5-page technology strategy document
from dataclasses import dataclass

BUZZWORDS = {"synergy", "world-class", "paradigm", "disruptive", "bleeding-edge"}


@dataclass
class StrategyDoc:
    title: str
    diagnosis_metrics: list[str]
    guiding_policies: list[str]
    non_goals: list[str]
    bets: list[tuple[str, str]]       # (bet_name, single_owner)
    risks_with_mitigations: list[str]
    scorecard_metrics: list[str]
    body_text: str


def lint_strategy(doc: StrategyDoc) -> list[str]:
    """Return a list of quality issues; an empty list means a crisp strategy."""
    issues: list[str] = []
    if len(doc.diagnosis_metrics) < 2:
        issues.append("Page 1: Add at least 2 hard numbers proving the bottlenecks.")
    if len(doc.guiding_policies) < 2:
        issues.append("Page 2: Add clear 'X over Y' guiding policies.")
    if len(doc.non_goals) < 2:
        issues.append("Page 2: Missing explicit Non-Goals (what you will NOT do).")
    if not (2 <= len(doc.bets) <= 5):
        issues.append(f"Page 3: Keep bets between 2 and 5 (found {len(doc.bets)}).")
    if any(not owner.strip() for _, owner in doc.bets):
        issues.append("Page 3: Every strategic bet needs a single named owner.")
    if len(doc.risks_with_mitigations) < 2:
        issues.append("Page 4: Name at least 2 real risks with mitigations.")
    if len(doc.scorecard_metrics) < 3:
        issues.append("Page 5: Include at least 3 measurable scorecard targets.")

    found_fluff = sorted(w for w in BUZZWORDS if w in doc.body_text.lower())
    if found_fluff:
        issues.append(f"Tone: Replace consulting buzzwords {found_fluff} with plain English.")
    return issues


if __name__ == "__main__":
    fluffy_deck = StrategyDoc(
        title="84-Slide Vision",
        diagnosis_metrics=[],
        guiding_policies=["Be innovative"],
        non_goals=[],
        bets=[(f"Project {i}", "") for i in range(1, 9)],
        risks_with_mitigations=[],
        scorecard_metrics=["Ship everything"],
        body_text="We will unlock world-class synergy through a disruptive paradigm.",
    )

    crisp_memo = StrategyDoc(
        title="ShopSwift 5-Page Tech Strategy",
        diagnosis_metrics=["Peak uptime 98.9%", "Release lead time 9 days", "28% zero-result searches"],
        guiding_policies=["Buy SaaS over custom plumbing", "Fix checkout before new themes"],
        non_goals=["No multi-cloud migration", "No custom warehouse robotics", "No loyalty rewrite"],
        bets=[
            ("Zero-Downtime Checkout", "Priya"),
            ("Same-Day Safe Releases", "Carlos"),
            ("Smart Managed Search", "Mei"),
        ],
        risks_with_mitigations=[
            "DB lockups -> 30-day dual-write shadow traffic",
            "Slow hiring -> contract SRE bridge for Q1",
        ],
        scorecard_metrics=["99.95% peak uptime", "Lead time < 1 day", "Zero-result search < 8%"],
        body_text="Fix checkout reliability first, speed up safe daily releases, and upgrade search.",
    )

    bad_issues = lint_strategy(fluffy_deck)
    good_issues = lint_strategy(crisp_memo)
    print(f"Fluffy Deck Issues ({len(bad_issues)}):")
    for msg in bad_issues:
        print(f"  - {msg}")
    print(f"Crisp Memo Issues ({len(good_issues)}): {good_issues}")

    assert len(bad_issues) == 8
    assert len(good_issues) == 0
    print("Lab A: PASS")
```

**What just happened:** The linter immediately caught all eight classic mistakes in the fluffy slide deck—missing metrics, zero Non-Goals, 8 ownerless pet projects, and buzzwords—while passing ShopSwift's crisp 5-page memo with zero warnings.

**Three quick practice ideas:**
1. Add a word-count check (`max_words = 2500`) that flags any memo drifting past five readable pages.
2. Check that every guiding policy contains a trade-off keyword like `"over"`, `"before"`, or `"instead of"` so slogans like `"Be fast"` get flagged.
3. Add a check verifying that each bet links back to at least one bottleneck listed on Page 1.

---

### Lab B — Non-Goal Focus & Engineering Capacity Checker

This script shows mathematically why skipping explicit **Non-Goals** destroys execution: trying to say "yes" to every request overloads teams to 150%+, whereas moving lower-priority ideas to the Non-Goals list brings load to a healthy 80–85%.

```python
# Lab B: Show how explicit Non-Goals rescue teams from chronic overcommitment
from dataclasses import dataclass


@dataclass
class Initiative:
    name: str
    squad_quarters: float
    impact_score: int      # 1-10 strategic impact on diagnosis bottlenecks


def plan_capacity(
    total_squad_quarters: float,
    ktlo_fraction: float,
    initiatives: list[Initiative],
    target_utilization: float = 0.85,
) -> tuple[list[str], list[str], float, float]:
    """Select highest-impact initiatives within safe capacity; move rest to Non-Goals."""
    available = total_squad_quarters * (1.0 - ktlo_fraction)
    raw_demand = sum(item.squad_quarters for item in initiatives)
    raw_load_pct = round((raw_demand / available) * 100, 1)

    safe_budget = available * target_utilization
    selected: list[str] = []
    non_goals: list[str] = []
    used = 0.0

    # Prioritize by impact per squad-quarter (highest bang for the buck first)
    ranked = sorted(
        initiatives,
        key=lambda x: (x.impact_score / x.squad_quarters, x.impact_score),
        reverse=True,
    )
    for item in ranked:
        if used + item.squad_quarters <= safe_budget:
            selected.append(item.name)
            used += item.squad_quarters
        else:
            non_goals.append(item.name)

    final_load_pct = round((used / available) * 100, 1)
    return selected, non_goals, raw_load_pct, final_load_pct


if __name__ == "__main__":
    # 6 squads x 4 quarters = 24 squad-quarters/yr; 25% goes to Keep-The-Lights-On (KTLO)
    backlog = [
        Initiative("Zero-Downtime Checkout", 4.5, 10),
        Initiative("Same-Day Safe Releases", 4.0, 9),
        Initiative("Smart Managed Search", 3.5, 8),
        Initiative("Multi-Cloud Migration", 6.0, 3),
        Initiative("Custom Loyalty App Rewrite", 5.0, 4),
        Initiative("In-House Warehouse Robotics", 5.5, 2),
    ]

    bets, non_goals, raw_pct, safe_pct = plan_capacity(24.0, 0.25, backlog)
    print(f"Without Non-Goals load : {raw_pct}% (guaranteed burnout & delays)")
    print(f"With Non-Goals load    : {safe_pct}% (healthy 15% shock absorber)")
    print(f"Committed Bets         : {bets}")
    print(f"Explicit Non-Goals     : {non_goals}")

    assert raw_pct > 150.0
    assert safe_pct <= 85.0
    assert len(bets) == 3 and "Multi-Cloud Migration" in non_goals
    print("Lab B: PASS")
```

**What just happened:** Saying "yes" to all six proposals pushed the teams to `158.3%` load—guaranteeing missed deadlines and burnout. Moving three lower-leverage items into explicit **Non-Goals** brought the team to a sustainable `66.7%` of post-KTLO capacity, leaving breathing room for surprise bugs and urgent customer asks.

**Three quick practice ideas:**
1. Raise `ktlo_fraction` from `0.25` to `0.45` (high tech debt!) and see how many strategic bets survive.
2. Add a `mandatory: bool` flag for legal or compliance projects that must be funded before ranking optional bets.
3. Print the exact "cost of saying yes" in squad-quarters if an executive tries to sneak `"Custom Loyalty App Rewrite"` back onto the list.

---

## Plain-English Review & Interview Q&A

**Q1. Why not just use PowerPoint slides if executives are used to slides?**  
Slides reward pretty charts and hide fuzzy thinking behind short bullet points. A 5-page written memo forces you to connect cause, trade-offs, and numbers in plain English—and you can always attach 2–3 simple visual diagrams right inside the document.

**Q2. What is the single most important page of the 5-page template?**  
Page 1 (Honest Diagnosis) and Page 2 (Guiding Policies & Explicit Non-Goals) carry the whole strategy. If everyone disagrees on what is broken—or refuses to say "No" to distracting projects—even the best Page 3 bets will collapse.

**Q3. How do I handle angry stakeholders whose pet project lands in the Non-Goals section?**  
Frame Non-Goals as *"Not right now, so our top 3 bets actually finish,"* not *"Your idea is dumb."* Show the capacity math (like Lab B) and invite them to point out which higher-impact bet they would cut to make room.

**Q4. Should engineers help write the strategy, or should the CTO write it alone in a quiet room?**  
One person (usually the CTO or VP of Engineering) should hold the pen so the document has one clear voice, *after* gathering messy truths from frontline engineers, product leaders, and customers. Committees write watered-down compromises; single authors write sharp choices.

**Q5. How often should we rewrite the 5-page strategy document?**  
Refresh it lightly every quarter (updating metrics and solved bottlenecks) and do a deeper rewrite once a year—or immediately if a huge market shock, acquisition, or competitor move changes the company's direction.

---

## 30-second chapter cheat sheet

- **Ditch the 80-slide deck:** Write a crisp **5-page plain-English memo** read silently for 15 minutes before debating.
- **Follow the 5-page blueprint:** (1) Context & Diagnosis, (2) Guiding Policies & **Non-Goals**, (3) Top 3–5 Coherent Bets, (4) Budget/Talent/Risks, (5) Scorecard & Review Cadence.
- **Say "No" in ink:** Explicit **Non-Goals** prevent 150% overcommitment and stop shadow projects.
- **One owner per bet:** Every strategic move needs a single named human accountable for the outcome.
- **Leave a buffer:** Never pack teams to 100% capacity; keep 15–20% slack for real-world surprises.

---

**Next chapter — Turning Strategy into a Multi-Horizon Roadmap.**  
You now have a sharp 5-page strategy everyone understands. Next, let's turn those big bets into a flexible **Now / Next / Later** roadmap that sequences hidden dependencies early and builds Architecture Runway before product launches.

---

## Technical References

1. Jeff Bezos, *2017 Amazon Letter to Shareholders (Six-Page Narratives & High Standards)* — https://www.aboutamazon.com/news/company-news/2017-letter-to-shareholders
2. Will Larson, *Writing an Engineering Strategy* (Irrational Exuberance) — https://lethain.com/eng-strategies/
3. Richard Rumelt, *The Perils of Bad Strategy* (McKinsey Quarterly) — https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/the-perils-of-bad-strategy
4. Silicon Valley Product Group (Marty Cagan), *Product Strategy Overview* — https://www.svpg.com/product-strategy-overview/
5. Thoughtworks, *How to Write a Technology Strategy That Actually Works* — https://www.thoughtworks.com/insights/articles/technology-strategy-overview
