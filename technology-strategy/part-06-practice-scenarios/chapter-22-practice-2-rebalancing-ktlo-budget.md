# Chapter 22 — Practice 2 (Level 2) — Rebalancing a 75% "Keep-the-Lights-On" Budget into Growth & Modernization

*Technology Strategy: From Zero to Expert · Part 6 — Step-by-Step Practice Scenarios*  
**Bhawani Shanker**

> **Where we are:** Step 22 of 24 · Part 6 (Practice Scenarios — Level 2 of 4) · Skills practiced: Ch 2 (D-G-A), Ch 5 (Landscape Audit), Ch 6 (Wardley Mapping), Ch 8 (Binding Constraint), Ch 9 (Build vs. Buy), Ch 13–14 (Budgeting, FinOps & Portfolio), Ch 16 (Vendor Strategy) · Next: Building a Defensible Data & AI Strategy for a Regulated Financial Company (Ch 23)  
> **One-sentence big idea:** You do not escape a 75% **Keep-the-Lights-On (KTLO)** trap by begging the CFO for more money—you map every app with Wardley Mapping, retire duplicate commodities, trim vendor & cloud waste, and recycle every freed dollar straight into growth.

---

## 1. The Situation (Plain Brief)

Meet **FreightPay**, an 18-year-old mid-size logistics and freight-payments company generating **\$420M** in annual revenue. FreightPay moves invoices and payments between 1,400 shippers and 22,000 trucking carriers.

Its technology department has a **\$40M annual budget** (210 full-time staff plus 85 contractors). On paper, \$40M sounds generous. In reality, FreightPay is trapped in slow motion:

- **75% KTLO ("Run") suffocation:** **\$30M** a year goes strictly to keeping 47 aging applications alive—patching old servers, paying overlapping vendor contracts, and manually fixing overnight file failures.
- **Starved growth:** Only **\$8M (20%)** funds new customer features (**Grow**), and a tiny **\$2M (5%)** funds deeper modernization (**Transform**).
- **Losing market share:** Newer digital freight rivals settle carrier payouts in **2 hours** instead of **5 days** and have been stealing 8% of FreightPay's mid-market customers every year.
- **Hard CFO boundary:** The CFO looks you in the eye and says, *"Total tech spend stays flat at **\$40M**. Not one extra dollar. Find the growth budget inside your own house."*

Your mission as CIO/CTO: drop **KTLO from 75% (\$30M) down to 50% (\$20M) in 24 months**, freeing **\$10M per year** to fund instant carrier settlement and modern APIs—without breaking daily payments.

---

## 2. Honest Diagnosis Using Wardley Mapping & D-G-A (Ch 2, Ch 6, Ch 8)

First, we audit all 47 apps (Ch 5) and place them on a simple **Wardley Map** (Ch 6)—comparing how visible each capability is to customers against how mature ("commodity") the technology is.

```mermaid
flowchart LR
    subgraph Custom["Genesis / Custom-Built (Differentiators)"]
        S1["Instant Carrier Settlement Engine (STARVED!)"]
        S2["Live Freight Rate & Audit Intelligence (STARVED!)"]
    end
    subgraph Product["Product / Rental (Buy Standard SaaS)"]
        P1["4 Duplicate BI Reporting Tools ($2.8M/yr)"]
        P2["3 Separate HR & Expense Apps ($1.9M/yr)"]
    end
    subgraph Utility["Commodity / Utility (Stop Custom-Running!)"]
        U1["Custom PDF Invoice Generators ($1.6M/yr)"]
        U2["Unmonitored Idle Cloud VMs ($2.4M/yr waste)"]
        U3["Manual Nightly EDI Fix Scripts ($4.0M/yr contractors)"]
    end
```

The picture is crystal clear: FreightPay is spending **\$12.7M+/year** nursing duplicate, commodity plumbing while starving the only two engines that actually win customers.

### Our D-G-A Strategy Kernel (Ch 2)

