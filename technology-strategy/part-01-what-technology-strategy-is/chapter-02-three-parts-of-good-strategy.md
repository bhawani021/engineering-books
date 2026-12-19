# Chapter 2 — The 3 Parts of Every Good Strategy

*Technology Strategy: From Zero to Expert · Part 1 — Start Here: What Technology Strategy Is (and Is Not)*  
**Bhawani Shanker**

> **Where we are:** Step 2 of 24 · Part 1 (Start Here) · Previously: What technology strategy is (and is not) · Now: Breaking down the 3 parts of every good strategy · Next: Matching tech strategy to how the business wins  
> **One-sentence big idea:** Every strong technology strategy has the exact same three-part backbone—an honest **Diagnosis**, a clear **Guiding Policy**, and **Coherent Actions** that reinforce one another.

---

## The doctor who prescribed surgery before checking the fever

Imagine walking into a clinic with a sharp pain in your knee. Before asking a single question or taking an X-ray, the doctor smiles and says: *"Our clinic's strategy is world-class wellness! Let's schedule shoulder surgery, buy you running shoes, and start a smoothie plan."*

You would run out the door immediately. Yet companies do this exact thing with multi-million-dollar technology budgets every week. A vendor demos a shiny AI platform, an executive gets excited, and suddenly three teams are installing tools for a problem nobody actually named.

Strategy professor Richard Rumelt spent decades studying why some organizations crush tough challenges while others burn billions going in circles. His answer was refreshingly simple: real strategy is not a complicated 20-box corporate chart. It always has **three plain parts**, which he called the **Strategy Kernel**.

---

## Meet the Strategy Kernel: D-G-A

Think of the Strategy Kernel as a three-step chain: **D**iagnosis → **G**uiding Policy → Coherent **A**ctions. If you remove even one link, the chain snaps.

```mermaid
flowchart LR
    D["1. Honest Diagnosis (What is actually broken or blocking us?)"] --> G["2. Guiding Policy (Our chosen approach and boundaries)"]
    G --> A["3. Coherent Actions (Steps that reinforce each other)"]
```

### Part 1: Honest Diagnosis (Name the real bottleneck)

A **diagnosis** is a blunt, plain-English explanation of what is actually going on right now. It cuts through ten noisy symptoms to pinpoint the one or two root obstacles holding the company back.

**Everyday analogy:** A car mechanic saying, *"Your car won't start because the alternator is dead and draining the battery,"* instead of writing *"The vehicle lacks mobility excellence."*

In technology, a real diagnosis sounds like:
- *"Our checkout code and inventory database are tangled into one 12-year-old system, so even a small shipping-fee tweak takes 6 weeks and breaks 1 in 4 releases."*

Notice there is zero blame and zero buzzwords—just uncomfortable truth backed by evidence.

### Part 2: Guiding Policy (Pick the rulebook for overcoming it)

A **guiding policy** is the overall approach you choose to beat the problem you just diagnosed. It acts like guardrails on a highway: it tells teams which lane to drive in *and* which exits to skip, without micromanaging every turn of the steering wheel.

**Everyday analogy:** The mechanic's approach: *"Stop replacing batteries every month. Rebuild the charging circuit using standard factory parts, and pause all cosmetic paint work until the engine runs reliably."*

In technology, a real guiding policy sounds like:
- *"Peel checkout out of the old system step by step using stable APIs. Freeze all non-essential storefront features for 2 quarters, and buy a standard tax-calculation service instead of maintaining our own."*

### Part 3: Coherent Actions (Make your moves push in the same direction)

**Coherent actions** are concrete projects, hiring choices, and budget rules that *amplify each other* instead of fighting each other. Coherence is the magic word here: every move makes the next move easier.

**Everyday analogy:** If your guiding policy is to train for a 10K run, coherent actions are buying supportive shoes, sleeping 8 hours, and jogging 4 mornings a week. Signing up for a midnight pizza-eating contest would fight your policy—that is *incoherent*.

