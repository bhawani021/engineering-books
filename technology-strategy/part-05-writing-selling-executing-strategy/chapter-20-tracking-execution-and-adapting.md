# Chapter 20 — Tracking Execution and Adapting Every Quarter

*Technology Strategy: From Zero to Expert · Part 5 — Writing, Selling, and Executing the Strategy*  
**Bhawani Shanker**

> **Where we are:** Step 20 of 24 · Part 5 (Writing & Execution) · Previously: Defending Strategy to the Board (Ch 19) · Now: Quarterly Execution, OKRs & Pivoting · Next: Practice 1 — Startup Tech Strategy (Ch 21)  
> **One-sentence big idea:** A strategy only stays alive when you review it every quarter using OKRs, watch early smoke alarms (leading indicators) instead of waiting for bad news in the rearview mirror, and use pre-agreed rules to know when to stay patient versus pivot.

---

## The Fire That Started Three Quarters Ago

PayNest, a fast-growing invoicing app, started the year with a bold strategic goal: *"Cut payment failures by 50% by December."* Every month, teams reported green status because they were busy shipping new code. Leadership only checked the headline annual failure rate in November—and gasped. Payment failures had actually **risen 18%**.

When they dug into the logs, the warning signs had been flashing since February. Automated test coverage had fallen from 82% to 54%, deploy times had doubled, and retry errors on two major banks had crept up every single week. Nobody had been watching the early gauges while there was still time to steer.

Writing a brilliant 5-page strategy and winning board approval gets you to the starting line. Winning the race happens in the quiet rhythm of **every 90 days**: measuring what really moves, spotting smoke before flames, and knowing when to adjust course.

---

## Running Quarterly Strategy Reviews with OKRs

A strategy document looks 12–24 months ahead. To keep teams anchored without drowning in daily micromanagement, run a focused **Quarterly Strategy Review (QSR)** every 90 days powered by **OKRs** (**Objectives and Key Results**).

- **Objective:** A short, plain-English destination you want to reach this quarter (e.g., *"Make checkout rock-solid during peak sales"*).
- **Key Results (KRs):** 2–4 hard numbers that prove you arrived (e.g., *"Cut payment failure rate from 2.4% to 1.2%"* and *"Keep P99 checkout response time under 400ms"*).

Beware the #1 OKR rookie mistake: writing a **to-do list** instead of an **outcome**. *"Launch Payment Engine v2"* is an output—you can launch it on time while failures get worse. Think of a diet: *"Buy running shoes and a blender"* is an output; *"Lower blood pressure by 10 points"* is the outcome.

```mermaid
flowchart LR
    S["5-Page Tech Strategy (12-18 Months)"] --> Q1["Set Quarterly OKRs (Outcomes, Not To-Do Lists)"]
    Q1 --> W["Watch Weekly Leading Indicators (Smoke Alarms)"]
    W --> R["90-Day Strategy Review (QSR)"]
    R -->|"Working"| P1["Persevere & Scale"]
    R -->|"Slow Execution"| P2["Tune Process or Scope"]
    R -->|"Assumption Broken"| P3["Pivot or Kill Bet"]
    P1 --> Q1
    P2 --> Q1
    P3 --> Q1
```

### How to Run a 2-Hour Quarterly Strategy Review (QSR)

A great QSR is calm, honest, and never turns into a status-slide marathon. Keep the room small—CTO, CPO, CFO, and bet owners—and run this exact 120-minute clock:

| Time Block | What Happens | Goal of This Step |
|---|---|---|
| **0–15 min** | Silent read of Page 5 Scorecard + OKR grades | Everyone sees the same honest facts without spin |
| **15–45 min** | Inspect yellow/red metrics & Leading Indicators | Spot hidden bottlenecks and early smoke alarms |
| **45–85 min** | Test pre-agreed Tripwires on every big bet | Decide calmly: Persevere, Tune, or Pivot/Kill |
| **85–120 min** | Lock next quarter's OKRs, Roadmap & Non-Goals | Leave with named owners and zero fuzzy handoffs |

---

## Leading Indicators vs. Lagging Indicators

If you only look at your rearview mirror while driving, you see the road with 100% accuracy—right before you hit the car in front of you. Good strategy scorecards pair two kinds of metrics:

