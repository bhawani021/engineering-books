# Chapter 30 — Practice 2 (Level 2) — Modernizing a 20-Year Monolith Without Stopping Work

*Enterprise Architecture: From Zero to Expert · Part 8 — Step-by-Step Practice Scenarios*  
**Bhawani Shanker**

> **Where we are:** Step 30 of 34 · Part 8 (Practice Scenarios — Level 2 of 6) · Skills practiced: Ch 6, Ch 14, Ch 15, Ch 16, Ch 27 · Next: Merging Three Acquired Companies into One View (Ch 31)  
> **One-sentence big idea:** Never bet the company on a big-bang rewrite — carve out the **cleanest, highest-value slice first** behind a **Strangler Fig facade**, prove penny-exact accuracy with **shadow traffic**, and actually **delete the old code** when you finish.

---

## 1. The Situation (Plain Brief)

Meet **ShieldLine Insurance**, a mid-size auto and home insurer running a 20-year-old Java and Oracle core monolith called **PolicyCore**. PolicyCore powers quotes, policy updates, claims, and billing — and it has grown into a monster:

- **2.4 million lines of code** in one giant deployable bundle.
- **480 shared database tables** where almost every module reads and writes directly into other modules' tables.
- **Quarterly releases only:** Even a tiny pricing rule change takes **11 weeks** of regression testing before reaching customers.
- **Burned once already:** Three years ago, ShieldLine spent **\$18 million** trying to do a "Big-Bang Rewrite" from scratch. Product features froze for 14 months, requirements drifted, and the board canceled the project with zero code in production.

Now fast digital competitors are updating insurance quotes daily and stealing ShieldLine's market share. The CEO asks you: *"How do we modernize PolicyCore without freezing the business and without repeating our \$18M disaster?"*

---

## 2. What Is Broken Today (As-Is)

Let's inspect PolicyCore through the chapters we studied earlier:

1. **No clear domain walls (Ch 14):** Billing directly joins **42 database tables** belonging to Policy, Claims, and Accounting. You cannot change one column in Billing without breaking four other teams.
2. **Wrong modernization instinct (Ch 27):** Teams often try to pull out the *scariest* module first ("Let's fix Billing!") or split everything into 80 tiny microservices at once (Ch 15). Both paths end in gridlock.
3. **Business bottleneck hidden inside IT (Ch 6):** Using a **Business Capability Map**, we discover ShieldLine is not losing customers because of back-office billing — it is losing quotes because **Rating & Pricing** takes 11 weeks to update!
4. **No integration seam (Ch 16):** Web portals, broker APIs, and mobile apps call straight into PolicyCore's internal endpoints, so you cannot swap out any module safely behind the scenes.

```mermaid
flowchart TB
    Clients["Web Portal, Mobile App & Broker APIs"] --> Monolith["PolicyCore Monolith (2.4M LOC, Quarterly Releases)"]
    subgraph Inside["Tangled Modules Inside PolicyCore"]
        Rating["Rating & Pricing"]
        Policy["Policy Admin"]
        Claims["Claims Intake"]
        Billing["Billing & Ledger"]
    end
    Monolith --> Inside
    Rating --> DB[("Single Shared Oracle DB (480 Tangled Tables)")]
    Policy --> DB
    Claims --> DB
    Billing --> DB
```

---

## 3. Our Target Plan & Key ADR

Instead of a risky big-bang rewrite, we use the **Strangler Fig pattern (Ch 27)** — named after tropical fig vines that grow gently around an old tree until the new tree can stand on its own.

### ADR-030: Strangler Fig Modernization Starting with Rating & Pricing

- **Status:** Accepted
- **Context:** PolicyCore cannot afford another feature freeze or big-bang rewrite. We need a safe, repeatable pattern that delivers business value within 6 months while keeping live quotes accurate to the penny.
- **Decision:** Extract **Rating & Pricing** first behind a **Routing Facade** and **Anti-Corruption Layer (Ch 16)**, feed read-only reference tables via **Change Data Capture (CDC)**, prove accuracy with **Shadow Traffic**, ramp live traffic via reversible canary cutover, and **formally decommission** the old Rating module.
- **Consequences:** Quote rule updates drop from 11 weeks to 2 days within two quarters. Tangled Billing stays untouched inside PolicyCore until later waves, avoiding early ledger risk.