| Kernel Part | Plain-English Question | Weak Example (Fails) | Strong Tech Example (Works) |
| :--- | :--- | :--- | :--- |
| **1. Diagnosis** | "What is really blocking us?" | "We need to modernize our IT" | "Manual database releases take 4 days and cause 60% of outages" |
| **2. Guiding Policy** | "What is our chosen approach?" | "Be agile, innovative, and reliable" | "Automate deployments first; pause new integrations until releases take under 1 hour" |
| **3. Coherent Actions** | "What matching steps will we take?" | "Hire 5 AI engineers while cutting QA budget" | "Fund 1 dedicated platform squad, add automated rollback tests, tie bonus goals to release safety" |

---

## How to spot "Bad Strategy" in 60 seconds

Richard Rumelt pointed out something eye-opening: **bad strategy is not just weak good strategy.** It is an active, recognizable disease with four classic warning signs. Learn these four red flags and you will spot bad tech decks on page one.

```mermaid
flowchart TD
    BS["Bad Technology Strategy"] --> F1["1. Fluff (Fancy buzzwords hiding empty thinking)"]
    BS --> F2["2. Skipping the Challenge (Never naming the real pain)"]
    BS --> F3["3. Mistaking Goals for Strategy (Only stating targets)"]
    BS --> F4["4. Fighting Actions (Teams pulling in opposite directions)"]
```

### Red Flag 1: Fluff (Big words, zero meaning)
Fluff uses complicated words—*"synergistic hyper-scale cognitive paradigm"*—to sound smart while avoiding concrete decisions. If you cannot explain a sentence to a smart 14-year-old, it is fluff.

### Red Flag 2: Failure to face the challenge
When leaders are scared to admit the database is crumbling or customer churn is climbing, the document reads like a cheerleading speech. You cannot fix a leak you refuse to point at.

### Red Flag 3: Mistaking goals for strategy
*"Grow revenue 30% and reach 99.99% uptime"* is a **goal** (a scoreboard target), not a strategy. A basketball coach yelling *"Score more points than the other team!"* has not given the players a game plan.

### Red Flag 4: Bad or fighting objectives (Incoherence)
Imagine an engineering leader who tells Team A *"Cut cloud costs by 40% this quarter"* while telling Team B *"Launch in 6 new countries this quarter."* Team A shuts down test environments to save money, which slows Team B to a crawl. Both teams work hard, yet they cancel each other out.

| Red Flag | How It Sounds in a Meeting | Quick Plain-English Fix |
| :--- | :--- | :--- |
| **Fluff** | "Leverage next-gen composable ecosystems" | Rewrite using 5th-grade verbs: *build, buy, pause, speed up, cut* |
| **Hidden challenge** | "Everything is great; let's go to the next level!" | Name the #1 ugly bottleneck hurting customers or engineers today |
| **Goal as strategy** | "Our strategy is to reduce latency by 50%" | Explain *how* you will cut latency and what trade-off pays for it |
| **Fighting actions** | "Cut spend AND build 3 brand-new platforms at once" | Check every action against the Guiding Policy and delete conflicts |

---

## Putting D-G-A together: A real mini-example

Suppose a small B2B logistics company called SwiftShip is losing customers because shipment tracking updates arrive 12 hours late. Look how clean a one-page D-G-A kernel is:

```mermaid
flowchart TD
    D["Diagnosis: Carriers email CSV spreadsheets overnight; staff re-types them by hand"] --> G["Guiding Policy: Replace overnight files with live carrier APIs for our top 5 carriers (85% of volume) and drop custom reporting"]
    G --> A1["Action 1: Build 1 shared carrier connector service"]
    G --> A2["Action 2: Renegotiate top-5 carrier contracts to require API access"]
    G --> A3["Action 3: Move 3 reporting engineers onto tracking for 2 quarters"]
```

Notice how all three actions reinforce one another: the contracts unlock the APIs, the moved engineers build the shared connector, and dropping custom reports frees up focus. Zero fluff. Crystal clear.

---

## Easy way to remember this

Remember **D-G-A** like a family doctor visit:
- **D**iagnosis = **D**efine the real illness honestly.
- **G**uiding Policy = **G**uardrails for the treatment plan.
- **A**ctions = **A**ligned daily habits that do not fight each other.

If any tech strategy skips the **D**, lacks guardrails in **G**, or lets **A** fight itself, send it back for a rewrite.

---

## Hands-on Lab A: The D-G-A Strategy Kernel Linter

