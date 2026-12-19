# Chapter 23 — Practice 3 (Level 3) — Rescuing a Stalled 18-Month Transformation Program Mid-Flight

*Digital Transformation: From Zero to Expert · Part 6 — Step-by-Step Practice Scenarios*  
**Bhawani Shanker**

> **Where we are:** Step 23 of 24 · Part 6 (Practice Scenarios — Level 3 of 4) · Skills practiced: Outcome Metrics vs. Vanity Status, Portfolio Triage, Middle-Manager Engagement, Breaking Consultant Dependency, 90-Day Outcome Waves · Next: Leading a 3-Year Enterprise Digital Transformation (Ch 24)  
> **One-sentence big idea:** When a big transformation turns into green slides with zero frontline use, stop spending immediately—slice open the **"watermelon" metrics**, kill zombie workstreams, hand the keys back to internal staff, and ship visible 90-day wins.

---

## 1. The Situation (Plain Brief)

Meet **Northstar Distribution Group**, a national B2B industrial distributor with 4,500 employees, 28 regional warehouses, and \$1.1B in annual sales. Eighteen months ago, the executive team launched **"Project Phoenix,"** a \$36M digital transformation to modernize ordering, warehouse picking, and sales tools.

Today, **\$22M has already been spent**, and the board is furious. Every monthly steering committee deck glows with bright **green traffic lights** ("Milestone 14 delivered! Portal deployed!"). Yet when the CEO visits three warehouses unannounced, she discovers a shock:

- **11% frontline adoption:** Sales reps and warehouse leads quietly ignore the new portal and keep running orders on their old Excel sheets and phone calls.
- **Angry middle managers:** Regional branch managers were never asked for input, still carry their old quarterly sales quotas, and resent being forced into six hours of Phoenix status meetings every week.
- **Total consultant dependency:** **42 external consultants** burn **\$1.1M every month** writing custom code and slide decks, while only 8 internal staff touch the system.
- **14 scattered workstreams:** Nobody can name which two projects actually grow sales or cut delivery errors.

You are brought in as the **Turnaround Transformation Lead**. The board gives you **90 days** to stop the cash bleed, rebuild trust, and prove real frontline adoption—or they will pull the plug on the entire program.

---

## 2. What Is Broken Today (As-Is Diagnosis)

Most stalled transformations do not fail because the cloud or software is broken. They fail because of four predictable human and governance traps:

1. **Watermelon reporting:** Status decks are **green on the outside, bright red on the inside**. Teams celebrate *activity* ("Portal installed on servers") instead of *outcomes* ("Are customers and reps actually using it to place orders faster?").
2. **Peanut-butter funding (14 parallel workstreams):** Trying to fix CRM, ERP, HR, analytics, mobile apps, and AI chatbots all at once spreads attention paper-thin—so nothing finishes well.
3. **The "Frozen Middle":** Executives announce grand visions at town halls; consultants build tools in isolation; middle managers get squeezed in the middle with zero voice and conflicting KPIs. Naturally, they tell their teams: *"Just hit your real numbers—ignore Phoenix."*
4. **Rented brains instead of built muscles:** Paying 42 consultants to build and run the platform means every time Northstar wants a tiny button changed, they have to sign a \$150,000 change order.

```mermaid
flowchart TD
    Board["Board & CEO (Sees Bright Green Slides)"] ---|"Watermelon Wall"| PMO["14 Workstreams + 42 Consultants ($1.1M/mo)"]
    PMO -->|"No Input, Conflicting KPIs"| Mid["Angry Middle Managers (Frozen Middle)"]
    Mid -->|"Just use Excel"| Front["Frontline Reps & Warehouses (11% Adoption)"]
    Front -->|"Zero Real Business Impact"| Burn["$22M Spent -> Crisis at Month 18"]
```

You cannot rescue a stalled program by asking people to "try harder" or buying a better slide template. You need an honest reset.

---

## 3. Target Plan Across C-O-B-P (The Rescue Playbook)

To save Project Phoenix in 90 days, we strip away theater and focus ruthlessly across all four **C-O-B-P** pillars.

### C — Customer Experience (Go Listen to Real Buyers First)
- Spend Week 1 sitting beside **30 real B2B buyers, inside-sales reps, and warehouse supervisors** (no consultants allowed in the room).
- Discover the #1 pain hurting revenue today: B2B customers cannot see live order status or re-order common parts in one click, triggering 1,800 angry "Where is my shipment?" calls every week.
- Re-anchor the entire 90-day rescue around fixing **live order tracking** and **1-click re-ordering** first.