### Why Rating & Pricing First (and NOT Billing)?

When choosing your first Strangler slice, never pick the most painful mess first. Pick the **sweet spot**: **high business value + low database coupling**.

| Candidate Module | Business Value Today | Shared Tables Touched | First-Slice Verdict |
|---|---|---|---|
| **Rating & Pricing** | **Very High** (directly wins daily quotes) | **6 tables** (mostly read-only rates) | **Extract 1st (Best ROI & lowest risk)** |
| **Document Generation** | Medium (PDF policy letters) | **4 tables** (read-only) | Good 2nd slice (easy win) |
| **Claims Intake** | High (customer experience) | **14 tables** (moderate coupling) | Extract 3rd after pattern is proven |
| **Billing & Ledger** | Low urgency (stable back-office) | **42 tables** (heavy financial locks) | **Extract Last (or buy SaaS later)** |

### Target Strangler Fig Architecture

Look closely at the three safety parts in this diagram:
1. **Routing Facade (Ch 16):** Sits in front of PolicyCore so callers never know whether the old monolith or the new service answered their request.
2. **Anti-Corruption Layer / ACL (Ch 14 & Ch 16):** Translates ugly 20-year-old legacy codes (`POL_TYP_CD = 07`) into clean domain models (`auto_comprehensive`) so old mess never leaks into the new service.
3. **Shadow Compare + CDC:** The facade sends live quote requests to PolicyCore (returned to the customer) *and* silently copies the exact same request to the new Rating Service in the background to check penny-exact accuracy!

```mermaid
flowchart LR
    Clients["Portals & Broker APIs"] --> Facade["API Routing Facade (Ch 16)"]
    Facade -->|"Live Traffic (Starts 100%)"| Legacy["PolicyCore Monolith (Legacy Rating)"]
    Facade -.->|"Shadow Copy / Canary Split"| ACL["Anti-Corruption Layer (ACL)"]
    ACL --> NewSvc["New Rating & Pricing Service"]
    NewSvc --> NewDB[("Rating Dedicated DB")]
    Legacy --> OldDB[("Shared Oracle DB (480 Tables)")]
    OldDB -.->|"CDC Read-Only Rate Sync"| NewDB
    Facade -.->|"Compare Old vs New Quote"| Parity["Shadow Parity Checker (Penny-Exact Log)"]
```

---

## 4. Step-by-Step Rollout (9 Months, Zero Feature Freeze)

```mermaid
flowchart LR
    P1["Months 1-2: Place Facade (Zero Behavior Change)"] --> P2["Months 3-5: Build New Rating + ACL + Shadow Parity"]
    P2 --> P3["Months 6-7: Canary Cutover (5% -> 25% -> 100%)"]
    P3 --> P4["Months 8-9: Delete Old Rating Code & Lock Dead Tables"]
```

- **Phase 1 — Place the Facade (Months 1–2):** Put an API Routing Facade in front of PolicyCore's quote endpoints. Traffic still goes 100% to the old monolith. Business teams keep shipping normal work with zero disruption.
- **Phase 2 — Build & Shadow-Test (Months 3–5):** Build the new coarse-grained **Rating & Pricing Service (Ch 15)** behind an ACL, synced via CDC from Oracle reference tables. Turn on **100% shadow traffic** and compare every single quote against PolicyCore. Keep tuning until penny-exact match rate reaches **>= 99.99%** and p95 latency beats the monolith.
- **Phase 3 — Reversible Canary Cutover (Months 6–7):** Flip live traffic gradually: **5% -> 25% -> 50% -> 100%** using feature flags in the facade. If error rate or mismatch spikes, one click reverts 100% of traffic back to PolicyCore in under 30 seconds.
- **Phase 4 — Actually Delete the Old Code (Months 8–9):** This is the step 70% of companies skip — leaving them paying to run *both* systems forever (Ch 27). Wait 30 quiet days at 100% live traffic, mark old Rating tables read-only, delete the dead Rating module from PolicyCore, and throw a team celebration for **code removed**, not just code added!

### Big-Bang Rewrite vs. Strangler Fig: Side-by-Side Comparison

When executives ask why we are taking a gradual route instead of "just starting fresh," show them this plain comparison:

| Factor | Failed Big-Bang Rewrite (3 Years Ago) | Strangler Fig Slice-by-Slice (Our Plan) |
|---|---|---|
| **Time to first business win** | 18–24+ months (zero value until 100% done) | **6–7 months** (Rating & Pricing live fast) |
| **Feature freeze required?** | Yes — product stalled for 14 months | **No** — PolicyCore keeps shipping normally |
| **Rollback safety** | Terrifying all-or-nothing cutover weekend | **30-second flag revert** at the Routing Facade |
| **Risk if priorities shift** | Total write-off (\$18M lost) | You keep 100% of slices already delivered |
| **How old data stays synced** | Huge error-prone one-time ETL script | Steady **CDC stream** tested daily in production |

### The 5-Step "True Retirement" Checklist (So Old Code Actually Dies)

Many teams celebrate at 100% canary traffic and immediately walk away — leaving zombie code and double database costs behind. A Strangler slice is only marked **Done** when all five boxes are checked:

1. **30-day clean soak:** Zero rollbacks and zero critical parity tickets at 100% live traffic.
2. **Freeze legacy writes:** Revoke write permissions on the old Rating tables inside Oracle so no forgotten batch job secretly modifies them.
3. **Scream test (14 days):** Disable legacy Rating endpoints behind a toggle and monitor logs for any hidden caller that still tries to hit the old path.
4. **Delete code & shrink compute:** Remove the dead Rating module from PolicyCore's repository and reclaim its server capacity.
5. **Publish the scorecard:** Share the before/after win with leadership (quote release time **11 weeks -> 2 days**, zero outage) to earn trust and funding for Slice #2.

---

## Easy way to remember this

Remember the four-step bridge rule — **F-S-C-D**:
- **F — Facade first:** Put a traffic switch in front before touching the old code.
- **S — Shadow before switching:** Run the new lane silently beside the old lane until the numbers match to the penny.
- **C — Canary with rollback:** Move 5%, then 25%, then 100% of cars — always keeping a 30-second undo switch.
- **D — Delete the old lane:** A Strangler Fig is not finished until the old module is turned off and removed.

---

## Hands-On Labs

Both labs below use only Python 3's standard library. Copy either script into a `.py` file and run it with `python3`.

### Lab 30A — Finding the Safest First Strangler Slice by Table Coupling

This tool scores ShieldLine's five candidate modules using **business value**, **shared database tables**, and **inbound callers** to objectively recommend the safest high-ROI first slice — and warn you away from touching Billing first.

```python
"""Lab 30A: Score monolith modules to pick the safest high-value first Strangler slice."""


def score_strangler_candidates(modules):
    """Higher score = better first slice (high business value, low table & caller coupling)."""
    ranked = []
    for m in modules:
        # Business value drives upside (1-10); shared tables and external callers create risk
        coupling_penalty = (m["shared_tables"] * 1.5) + (m["inbound_callers"] * 0.8)
        readiness_score = round((m["business_value"] * 10) - coupling_penalty, 1)

        if readiness_score >= 60:
            recommendation = "EXTRACT_FIRST"
        elif readiness_score >= 30:
            recommendation = "WAVE_2_OR_3"
        else:
            recommendation = "EXTRACT_LAST_HIGH_RISK"

        ranked.append({
            "module": m["name"],
            "score": readiness_score,
            "shared_tables": m["shared_tables"],
            "recommendation": recommendation,
        })

    ranked.sort(key=lambda item: item["score"], reverse=True)
    return ranked


def main():
    policycore_modules = [
        {"name": "Billing & Ledger",    "business_value": 4, "shared_tables": 42, "inbound_callers": 18},
        {"name": "Policy Admin",        "business_value": 7, "shared_tables": 24, "inbound_callers": 15},
        {"name": "Claims Intake",       "business_value": 8, "shared_tables": 14, "inbound_callers": 9},
        {"name": "Document Generation", "business_value": 6, "shared_tables": 4,  "inbound_callers": 5},
        {"name": "Rating & Pricing",    "business_value": 9, "shared_tables": 6,  "inbound_callers": 6},
    ]

    ranked = score_strangler_candidates(policycore_modules)
    for idx, row in enumerate(ranked, start=1):
        print(f"#{idx} {row['module']:20s} | score={row['score']:5.1f} | "
              f"tables={row['shared_tables']:2d} | {row['recommendation']}")

    assert ranked[0]["module"] == "Rating & Pricing"
    assert ranked[0]["recommendation"] == "EXTRACT_FIRST"
    assert ranked[-1]["module"] == "Billing & Ledger"
    assert ranked[-1]["recommendation"] == "EXTRACT_LAST_HIGH_RISK"
    print("Lab 30A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Intuition often tells teams to fix the ugliest module first (`Billing & Ledger`, 42 shared tables). Scoring value against coupling proves `Rating & Pricing` (`score = 76.2`, only 6 shared tables) delivers the biggest business win with a fraction of the risk.

---

### Lab 30B — Shadow-Compare & Safe Reversible Cutover Gate

This lab simulates the automated parity and canary gate sitting behind ShieldLine's Routing Facade. It compares legacy vs. new quote responses in cents and milliseconds, refuses promotion when pricing mismatches exist, approves canary promotion when parity hits `100%`, and triggers an automatic rollback if live canary errors spike.

```python
"""Lab 30B: Shadow-traffic parity checker and reversible canary cutover gate."""