This Python script checks draft strategy documents for the three required parts of the Strategy Kernel and flags classic "bad strategy" red flags like buzzword fluff or missing trade-offs.

```python
# Lab 2A: Audit a technology strategy draft using Rumelt's D-G-A Kernel
from dataclasses import dataclass

FLUFF_WORDS = {"synergistic", "paradigm", "hyper-scale", "world-class", "next-gen"}


@dataclass
class StrategyDraft:
    title: str
    diagnosis: str
    guiding_policy: str
    actions: list[str]
    has_conflict_between_actions: bool


def audit_strategy(draft: StrategyDraft) -> list[str]:
    """Return a list of problems found; an empty list means a solid kernel."""
    issues = []
    combined = f"{draft.diagnosis} {draft.guiding_policy} {' '.join(draft.actions)}".lower()

    found_fluff = sorted(w for w in FLUFF_WORDS if w in combined)
    if found_fluff:
        issues.append(f"Fluff detected: {', '.join(found_fluff)}")
    if len(draft.diagnosis.strip()) < 20:
        issues.append("Missing honest diagnosis of the real bottleneck")
    if not any(word in draft.guiding_policy.lower() for word in ("pause", "stop", "focus", "only", "buy")):
        issues.append("Guiding policy lacks clear boundaries or trade-offs")
    if len(draft.actions) < 2:
        issues.append("Too few concrete actions to execute the policy")
    if draft.has_conflict_between_actions:
        issues.append("Incoherent actions: teams are pulling in opposite directions")
    return issues


bad_draft = StrategyDraft(
    title="2026 Digital Excellence",
    diagnosis="Be better",
    guiding_policy="Deliver world-class synergistic next-gen platforms everywhere",
    actions=["Cut cloud spend 40%", "Launch 5 brand-new cloud regions simultaneously"],
    has_conflict_between_actions=True,
)

good_draft = StrategyDraft(
    title="SwiftShip Live Tracking Turnaround",
    diagnosis="Manual overnight carrier CSVs delay tracking by 12 hours and drive 40% of churn.",
    guiding_policy="Focus solely on live APIs for top 5 carriers; pause custom analytics for 2 quarters.",
    actions=[
        "Build one shared carrier API connector service",
        "Require live API feeds in top-5 carrier renewals",
        "Reassign 3 analytics engineers to tracking reliability",
    ],
    has_conflict_between_actions=False,
)

bad_issues = audit_strategy(bad_draft)
good_issues = audit_strategy(good_draft)

print(f"{bad_draft.title} -> {len(bad_issues)} issues: {bad_issues}")
print(f"{good_draft.title} -> {len(good_issues)} issues: {good_issues}")

assert len(bad_issues) == 4, "Bad draft should trigger fluff, diagnosis, policy, and conflict flags"
assert len(good_issues) == 0, "Good D-G-A draft should pass with zero issues"
print("Lab 2A: PASS")
```

### How to read the output
The weak draft fails four separate checks—even though it sounds impressive in a boardroom. The SwiftShip draft passes cleanly because it names the root pain, sets a real boundary, and aligns three reinforcing actions.

### 3 quick practice ideas
1. Add a check that flags `"Goal mistaken for strategy"` if `guiding_policy` contains `"grow revenue"` or `"99.99%"` without naming an approach.
2. Add 3 more corporate buzzwords you dislike to `FLUFF_WORDS` and test your own team's latest memo.
3. Score each draft from `0` to `100` (starting at `100` and subtracting `25` per issue) to rank multiple proposals.

---

## Hands-on Lab B: Measuring Coherent vs. Fighting Actions

Why do coherent actions beat larger budgets full of fighting initiatives? This script models how reinforcing actions multiply each other while conflicting actions cancel progress out.