### O — Operations (Kill Zombie Workstreams & Switch to 90-Day Waves)
Run a blunt 5-day **Portfolio Triage** on all 14 workstreams using three buckets:
- **KILL (6 Zombie Workstreams):** Low-value vanity projects and sprawling 12-month custom builds with under 15% adoption (e.g., internal AI chatbot, custom HR badge portal). Stop them immediately and stop paying for them.
- **PAUSE (5 Nice-to-Haves):** Useful ideas that can wait cleanly for Quarter 3 once the core business trusts us again.
- **DOUBLE DOWN (3 High-Impact Wave-1 Wins):** Live order tracking, 1-click B2B re-order, and mobile warehouse barcode scan—all deliverable in **under 90 days**.

```mermaid
flowchart LR
    All["14 Scattered Workstreams ($1.1M/mo)"] --> Triage["5-Day Truth & Triage Audit"]
    Triage -->|"Kill 6 Zombies"| Save["Immediate Cash & Focus Freed"]
    Triage -->|"Pause 5 Later Items"| Park["Clean Backlog for Wave 2+"]
    Triage -->|"Double Down on Top 3"| Wave1["90-Day Outcome Wave (Live Tracking + 1-Click Reorder)"]
    Wave1 --> Proof["Verified Adoption Jump (11% -> 70%+)"]
```

### B — Business Model & Funding Discipline
- Replace activity milestones with **3 Hard Outcome KPIs** printed at the top of a single one-page board sheet:
  1. **Weekly Active Frontline Adoption (%)** — measured automatically from login & completed-order logs, never self-reported surveys.
  2. **"Where Is My Order?" Call Volume** — must drop by 35% in pilot regions.
  3. **Monthly Cash Burn & Cost-to-Serve** — cut consultant burn by 60%+ within 90 days.
- Introduce **Gated Wave Funding:** Future money only unlocks when Wave 1 hits its adoption target in real warehouses.

### P — People, Culture & Breaking Consultant Dependency
- **Launch the "No-Blame Truth Dashboard":** Publicly thank the first manager who turns a fake green status red with real frontline data. Psychological safety kills watermelon reporting in one week.
- **Unfreeze the Middle:** Invite 10 respected branch and warehouse managers into a **Turnaround Design Council**. Give them veto power over clunky UI screens, cancel useless status meetings, and update their quarterly bonus scorecard so 20% rewards verified team adoption.
- **60-Day Pair-and-Handover Exit Plan:** Stop renewing general consultant contracts. Require remaining consultants to pair 1-to-1 with internal engineers and product owners for 60 days—their final bonus is tied to internal staff independently running deployments and code reviews.

---

## 4. Step-by-Step 90-Day Turnaround Plan

```mermaid
flowchart LR
    D1["Days 1-15: Truth Audit, Freeze Spend & Board Reset"] --> D2["Days 16-45: Kill 6 Zombies, Pair Handover & Manager Council"]
    D2 --> D3["Days 46-90: Ship Wave-1 Wins to 3 Regions & Prove 70% Adoption"]
```

- **Days 1–15 (Stop the Bleeding & Tell the Truth):** Walk warehouses and talk to buyers. Slice open the green slides and deliver a 2-page blunt Truth Memo to the board. Freeze all new consultant extensions immediately.
- **Days 16–45 (Triage, Co-Design & Handover):** Kill the 6 zombie workstreams and pause 5 others. Stand up the Middle-Manager Design Council to strip 12 annoying clicks out of the order screen. Ramp internal engineers from 8 to 26 via 1-to-1 pairing as consultants roll off from 42 to 12.
- **Days 46–90 (Ship Visible Value & Win Back Trust):** Launch live order tracking and 1-click re-order across 3 pilot regions (750 reps & buyers). Publish weekly real usage telemetry showing adoption jumping from **11% to 71%** and monthly burn falling from **\$1.1M to \$0.4M**. Present hard proof to unlock Wave 2.

---

## Easy way to remember this

Remember **T-K-W-O** — the four-step rescue playbook for any stalled transformation:
- **T — Truth:** Slice open green **watermelon slides** using real usage logs and frontline visits.
- **K — Kill:** Ruthlessly shut down **zombie workstreams** so talent and cash concentrate on what matters.
- **W — Waves:** Stop multi-year big bangs; ship **2–3 visible wins inside 90 days**.
- **O — Own:** Roll off consultants via **Pair-and-Handover** and bring **middle managers** into the driver's seat.