def evaluate_shadow_batch(samples, max_p95_ms=120.0, min_parity_pct=99.99):
    """Compare old vs new quotes to the penny and verify latency before cutover."""
    total = len(samples)
    exact_matches = 0
    mismatches = []
    latencies = []

    for s in samples:
        latencies.append(s["new_ms"])
        if s["legacy_cents"] == s["new_cents"]:
            exact_matches += 1
        else:
            mismatches.append((s["quote_id"], s["legacy_cents"], s["new_cents"]))

    latencies.sort()
    p95_idx = max(0, int(0.95 * total) - 1)
    p95_ms = latencies[p95_idx]
    parity_pct = round((exact_matches / total) * 100.0, 2)

    if parity_pct >= min_parity_pct and p95_ms <= max_p95_ms:
        decision = "PROMOTE_CANARY"
    else:
        decision = "HOLD_SHADOW"

    return {
        "parity_pct": parity_pct,
        "p95_ms": p95_ms,
        "mismatch_count": len(mismatches),
        "decision": decision,
    }


def decide_canary_step(current_pct, error_rate_pct, max_error_pct=0.5):
    """Advance canary stage safely or roll back immediately to 0% on error spike."""
    steps = [0, 5, 25, 50, 100]
    if error_rate_pct > max_error_pct:
        return {"next_pct": 0, "action": "ROLLBACK_TO_LEGACY"}
    idx = steps.index(current_pct)
    next_pct = steps[min(idx + 1, len(steps) - 1)]
    action = "COMPLETE_CUTOVER" if next_pct == 100 else "ADVANCE_CANARY"
    return {"next_pct": next_pct, "action": action}