- **Lagging Indicators (Rearview Mirror):** The final business result after the fact—annual churn, quarterly revenue, yearly uptime. They are accurate and hard to game, but **too slow** to fix a broken quarter.
- **Leading Indicators (Smoke Alarms):** Early signals that move weeks or months *before* the final result—weekly deploy frequency, automated test pass rate, checkout retry spikes, or pilot user activation. They are noisier, but they warn you **early enough to act**.

| Strategic Bet | Lagging Indicator (Too Late to Rescue Quarter) | Leading Indicator (Early Smoke Alarm) |
|---|---|---|
| **Reliable Checkout** | Annual SLA breaches & customer churn | Weekly error-budget burn rate & P99 latency |
| **Faster Delivery** | Yearly feature revenue shipped | Weekly deploy frequency & PR review wait time |
| **AI Search Upgrade** | Quarterly conversion revenue lift | Daily zero-result search rate & click-through on top 3 hits |
| **Cloud FinOps** | Year-end gross margin on CFO's P&L | Weekly cloud cost per 1,000 orders & idle server % |
| **Enterprise Security** | Passing annual SOC 2 audit | % of critical vulnerabilities patched within 7 days |

---

## Pivot vs. Persevere: Pre-Committed Tripwires

Every leader faces two opposite traps during execution:

1. **Stubborn Tunnel Vision (Sunk-Cost Fallacy):** Keeping a failing project alive for 18 months simply because *"we already spent \$800k on it!"*
2. **Strategy Whiplash:** Panicking and changing direction every four weeks before solid engineering work has time to pay off.

How do great CTOs avoid both traps? They write **Tripwires** (pre-agreed **Kill or Pivot Criteria**) *before* starting the bet—just like a pilot deciding the exact minimum fuel level to divert to a backup airport *before* takeoff, while emotions are calm.

```mermaid
flowchart TD
    C1{"Are our core business & tech assumptions still true?"}
    C1 -->|"No (Market or tech changed)"| KILL["PIVOT OR KILL BET (Reallocate teams cleanly)"]
    C1 -->|"Yes"| C2{"Are Leading Indicators trending up after 1-2 quarters?"}
    C2 -->|"Yes"| STAY["PERSEVERE (Stay patient & let gains compound)"]
    C2 -->|"No"| C3{"Is the team blocked by execution/resourcing?"}
    C3 -->|"Yes"| TUNE["TUNE EXECUTION (Fix scope, staffing, or bottlenecks)"]
    C3 -->|"No (Tried & still flat)"| KILL
```

When a tripwire fires during your Quarterly Strategy Review, killing or pivoting the bet is **not a personal failure**—it is the strategy system working exactly as designed, freeing your best engineers to move onto winning bets.

**Example of a crisp pre-committed tripwire:** *"If our AI Search upgrade does not cut zero-result searches below 12% by the end of Q2—despite clean traffic routing and tuning—we stop custom model work and switch to a proven commercial search plug-in in Q3."* Writing that sentence on Day 1 removes ego from the room on Day 180.

---

## Easy way to remember this

- **Outcomes beat checklists:** Write OKRs around real results (*"cut failures by half"*), never just *"shipped v2."*
- **Pair smoke alarms with rearview mirrors:** Track weekly **Leading Indicators** alongside quarterly **Lagging Indicators**.
- **Review every 90 days:** Keep your 5-page strategy alive with a calm, honest Quarterly Strategy Review.
- **Set tripwires while calm:** Decide your **Pivot vs. Persevere** rules *before* spending money so sunk costs never trap you.

---

## Hands-On Labs

### Lab A — Quarterly OKR & Silent-Decay Smoke Alarm

This script scores quarterly OKRs (`0.0` to `1.0`) and compares each **Lagging Indicator** against its **Leading Indicator** smoke alarms—catching "silent decay" where the headline metric still looks green today while early signals have already turned red.