---

## Hands-On Labs

Both labs below use only Python 3's standard library. Copy either script into a `.py` file and run it with `python3`.

### Lab 23A — Watermelon Metric Detector & 14-Workstream Triage Engine

This script audits all 14 in-flight workstreams inside Project Phoenix, catches every hidden **"watermelon"** (green status slide masking under 25% active usage), classifies each stream into `DOUBLE_DOWN`, `PAUSE`, or `KILL`, and calculates how much monthly cash burn Northstar immediately reclaims.

```python
"""Lab 23A: Detect Watermelon Metrics and Triage 14 Stalled Workstreams."""


def build_phoenix_portfolio():
    """Return Northstar's 14 in-flight workstreams at Month 18."""
    return [
        {"id": "W01", "name": "Live Order Tracking Portal", "reported": "GREEN", "adoption_pct": 18, "value": 10, "burn_k": 120, "quarters_left": 1},
        {"id": "W02", "name": "1-Click B2B Re-Order", "reported": "AMBER", "adoption_pct": 14, "value": 9, "burn_k": 110, "quarters_left": 1},
        {"id": "W03", "name": "Warehouse Mobile Barcode Scan", "reported": "GREEN", "adoption_pct": 22, "value": 9, "burn_k": 105, "quarters_left": 1},
        {"id": "W04", "name": "Automated Invoice Matching", "reported": "GREEN", "adoption_pct": 16, "value": 7, "burn_k": 85, "quarters_left": 2},
        {"id": "W05", "name": "Supplier Delivery Scorecard", "reported": "GREEN", "adoption_pct": 12, "value": 6, "burn_k": 70, "quarters_left": 2},
        {"id": "W06", "name": "Dynamic Freight Pricing", "reported": "AMBER", "adoption_pct": 10, "value": 7, "burn_k": 90, "quarters_left": 2},
        {"id": "W07", "name": "Self-Service Credit Limit Tool", "reported": "GREEN", "adoption_pct": 19, "value": 6, "burn_k": 65, "quarters_left": 2},
        {"id": "W08", "name": "Regional Demand Dashboard", "reported": "GREEN", "adoption_pct": 26, "value": 6, "burn_k": 60, "quarters_left": 2},
        {"id": "W09", "name": "Internal AI Policy Chatbot", "reported": "GREEN", "adoption_pct": 4, "value": 2, "burn_k": 80, "quarters_left": 3},
        {"id": "W10", "name": "Custom HR Badge App", "reported": "GREEN", "adoption_pct": 6, "value": 2, "burn_k": 55, "quarters_left": 2},
        {"id": "W11", "name": "Global ERP Rewrite Phase 2", "reported": "GREEN", "adoption_pct": 3, "value": 5, "burn_k": 140, "quarters_left": 5},
        {"id": "W12", "name": "Metaverse Trade-Show Booth", "reported": "GREEN", "adoption_pct": 1, "value": 1, "burn_k": 45, "quarters_left": 3},
        {"id": "W13", "name": "Legacy Report Mirroring", "reported": "GREEN", "adoption_pct": 9, "value": 3, "burn_k": 40, "quarters_left": 2},
        {"id": "W14", "name": "Executive Slide Automation", "reported": "GREEN", "adoption_pct": 8, "value": 2, "burn_k": 35, "quarters_left": 2},
    ]


def triage_portfolio(workstreams):
    """Flag watermelon projects and assign DOUBLE_DOWN, PAUSE, or KILL."""
    counts = {"DOUBLE_DOWN": 0, "PAUSE": 0, "KILL": 0}
    watermelons = []
    before_burn_k = 0
    after_burn_k = 0

    for w in workstreams:
        before_burn_k += w["burn_k"]
        is_watermelon = w["reported"] == "GREEN" and w["adoption_pct"] < 25
        if is_watermelon:
            watermelons.append(w["id"])

        if w["value"] >= 8 and w["quarters_left"] <= 1:
            action = "DOUBLE_DOWN"
            after_burn_k += w["burn_k"]
        elif w["value"] <= 4 or (w["adoption_pct"] < 15 and w["quarters_left"] >= 3):
            action = "KILL"
        else:
            action = "PAUSE"

        counts[action] += 1
        tag = " [WATERMELON]" if is_watermelon else ""
        print(
            f"{w['id']} | {w['name']:30s} | {action:11s} | "
            f"Burn=${w['burn_k']:3d}k/mo | Adopt={w['adoption_pct']:2d}%{tag}"
        )

    monthly_saved_k = before_burn_k - after_burn_k
    return {
        "watermelons": len(watermelons),
        "counts": counts,
        "before_burn_k": before_burn_k,
        "after_burn_k": after_burn_k,
        "monthly_saved_k": monthly_saved_k,
        "annualized_saved_m": round((monthly_saved_k * 12) / 1000.0, 2),
    }


def main():
    summary = triage_portfolio(build_phoenix_portfolio())
    print("\nTriage Summary:", summary)

    assert summary["watermelons"] == 11
    assert summary["counts"] == {"DOUBLE_DOWN": 3, "PAUSE": 5, "KILL": 6}
    assert summary["before_burn_k"] == 1100
    assert summary["after_burn_k"] == 335
    assert summary["annualized_saved_m"] >= 9.0
    print("Lab 23A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Out of 14 workstreams, **11 were hidden watermelons** hiding under green slides. Killing 6 zombies and pausing 5 nice-to-haves cuts monthly burn from **\$1.10M to \$335k**—freeing **\$9.18M/year** while focusing every engineer on the 3 winners that ship inside 90 days.

---

### Lab 23B — 90-Day Turnaround Adoption & Consultant-Exit Simulator

This script compares **"Stay the Course"** (keeping 42 consultants and hoping adoption improves) against the **90-Day Rescue Reset** (Pair-and-Handover consultant roll-off, middle-manager KPI alignment, and Wave-1 shipping)—verifying burn savings, internal ownership ratio, and real frontline adoption.

```python
"""Lab 23B: Compare Stay-the-Course vs. 90-Day Turnaround & Consultant Exit."""