1. **Honest Diagnosis:** FreightPay's binding constraint (Ch 8) is **budget lock-in**, not engineering talent. Years of small acquisitions and "never turn anything off" habits left 47 overlapping apps, bloated multi-year vendor licenses, idle cloud servers, and 85 contractors doing manual overnight firefighting.
2. **Guiding Policy:** Treat the flat **\$40M** cap as a discipline forcing function. Rebalance **Run / Grow / Transform** from **75 / 20 / 5** to **50 / 35 / 15** over 24 months by consolidating vendors, applying cloud FinOps, retiring 19 redundant apps in safe waves, and ring-fencing 100% of freed cash for Growth and Modernization.
3. **Coherent Actions:**
   - **Vendor & License Consolidation:** Audit "shelfware" (unused seats), merge 4 BI tools into 1 and 3 HR apps into 1, and renegotiate top-5 vendor renewals (**\$3.6M/yr** saved).
   - **Cloud FinOps Cleanup:** Shut down idle dev/test clusters nightly, rightsize over-provisioned databases, and buy 1-year cloud savings commitments (**\$2.4M/yr** saved).
   - **Phased App Sunsetting (Strangler Fig):** Retire 19 low-value/duplicate apps in 4 waves and replace custom PDF/EDI scripts with standard cloud services (**\$1.8M/yr** saved).
   - **Automate Top-10 Overnight Payment Failures:** Fix the 10 root causes driving 70% of nightly contractor pager tickets (**\$2.2M/yr** saved in contractor spend).

---

## 3. Strategic Bets & Explicit Non-Goals (Ch 1, Ch 9, Ch 14)

When budgets tighten, panicked companies often do "peanut-butter cuts"—slashing every department by 10%. That fails because it hurts your best growth teams while leaving zombie apps alive. Instead, we make sharp trade-offs:

| Strategic Choice | Decision | Plain-English Reasoning | Book Link |
| :--- | :--- | :--- | :--- |
| **Ring-Fence Saved Dollars for Grow & Transform** | **YES (Bet #1)** | If freed Run dollars quietly slip back into general overhead, KTLO never drops | Ch 13 |
| **Phased Sunsetting of 19 Commodity Apps** | **YES (Bet #2)** | Eliminates maintenance drag permanently instead of patching old code forever | Ch 6, Ch 14 |
| **Rebuild Instant Carrier Settlement via Strangler Fig** | **YES (Bet #3)** | Moves payout speed from 5 days to <2 hours without a risky big-bang cutover | Ch 3, Ch 10 |
| **FinOps Showback & Quarterly Vendor Reviews** | **YES (Bet #4)** | Stops cloud waste and license sprawl from creeping back in Year 2 | Ch 13 |
| **"Big-Bang" 3-Year Core ERP Replacement** | **NO (Non-Goal)** | Costs \$25M+, freezes product delivery for years, and carries massive outage risk | Ch 2, Ch 14 |
| **Across-the-Board 10% Cuts to Every Team** | **NO (Non-Goal)** | Starves differentiating teams while protecting redundant legacy tools | Ch 1, Ch 6 |
| **Keep 4 BI Tools "So Departments Stay Happy"** | **NO (Non-Goal)** | Office politics is the #1 reason KTLO stays stuck at 75% | Ch 4, Ch 9 |
| **Custom-Build Commodity Reporting or HR Apps** | **NO (Non-Goal)** | Wardley Map proves these are utilities—buy one standard tool and move on | Ch 6, Ch 9 |

---

## 4. 24-Month Roadmap & Financial Case (Ch 13, Ch 14)

Notice how total tech spend never breaks the CFO's **\$40.0M** ceiling, yet Grow + Transform doubles from **\$10.0M (25%)** to **\$20.0M (50%)**.

```mermaid
flowchart LR
    B0["Today: Run $30M (75%) | Grow $8M (20%) | Transform $2M (5%)"] --> B1["Month 12: Run $24.8M (62%) | Grow $11.2M (28%) | Transform $4.0M (10%)"]
    B1 --> B2["Month 24: Run $20.0M (50%) | Grow $14.0M (35%) | Transform $6.0M (15%)"]
```

| Milestone | Run (KTLO) | Grow | Transform | Key Operational Win |
| :--- | :---: | :---: | :---: | :--- |
| **Baseline (Month 0)** | \$30.0M (75%) | \$8.0M (20%) | \$2.0M (5%) | 47 apps, 85 contractors, 5-day carrier payouts |
| **Months 1–6 (Quick Cash)** | \$27.2M (68%) | \$9.6M (24%) | \$3.2M (8%) | FinOps cleanup + shelfware canceled; first 5 zombie apps shut down |
| **Months 7–12 (Consolidate)** | \$24.8M (62%) | \$11.2M (28%) | \$4.0M (10%) | 4 BI tools -> 1; top-5 nightly EDI failures automated; pilot instant payout live |
| **Months 13–18 (Modernize)** | \$22.0M (55%) | \$12.8M (32%) | \$5.2M (13%) | 14 apps retired total; carrier self-service API launched; contractors cut by 35 |
| **Months 19–24 (Target State)** | **\$20.0M (50%)** | **\$14.0M (35%)** | **\$6.0M (15%)** | All 19 target apps retired; <2-hour instant settlement live across 80% of volume |

### 24-Month Business Impact (Plain Math)

- **Zero extra budget requested:** Stays strictly inside the **\$40.0M/yr** envelope every single quarter.
- **One-time transition costs (\$2.2M total):** Contract exit fees, data migration scripts, and staff retraining—funded directly inside Year 1's Transform bucket.
- **Permanent Run savings unlocked:** **\$10.0M/yr** recurring capacity redirected from maintenance to customer-winning products.
- **Commercial upside:** Cutting carrier settlement from 5 days to <2 hours stops mid-market churn (**+\$14M/yr** retained revenue) and adds a 0.5% instant-payout fee stream (**+\$6.5M/yr** high-margin revenue by Month 24).

### How to Prevent "Shadow KTLO" From Sneaking Back (Ch 16, Ch 20)

Cutting KTLO once is hard; keeping it at 50% requires three lightweight habits every quarter:
1. **Renewal calendar radar (Ch 16):** Review every vendor contract 180 days *before* auto-renewal so FreightPay negotiates from strength instead of panic.
2. **One-in, one-out SaaS rule:** No department may purchase a new tool without naming which legacy tool it retires and funding migration inside its own budget.
3. **Monthly FinOps showback:** Send every product owner a simple 1-page cloud bill linked to order volume so idle servers get deleted within days, not years.

---

## Easy way to remember this

- **Flat budgets force real strategy:** You do not need extra money to modernize—you need the courage to stop funding 19 duplicate apps.
- **Use Wardley Mapping as scissors:** Cut custom spend on the right (utilities/commodities) and sew it onto the left (your true differentiators).
- **Grab FinOps and vendor savings first:** Months 1–6 savings pay for Months 7–24 modernization without asking the CFO for a penny.
- **Ring-fence every saved dollar:** Lock freed Run money into Grow and Transform so it never disappears back into quiet maintenance.

---

## Hands-On Labs

### Lab A — 24-Month Run / Grow / Transform Budget Rebalancer

This script simulates FreightPay's flat `\$40M` annual IT budget over 8 quarters as four savings levers kick in (FinOps cleanup, vendor consolidation, phased app sunsetting, and incident automation), confirming that KTLO drops from `75%` to `50%` while total spend never exceeds `\$40M`.

```python
# Lab A: 24-Month Run/Grow/Transform Budget Rebalancer (Flat $40M Cap)
from dataclasses import dataclass


@dataclass
class QuarterBudget:
    quarter: int
    run_m: float
    grow_m: float
    transform_m: float
    ktlo_pct: float


def rebalance_budget(total_budget_m: float = 40.0) -> list[QuarterBudget]:
    """Model 8 quarters of KTLO savings reinvested into Grow (60%) and Transform (40%)."""
    run = 30.0
    grow = 8.0
    transform = 2.0

    # Annualized Run savings unlocked per quarter across 4 levers ($M)
    # Total savings across 8 quarters = $10.0M/yr
    quarterly_savings = {
        1: 1.4,  # FinOps idle cloud shutdown + quick shelfware cancellation
        2: 1.4,  # Cloud savings plans + first 5 zombie apps retired
        3: 1.2,  # Top-5 vendor renegotiation wave 1
        4: 1.2,  # BI consolidation (4 -> 1) + nightly EDI top fixes
        5: 1.4,  # HR/expense app consolidation + Strangler wave 1
        6: 1.4,  # Contractor reduction via automated payment retries
        7: 1.0,  # Final legacy PDF/batch sunset wave
        8: 1.0,  # Full 19-app retirement complete
    }

    plan: list[QuarterBudget] = []
    for q in range(1, 9):
        freed = quarterly_savings[q]
        run = round(run - freed, 2)
        grow = round(grow + freed * 0.60, 2)
        transform = round(transform + freed * 0.40, 2)
        assert round(run + grow + transform, 2) == total_budget_m
        ktlo_pct = round((run / total_budget_m) * 100.0, 1)
        plan.append(QuarterBudget(q, run, grow, transform, ktlo_pct))
    return plan


if __name__ == "__main__":
    quarters = rebalance_budget()
    for qb in quarters:
        print(f"Q{qb.quarter} | Run=${qb.run_m:5.2f}M ({qb.ktlo_pct:4.1f}%) | Grow=${qb.grow_m:5.2f}M | Transform=${qb.transform_m:5.2f}M")

    final = quarters[-1]
    assert final.ktlo_pct == 50.0
    assert final.grow_m == 14.0
    assert final.transform_m == 6.0
    print("Lab A: PASS")
```

**What just happened:** Inside an unbreakable `$40.0M` ceiling, steady quarterly wins across FinOps, vendor consolidation, app sunsetting, and automation shifted the portfolio from `75/20/5` (`$30M/$8M/$2M`) to exactly `50/35/15` (`$20M/$14M/$6M`) by Quarter 8—doubling the money available for growth and modernization.

**Three quick practice ideas:**
1. Simulate **vendor lock-in delay** by pushing Q3 vendor savings out to Q5 and observe how Year 1 Transform funding tightens.
2. Add a `10%` annual "shadow KTLO creep" penalty if FinOps governance is turned off—watch KTLO stall above `60%`.
3. Split the `$10M` freed savings `50/50` between Grow and Transform instead of `60/40` and check how fast you could fund a second core product.

---

### Lab B — Wardley + TIME App Portfolio Sunsetting Prioritizer

This script applies Wardley evolution (`differentiator`, `product`, `commodity`) plus annual KTLO cost and duplicate flags to classify FreightPay's apps into **Invest**, **Tolerate**, **Migrate/Consolidate**, or **Eliminate**, then sums exact annual savings.

```python
# Lab B: Wardley-based App Portfolio Triage (TIME: Tolerate, Invest, Migrate, Eliminate)
from dataclasses import dataclass


@dataclass
class AppRecord:
    name: str
    wardley_stage: str  # "differentiator", "product", "commodity"
    annual_ktlo_k: float
    is_duplicate: bool
    active_users: int


def triage_portfolio(apps: list[AppRecord]) -> tuple[list[tuple[str, str, float]], float]:
    """Assign each app an action and estimate realizable annual KTLO savings ($k)."""
    decisions: list[tuple[str, str, float]] = []
    total_savings_k = 0.0

    for app in apps:
        if app.wardley_stage == "differentiator":
            action, save_ratio = "INVEST", 0.0
        elif app.active_users < 25 or (app.wardley_stage == "commodity" and app.is_duplicate):
            action, save_ratio = "ELIMINATE", 0.90
        elif app.is_duplicate or app.wardley_stage == "commodity":
            action, save_ratio = "MIGRATE_TO_SAAS", 0.55
        else:
            action, save_ratio = "TOLERATE", 0.15

        saved = round(app.annual_ktlo_k * save_ratio, 1)
        total_savings_k += saved
        decisions.append((app.name, action, saved))
    return decisions, round(total_savings_k, 1)


if __name__ == "__main__":
    sample_apps = [
        AppRecord("Carrier Settlement Engine", "differentiator", 2400, False, 18000),
        AppRecord("Freight Rate Intelligence", "differentiator", 1500, False, 4200),
        AppRecord("Legacy BI Server #2", "commodity", 1100, True, 90),
        AppRecord("Legacy BI Server #3", "commodity", 950, True, 45),
        AppRecord("Old Regional HR Portal", "commodity", 800, True, 18),
        AppRecord("Custom PDF Invoice Farm", "commodity", 1600, False, 600),
        AppRecord("Idle Warehouse Tracker", "product", 450, False, 11),
        AppRecord("Core Accounting SaaS", "product", 900, False, 320),
    ]

    decisions, savings_k = triage_portfolio(sample_apps)
    for name, action, saved in decisions:
        print(f"{name:28s} | {action:15s} | Est. Annual Savings=${saved:6.1f}k")
    print(f"Total Annual Savings from Sample: ${savings_k:,.1f}k")

    actions_map = {n: a for n, a, _ in decisions}
    assert actions_map["Carrier Settlement Engine"] == "INVEST"
    assert actions_map["Legacy BI Server #2"] == "ELIMINATE"
    assert actions_map["Custom PDF Invoice Farm"] == "MIGRATE_TO_SAAS"
    assert savings_k > 3_800.0
    print("Lab B: PASS")
```

**What just happened:** The triage model protected FreightPay's two differentiating engines (`INVEST`), targeted duplicate BI servers and low-usage zombie apps for retirement (`ELIMINATE`), flagged the custom PDF farm for cheap SaaS replacement (`MIGRATE_TO_SAAS`), and uncovered over `$3.9M/yr` in savings from just eight sample apps.

**Three quick practice ideas:**
1. Add a `regulatory_hold: bool` field so apps holding legally required 7-year tax logs get archived to low-cost cold storage instead of instant deletion.
2. Add a `migration_cost_k` attribute and calculate each app's payback period in months so you tackle the fastest paybacks in Months 1–6.
3. Introduce a `contractor_headcount` field to see how retiring legacy batch apps directly reduces external staffing costs.

---

## Board & Interview Q&A

**Q1. Why didn't you just ask the Board for an extra \$10M to build the new settlement platform faster?**  
Because pouring \$10M of new money on top of a 75% KTLO engine never fixes the underlying drag—two years later, your total budget would be \$50M and KTLO would still be 72%. Cleaning out duplicate apps and vendor waste first proves fiscal discipline and makes the company permanently leaner.

**Q2. Department heads hate giving up "their" favorite reporting or HR tool. How do you actually shut down 19 apps?**  
Publish transparent **showback bills** showing each business unit the real annual dollar cost of keeping its duplicate app alive, backed by executive sponsor sign-off from the CFO and CEO. Give teams a clear 90-day migration window, assign migration help, and set a hard sunset date.

**Q3. Is 50% KTLO ("Run") actually realistic for an 18-year-old regulated payments company?**  
Yes—50% is a healthy, realistic target for a mature transaction business (whereas expecting 15% KTLO like a brand-new startup would be fantasy). Essential security patching, compliance, and uptime support will always take a meaningful slice; the win is eliminating *wasteful* KTLO.

**Q4. Why use the Strangler Fig pattern instead of buying a brand-new all-in-one logistics ERP?**  
Big-bang ERP replacements routinely run 2x over budget and stall customer features for 3 years. Strangling the legacy core one slice at a time—starting with instant carrier payouts—delivers customer revenue in Month 9 while shrinking risk every quarter.

**Q5. How do you stop KTLO from creeping right back up to 75% after Month 24?**  
Make three habits permanent: monthly **FinOps** cloud reviews, a strict "one app in, one old app out" rule for new SaaS purchases, and quarterly Run/Grow/Transform reporting right on the executive dashboard.

---

## 30-second chapter cheat sheet

- **Diagnose budget lock-in honestly:** 75% KTLO comes from duplicate commodities, unused vendor licenses, cloud waste, and manual firefighting.
- **Map before cutting:** Wardley Mapping separates true differentiators (invest!) from commodity plumbing (consolidate or retire!).
- **Pull four cash levers inside a flat cap:** Vendor consolidation + Cloud FinOps + Phased app sunsetting + Top-10 incident automation.
- **Ring-fence every freed dollar:** Move the portfolio from **75 / 20 / 5** to **50 / 35 / 15** over 24 months without asking for extra budget.
- **Never big-bang when you can strangle:** Deliver live customer wins (instant carrier payouts) by Month 12 to build unstoppable CFO trust.

---

**Next chapter — Practice 3 (Level 3) — Building a Defensible Data & AI Strategy for a Regulated Financial Company.**

---

## Technical References

1. FinOps Foundation, *Cloud Financial Management Framework* — https://www.finops.org/framework/
2. Simon Wardley, *Wardley Maps (Free Online Book)* — https://medium.com/wardleymaps
3. Martin Fowler, *Strangler Fig Application Pattern* — https://martinfowler.com/bliki/StranglerFigApplication.html
4. Gartner, *Run, Grow, Transform the Business IT Spending Framework* — https://www.gartner.com/en/information-technology/glossary/run-grow-transform-the-business
5. Gartner, *Application Rationalization & TIME Model Overview* — https://www.gartner.com/en/articles/what-is-application-rationalization