```python
# Lab A: Quarterly OKR scorer with Leading vs. Lagging "Silent Decay" detector
from dataclasses import dataclass


@dataclass
class KeyResult:
    name: str
    lagging_score: float       # 0.0 to 1.0 (today's headline result)
    leading_trend: float       # -1.0 (worsening fast) to +1.0 (improving fast)


def assess_kr(kr: KeyResult) -> str:
    """Classify KR health and catch silent decay before lagging metrics crash."""
    if kr.lagging_score >= 0.70 and kr.leading_trend < -0.20:
        return "EARLY_WARNING: Headline looks green, but smoke alarms are red!"
    if kr.lagging_score >= 0.70 and kr.leading_trend >= 0.0:
        return "ON_TRACK: Strong results backed by healthy leading signals"
    if kr.lagging_score < 0.70 and kr.leading_trend >= 0.25:
        return "RECOVERING: Behind today, but leading signals show real momentum"
    return "AT_RISK: Both headline result and early signals are weak"


if __name__ == "__main__":
    q_review = [
        KeyResult("Payment Failure Rate < 1.2%", lagging_score=0.82, leading_trend=-0.45),
        KeyResult("Deploy Frequency >= Daily", lagging_score=0.88, leading_trend=0.30),
        KeyResult("Zero-Result Search < 8%", lagging_score=0.55, leading_trend=0.40),
        KeyResult("Cloud Cost / 1k Orders -15%", lagging_score=0.42, leading_trend=-0.15),
    ]

    statuses = {}
    for kr in q_review:
        status = assess_kr(kr)
        statuses[kr.name] = status
        print(f"{kr.name:30s} -> {status}")

    avg_okr = round(sum(k.lagging_score for k in q_review) / len(q_review), 2)
    print(f"Overall Quarterly OKR Score: {avg_okr} (Target sweet spot: 0.70-0.85)")

    assert statuses["Payment Failure Rate < 1.2%"].startswith("EARLY_WARNING")
    assert statuses["Deploy Frequency >= Daily"].startswith("ON_TRACK")
    assert statuses["Zero-Result Search < 8%"].startswith("RECOVERING")
    assert statuses["Cloud Cost / 1k Orders -15%"].startswith("AT_RISK")
    print("Lab A: PASS")
```

**What just happened:** If PayNest had only looked at the headline score (`0.82`), it would have celebrated payment reliability and walked straight into a Q4 outage. Pairing it with the negative leading trend (`-0.45`) triggered an `EARLY_WARNING` months early—while `RECOVERING` protected the search team from premature panic.

**Three quick practice ideas:**
1. Add a `weight` field to each Key Result so high-stakes bets count more toward the overall quarterly OKR score.
2. Flag `"SANDBAGGING_WARNING"` if every single KR scores `1.00` two quarters in a row (goals are too easy to stretch the team).
3. Track two consecutive quarters of `leading_trend` so a single noisy week does not trigger a false alarm.

---

### Lab B — Pre-Committed Tripwire (Pivot vs. Persevere) Decision Engine

This script applies pre-agreed tripwire rules to four active strategic bets—ignoring sunk costs completely—and recommends whether to **PERSEVERE**, **TUNE_EXECUTION**, or **PIVOT_OR_KILL**.

```python
# Lab B: Sunk-cost-free Pivot vs. Persevere engine using pre-committed tripwires
from dataclasses import dataclass


@dataclass
class StrategicBet:
    name: str
    sunk_cost_usd: float          # Ignored by rational forward-looking decisions!
    assumption_valid: bool        # Is the core market/tech hypothesis still true?
    leading_quarters_up: int      # Consecutive quarters with improving leading signals
    execution_blocked: bool       # Clear solvable bottleneck (e.g., missing 1 hire)?
    forward_roi_multiple: float   # Expected future return per future dollar spent


def decide_bet_action(bet: StrategicBet) -> str:
    """Apply pre-agreed tripwire rules; intentionally ignore sunk_cost_usd."""
    if not bet.assumption_valid or bet.forward_roi_multiple < 1.2:
        return "PIVOT_OR_KILL: Core assumption broken or weak forward return"
    if bet.leading_quarters_up >= 1:
        return "PERSEVERE: Leading signals improving; stay patient and compound"
    if bet.execution_blocked:
        return "TUNE_EXECUTION: Fix clear bottleneck and re-check next quarter"
    return "PIVOT_OR_KILL: Clean execution but leading signals stayed flat"


if __name__ == "__main__":
    bets = [
        StrategicBet("Managed Search Upgrade", 400_000, True, 2, False, 3.1),
        StrategicBet("Real-Time Driver Payouts", 650_000, True, 0, True, 2.4),
        StrategicBet("Custom Blockchain Loyalty", 900_000, False, 0, False, 0.4),
        StrategicBet("In-House Ad Server", 500_000, True, 0, False, 1.5),
    ]

    decisions = {}
    for b in bets:
        action = decide_bet_action(b)
        decisions[b.name] = action
        print(f"{b.name:28s} (sunk ${b.sunk_cost_usd:>7,.0f}) -> {action}")

    assert decisions["Managed Search Upgrade"].startswith("PERSEVERE")
    assert decisions["Real-Time Driver Payouts"].startswith("TUNE_EXECUTION")
    assert decisions["Custom Blockchain Loyalty"].startswith("PIVOT_OR_KILL")
    assert decisions["In-House Ad Server"].startswith("PIVOT_OR_KILL")
    print("Lab B: PASS")
```