def simulate_stay_the_course():
    """Keep 42 consultants, 14 streams, unchanged middle-manager KPIs for 90 days."""
    sprints = [
        {"sprint": "Days 1-30", "consultants": 42, "internal": 8, "burn_m": 1.10, "adoption_pct": 12.0},
        {"sprint": "Days 31-60", "consultants": 42, "internal": 8, "burn_m": 1.10, "adoption_pct": 13.0},
        {"sprint": "Days 61-90", "consultants": 42, "internal": 8, "burn_m": 1.10, "adoption_pct": 14.0},
    ]
    total_burn = round(sum(s["burn_m"] for s in sprints), 2)
    final = sprints[-1]
    internal_share = round((final["internal"] / (final["internal"] + final["consultants"])) * 100, 1)
    return {
        "total_90d_burn_m": total_burn,
        "day90_adoption_pct": final["adoption_pct"],
        "day90_internal_ownership_pct": internal_share,
    }


def simulate_90_day_rescue():
    """T-K-W-O rescue: triage zombies, pair-and-handover, manager council, Wave 1."""
    sprints = [
        {"sprint": "Days 1-30 (Truth & Kill)", "consultants": 28, "internal": 16, "burn_m": 0.80, "adoption_pct": 24.0},
        {"sprint": "Days 31-60 (Pair & Pilot)", "consultants": 12, "internal": 26, "burn_m": 0.55, "adoption_pct": 48.0},
        {"sprint": "Days 61-90 (Own & Scale)", "consultants": 4, "internal": 32, "burn_m": 0.40, "adoption_pct": 71.0},
    ]
    total_burn = round(sum(s["burn_m"] for s in sprints), 2)
    final = sprints[-1]
    internal_share = round((final["internal"] / (final["internal"] + final["consultants"])) * 100, 1)
    return {
        "total_90d_burn_m": total_burn,
        "day90_adoption_pct": final["adoption_pct"],
        "day90_internal_ownership_pct": internal_share,
    }