```python
# Lab 2B: Simulate Coherent Actions (reinforcing) vs Incoherent Actions (fighting)
def simulate_execution(action_impacts: list[float], pairwise_synergy: float) -> float:
    """
    Compute total progress after pairwise interactions.
    Positive synergy means actions help each other; negative means they fight.
    """
    base_total = sum(action_impacts)
    n = len(action_impacts)
    # Number of unique action pairs that interact: n * (n - 1) / 2
    num_pairs = n * (n - 1) // 2
    interaction_effect = num_pairs * pairwise_synergy
    return round(base_total + interaction_effect, 1)


# Incoherent plan: big individual efforts (4 actions x 15 = 60), but teams block each other (-6 per pair)
incoherent_score = simulate_execution(action_impacts=[15.0, 15.0, 15.0, 15.0], pairwise_synergy=-6.0)

# Coherent plan: smaller focused budget (3 actions x 14 = 42), but each move helps the others (+7 per pair)
coherent_score = simulate_execution(action_impacts=[14.0, 14.0, 14.0], pairwise_synergy=7.0)

print(f"Incoherent Plan (bigger budget, fighting teams) -> Net progress: {incoherent_score}")
print(f"Coherent Plan   (focused budget, aligned teams) -> Net progress: {coherent_score}")

assert incoherent_score < 30.0, "Fighting actions should drag net progress way down"
assert coherent_score > 60.0, "Aligned actions should multiply past a bigger incoherent plan"
assert coherent_score > incoherent_score * 2, "Coherent plan should deliver more than 2x the net progress"
print("Lab 2B: PASS")
```

### How to read the output
The incoherent plan spent more raw effort (`60` vs. `42`), yet because its four teams worked against each other across six pairwise clashes, it ended at `24.0`. The smaller, coherent plan added positive reinforcement across every pair and finished at `63.0`—more than double the impact!

### 3 quick practice ideas
1. Test what happens when you add a 5th fighting action (`10` pairwise clashes!) to the incoherent plan.
2. Replace a single `pairwise_synergy` float with a dictionary of specific pairs (for example, `("hire_platform", "freeze_features"): +9.0`).
3. Print the exact break-even `pairwise_synergy` where both plans tie.

---

## 5 plain-English Q&As

**Q1: What if we have five different problems—can a diagnosis list all five?**  
Resist the urge to list five equal problems. A sharp diagnosis finds the *one or two root bottlenecks* causing the other symptoms, just like finding one cracked pipe causing three wet ceilings.

**Q2: How is a Guiding Policy different from strict micromanagement?**  
A guiding policy sets the fence around the playground—*"Buy commodity tools; build only customer-facing speed"*—and then trusts smart engineers to choose the exact libraries and code inside that fence.

**Q3: Why do smart executives still write bad strategy full of fluff?**  
Because facing hard trade-offs makes people uncomfortable. Saying *"we will do everything"* avoids arguments today and delays the pain until six months later when projects miss deadlines.

**Q4: Can one team inside a big company write a D-G-A strategy for itself?**  
Yes! Even a 6-person payments team can write a 1-page D-G-A strategy naming its biggest pain point, its guiding rule, and 3 coherent actions for the next two quarters.

**Q5: How do I test if our actions are truly coherent?**  
Put your top 5 projects on a whiteboard and draw arrows between them. If Project A makes Project B faster or cheaper, draw a green arrow. If Project A steals engineers or creates rework for Project B, draw a red arrow—and cut or reschedule one of them.

---

## 30-second chapter cheat sheet

- **Strategy Kernel (D-G-A):** Honest **D**iagnosis → clear **G**uiding Policy → **A**ligned Coherent Actions.
- **Honest Diagnosis** names the real bottleneck without sugarcoating or blame.
- **Guiding Policy** sets the chosen approach and guardrails (including what you skip).
- **Coherent Actions** make each other easier instead of fighting for the same resources.
- **4 signs of bad strategy:** Fluff, hiding the challenge, mistaking goals for strategy, and fighting actions.

**Next chapter — Matching Tech Strategy to How the Business Wins.**

---

## Technical References

1. [Richard Rumelt — Good Strategy Bad Strategy (Official Overview & Summary)](https://goodstrategybadstrategy.com/)
2. [McKinsey Quarterly — The Perils of Bad Strategy (Richard Rumelt)](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/the-perils-of-bad-strategy)
3. [Harvard Business Review — Good Strategy Is Simple, Not Easy](https://hbr.org/2011/07/the-perils-of-bad-strategy)
4. [Will Larson — Staff Engineer & Engineering Strategy Kernel Examples](https://lethain.com/good-eng-strategy-is-boring/)
5. [Thoughtworks — Linking Technical Strategy to Business Outcomes](https://www.thoughtworks.com/insights/topic/technology-strategy)