**What just happened:** Even though `Custom Blockchain Loyalty` had `$900,000` already spent, the engine ignored sunk costs and cleanly recommended `PIVOT_OR_KILL`. Meanwhile, `Real-Time Driver Payouts` earned one more quarter via `TUNE_EXECUTION` because its core assumption and forward ROI stayed strong while a specific staffing bottleneck explained the slow start.

**Three quick practice ideas:**
1. Add a `quarters_in_tune_mode` counter so a bet cannot stay stuck in `"TUNE_EXECUTION"` forever (auto-escalate to `PIVOT_OR_KILL` after 2 quarters).
2. Calculate total future dollars saved by reallocating engineers away from all `PIVOT_OR_KILL` bets into the top `PERSEVERE` bet.
3. Add a `confidence_level` check that requires a small 4-week discovery spike before committing full funding to a pivoted idea.

---

## Plain-English Review & Interview Q&A

**Q1. What is the difference between a good OKR and a glorified to-do list?**  
A to-do list tracks whether you finished tasks (*"Build new onboarding screen"*). A good OKR tracks whether the task actually helped customers or the business (*"Raise first-week customer activation from 38% to 55%"*).

**Q2. If we score `0.75` on our quarterly OKRs, did we fail?**  
No—in healthy OKR systems, scoring `0.70` to `0.85` is actually the sweet spot! If teams hit `1.00` every quarter, the goals are too safe and you are leaving big breakthroughs on the table.

**Q3. Why not track only Leading Indicators if they are faster?**  
Leading indicators can be accidentally gamed (for example, deploying tiny empty commits just to raise "deploy frequency"). You need **Lagging Indicators** to keep everyone honest about true business impact, and **Leading Indicators** to steer week by week.

**Q4. How do I cancel a failing bet without embarrassing the engineering team who worked hard on it?**  
Celebrate the learning publicly! Thank the team for testing the hypothesis cleanly, share what the company discovered, and immediately move them onto a high-visibility winning bet. When killing bad bets is punished, teams hide bad news until disaster hits.

**Q5. How long should a Quarterly Strategy Review meeting take?**  
Two focused hours once every 90 days: 15 minutes of silent reading of the scorecard and updated 5-page strategy, 60 minutes debating red/yellow metrics and tripwires, and 45 minutes locking next quarter's OKRs and Non-Goals.

---

## 30-second chapter cheat sheet

- **Review every 90 days:** Run a crisp **Quarterly Strategy Review (QSR)** so your strategy never gathers dust.
- **Measure outcomes with OKRs:** Score real business and technical progress (`0.70–0.85` sweet spot), not busywork checklists.
- **Watch smoke alarms early:** Pair slow **Lagging Indicators** (rearview mirror) with weekly **Leading Indicators** (early warnings).
- **Pre-commit to tripwires:** Write Pivot/Kill criteria *before* launching a bet so sunk costs never hijack your judgment.
- **Reward honest pivots:** Celebrate teams who surface broken assumptions early and free up talent for winning bets.

---

**Next chapter — Practice 1 (Level 1) — Writing a First 12-Month Tech Strategy for a Fast-Growing Startup.**  
You have mastered the entire technology strategy toolkit—from diagnosing bottlenecks and making big bets to writing a 5-page memo, building roadmaps, winning the board, and steering every quarter. Now let's put everything into action with hands-on real-world practice!

---

## Technical References

1. Google re:Work, *Guide: Set Goals with OKRs* — https://rework.withgoogle.com/guides/set-goals-with-okrs/
2. What Matters (John Doerr), *OKRs 101: Objectives and Key Results Guide* — https://www.whatmatters.com/faqs/okr-meaning-definition-example
3. DORA (Google Cloud), *DORA's Software Delivery Metrics (Four Keys)* — https://dora.dev/guides/dora-metrics-four-keys/
4. Silicon Valley Product Group (Marty Cagan), *Empowering Teams with Outcomes Over Output* — https://www.svpg.com/product-vs-feature-teams/
5. Annie Duke, *How Kill Criteria Prevent Sunk-Cost Traps* (Summary & Talks) — https://www.annieduke.com/books/quit/