def main():
    stale = simulate_stay_the_course()
    rescue = simulate_90_day_rescue()
    cash_saved_90d = round(stale["total_90d_burn_m"] - rescue["total_90d_burn_m"], 2)

    print("Stay the Course (90d):", stale)
    print("90-Day Rescue   (90d):", rescue)
    print(f"Direct 90-Day Cash Saved: ${cash_saved_90d}M")

    assert stale["day90_adoption_pct"] < 20.0
    assert stale["day90_internal_ownership_pct"] < 20.0
    assert rescue["day90_adoption_pct"] >= 70.0
    assert rescue["day90_internal_ownership_pct"] >= 85.0
    assert cash_saved_90d >= 1.5
    print("Lab 23B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** In just 90 days, the T-K-W-O reset saves **\$1.55M** in immediate cash burn, shifts system ownership from **16.0% to 88.9% internal staff**, and rockets active frontline adoption from **11% to 71%**.

**3 Quick Practice Ideas:**
1. In Lab 23A, raise the `KILL` value cutoff from `value <= 4` to `value <= 5` and check how much additional monthly burn gets freed up.
2. In Lab 23B, add a `"day90_order_calls_reduced_pct"` metric tied linearly to adoption (e.g., `adoption_pct * 0.55`) to show customer-service workload dropping as self-service climbs.
3. Think of a struggling project you have seen at work: write down its three biggest "watermelon" vanity metrics and replace each one with a real behavioral outcome metric.

---

## 5 Realistic Board & Interview Questions

**Q1 (Board Member): "We already spent \$22M! If we kill 6 workstreams today, aren't we admitting we wasted millions of dollars?"**  
**A:** That \$22M is a **sunk cost**—we cannot get it back by throwing another \$14M after bad projects. Killing 6 zombie workstreams today stops the cash bleed immediately and concentrates every dollar left on the 3 capabilities that actually earn revenue back.

**Q2 (Consulting Partner): "If you cut our team from 42 to 4 in 60 days, the whole platform will crash!"**  
**A:** That is exactly why we use a structured **Pair-and-Handover** ramp instead of a cliff exit. For 60 days, your remaining senior engineers pair 1-to-1 with our internal hires, and your final milestone fee is paid only when our staff pass live deployment and incident drills on their own.

**Q3 (VP of Regional Sales): "My branch managers are already overworked. Why will they join your Design Council?"**  
**A:** Because our first act is canceling six hours of useless weekly status meetings and cutting 12 painful clicks out of the tool their teams hate. Plus, we align 20% of their quarterly bonus to verified adoption and give them real veto power before anything ships to their branches.

**Q4 (CEO): "How do I know the new dashboard won't turn into another watermelon in six months?"**  
**A:** Because we ban manually edited traffic-light slides. Every weekly metric pulls straight from live system logs—active orders placed, time to fulfill, and support calls avoided—and we publicly praise leaders who flag red problems early.

**Q5 (Interviewer): "What is the single most important thing to do in Week 1 of a transformation rescue?"**  
**A:** Leave headquarters and sit with frontline workers and customers. Within five days, you will see the gap between the steering deck and reality—and earn instant credibility by telling the plain truth without blaming frontline staff.

---

## 30-second chapter cheat sheet

- **Spot the illness:** Bright green steering decks paired with 11% active use = **watermelon reporting**.
- **Rescue hook (T-K-W-O):** **Truth** (real telemetry & field visits) → **Kill** (cut zombie workstreams) → **Waves** (deliver 2–3 visible wins in 90 days) → **Own** (internalize from consultants).
- **Unfreeze the middle:** Cancel useless meetings, invite middle managers to co-design, and align their KPIs to adoption.
- **Exit consultants safely:** Use a 60-day **Pair-and-Handover** plan tied to live internal-team readiness.
- **Fund outcomes, not activities:** Unlock the next tranche of money only when real users adopt Wave 1.

**Next chapter — Practice 4 (Capstone) — Leading a 3-Year Enterprise Digital Transformation.**

---

## Technical References

- McKinsey & Company: *Unlocking Success in Digital Transformations (Why 70% Stall and How to Beat the Odds)* — https://www.mckinsey.com/capabilities/people-and-organizational-performance/our-insights/unlocking-success-in-digital-transformations
- Harvard Business Review (John Kotter): *Leading Change: Why Transformation Efforts Fail* — https://hbr.org/1995/05/leading-change-why-transformation-efforts-fail-2
- BCG (Boston Consulting Group): *Flipping the Odds of Digital Transformation Success* — https://www.bcg.com/publications/2020/increasing-odds-of-success-in-digital-transformation
- Prosci: *ADKAR Model for Organizational Change Management* — https://www.prosci.com/methodology/adkar
- MIT Sloan Management Review: *Overcoming the Frozen Middle in Enterprise Change* — https://sloanreview.mit.edu/