def main():
    # Week 1 shadow run: rounding bug causes 1 quote mismatch out of 5
    early_shadow = [
        {"quote_id": "Q1", "legacy_cents": 12450, "new_cents": 12450, "new_ms": 48},
        {"quote_id": "Q2", "legacy_cents": 8910,  "new_cents": 8911,  "new_ms": 52},  # 1-cent bug!
        {"quote_id": "Q3", "legacy_cents": 15300, "new_cents": 15300, "new_ms": 60},
        {"quote_id": "Q4", "legacy_cents": 9900,  "new_cents": 9900,  "new_ms": 55},
        {"quote_id": "Q5", "legacy_cents": 21000, "new_cents": 21000, "new_ms": 65},
    ]
    # Week 3 shadow run: bug fixed, 100% penny-exact match and fast latency
    clean_shadow = [dict(s, new_cents=s["legacy_cents"]) for s in early_shadow]

    early_res = evaluate_shadow_batch(early_shadow)
    clean_res = evaluate_shadow_batch(clean_shadow)
    step_ok = decide_canary_step(current_pct=25, error_rate_pct=0.1)
    step_bad = decide_canary_step(current_pct=25, error_rate_pct=1.8)

    print("Early shadow :", early_res)
    print("Clean shadow :", clean_res)
    print("Healthy 25%  :", step_ok)
    print("Spike at 25% :", step_bad)

    assert early_res["decision"] == "HOLD_SHADOW"
    assert early_res["mismatch_count"] == 1
    assert clean_res["decision"] == "PROMOTE_CANARY"
    assert clean_res["parity_pct"] == 100.0
    assert step_ok == {"next_pct": 50, "action": "ADVANCE_CANARY"}
    assert step_bad == {"next_pct": 0, "action": "ROLLBACK_TO_LEGACY"}
    print("Lab 30B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Even a 1-cent rounding bug on `Q2` automatically blocks cutover during shadow testing so no customer ever sees a wrong quote. Once fixed, the gate promotes traffic smoothly (`25% -> 50%`), and if an unexpected production error spike (`1.8%`) happens later, the facade instantly snaps traffic back to `0%` on the legacy monolith.

**3 Quick Practice Ideas:**
1. In Lab 30A, add a `regulatory_risk` penalty (`1–10`) so modules touching tax or accounting ledgers get pushed even further back in the queue.
2. In Lab 30B, allow a configurable `cents_tolerance` (e.g., `0` cents for billing/rating, `5` cents for rough marketing estimates) and test both modes.
3. Sketch a 4-box Strangler Fig diagram for the oldest monolith at your own job — which single slice has the lowest table coupling?

---

## 5 Realistic Executive & Panel Questions (Plain Answers)

**Q1 (CEO): "Our last rewrite wasted \$18M and shipped nothing. Why won't this fail the exact same way?"**  
**A:** A big-bang rewrite delivers zero value until 100% is done. With Strangler Fig, our first business win (**fast Rating & Pricing**) goes live inside 6–7 months while the rest of PolicyCore keeps running normally. If priorities ever change after Month 9, we still keep 100% of the value we already delivered.

**Q2 (Lead DBA): "The new Rating Service still needs policy and territory tables that live in our Oracle monolith. Should it query Oracle directly?"**  
**A:** Never! Sharing the old Oracle database recreates a "distributed monolith" where nobody can evolve schemas safely. Instead, we stream read-only snapshots of those 6 reference tables into Rating's own database via **Change Data Capture (CDC)** (Ch 16).

**Q3 (VP of Engineering): "Why not break PolicyCore into 50 microservices from day one so every squad owns a piece?"**  
**A:** Splitting too fine too early adds huge network latency, distributed debugging pain, and ops cost (Ch 15). We start by extracting **one clean, coarse-grained service** per major capability, prove our deployment and monitoring muscle, and only split further when a clear scaling need appears.

**Q4 (Chief Financial Officer): "Won't running both PolicyCore and new services increase our cloud and hosting bill?"**  
**A:** Temporarily, yes — there is a short "modernization bubble" of about 10–15% overlap while shadow traffic runs. That is exactly why **Phase 4 (Decommissioning)** is mandatory in every project budget: we do not mark a slice "done" until the old module is turned off and its server capacity is reclaimed.

**Q5 (Head of QA): "What if the legacy monolith itself had a tiny hidden bug in how it rounded quotes?"**  
**A:** Great catch! Shadow testing often uncovers 15-year-old legacy bugs nobody knew existed. When a mismatch appears, Product and Actuarial decide together: match the legacy quirk deliberately inside the ACL, or explicitly approve the corrected calculation and log it in an ADR before cutover.

---

## 30-second chapter cheat sheet

- **Never do a big-bang rewrite** on a living core system — use the **Strangler Fig pattern (Ch 27)** so the business never stops shipping.
- **Pick the smartest first slice:** Score modules by **High Business Value + Low Shared-Table Coupling** (`Rating & Pricing` beats tangled `Billing` every time).
- **Protect the new service with 3 seams:** A **Routing Facade** in front, an **Anti-Corruption Layer (ACL)** at the border, and **CDC** instead of shared database queries (Ch 14 & Ch 16).
- **Prove safety with math, not hope:** Run **Shadow Traffic** until penny-exact parity passes, then ramp canary traffic (`5% -> 25% -> 100%`) with an instant rollback switch.
- **Finish the job by deleting old code:** A modernization only saves money and reduces complexity once the legacy module is formally retired.

**Next chapter — Practice 3 (Level 3) — Merging Three Acquired Companies into One View.**

---

## References

- Martin Fowler, *Strangler Fig Application* — https://martinfowler.com/bliki/StranglerFigApplication.html
- Sam Newman, *Monolith to Microservices: Evolutionary Patterns to Transform Your Monolith* (O'Reilly, 2019)
- Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software* (Anti-Corruption Layer, Addison-Wesley, 2003)
- Vlad Khononov, *Learning Domain-Driven Design* (O'Reilly, 2021)
- Debezium Documentation, *Change Data Capture (CDC) Patterns for Legacy Modernization* — https://debezium.io/documentation/
