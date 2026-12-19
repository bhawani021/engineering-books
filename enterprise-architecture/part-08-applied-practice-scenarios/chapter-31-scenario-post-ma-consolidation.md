# Chapter 31 — Practice 3 (Level 3) — Merging Three Acquired Companies into One View

*Enterprise Architecture: From Zero to Expert · Part 8 — Step-by-Step Practice Scenarios*  
**Bhawani Shanker**

> **Where we are:** Step 31 of 34 · Part 8 (Practice Scenarios — Level 3 of 6) · Skills practiced: Ch 5, Ch 6, Ch 10, Ch 13, Ch 26 · Next: Expanding Globally Under Strict Country Data Laws (Ch 32)  
> **One-sentence big idea:** After acquiring three companies, skip the risky 3-year Big-Bang ERP rip-and-replace — deliver a **Day-90 read-only MDM Hub** for instant CFO visibility, then retire duplicate apps in **self-funding phased waves**.

---

## 1. The Situation (Plain Brief)

Meet **Meridian Logistics Group**. Over the past 18 months, Meridian acquired three successful regional companies:
- **Apex Freight** (dry trucking across 22 states)
- **FrostLine** (temperature-controlled cold-chain warehousing)
- **HarborWholesale** (bulk grocery and restaurant distribution)

The deals closed on paper, but behind the scenes the IT landscape is a patchwork quilt:
- **114 separate applications** across the three companies.
- **4 different ERPs** (HarborWholesale itself still runs two legacy ERPs from an older merger), 3 CRMs, 4 HR tools, and 5 billing systems.
- **68% of total IT budget (\$27.2M out of \$40M/year)** is burned just "keeping the lights on" (run costs — licenses, servers, and manual spreadsheets).
- **Blind executive reporting:** A major national grocery chain buys from all three subsidiaries under three different customer IDs. Nobody can tell the CFO total combined revenue or total unpaid credit risk without 12 days of manual Excel stitching.

The CFO hands you two firm targets:
1. Give Finance and Sales **one unified Customer & Credit View within 90 days**.
2. Cut annual IT **run costs by at least 35% within 30 months** — without delaying a single refrigerated truck or warehouse order.

---

## 2. What Is Broken Today (As-Is)

Let's unpack what is going wrong using five earlier chapters:

1. **Unclear Operating Model (Ch 5):** Leadership has not decided *where* all three companies must be identical (**Unification**: Finance, Customer, Credit, HR) vs. *where* a subsidiary should keep its special sauce (**Coordination**: FrostLine's specialized cold-chain temperature warehouse system).
2. **Duplicate capabilities everywhere (Ch 6):** Mapping all 114 apps onto one L1 **Business Capability Map** reveals 3–5 overlapping tools doing the exact same job in Accounting, CRM, Email, and BI.
3. **No single Customer Golden Record (Ch 10):** The same customer appears as `CUST-4410` in Apex, `FL-992` in FrostLine, and `HW-0081` in HarborWholesale, with conflicting credit limits and addresses.
4. **No portfolio discipline (Ch 13):** Nobody has classified which of the 114 apps to keep, modernize, or shut down using **Gartner's TIME model**.
5. **Temptation of the "Big-Bang ERP Trap" (Ch 26):** A consulting vendor pitches a **\$22M Big-Bang ERP replacement** that promises to move all three companies onto one giant ERP in 24 months — delivering **zero unified reporting until Month 24** and risking catastrophic warehouse outages.

```mermaid
flowchart TB
    subgraph S1["Apex Freight (36 Apps)"]
        ERP1["ERP-A (Trucking)"]
        CRM1["CRM-A"]
    end
    subgraph S2["FrostLine Cold-Chain (34 Apps)"]
        ERP2["ERP-B (Cold-Chain)"]
        WMS["Special Cold-Chain IoT WMS"]
    end
    subgraph S3["HarborWholesale (44 Apps)"]
        ERP3["ERP-C1 + ERP-C2 (Two Legacy ERPs)"]
        CRM3["CRM-C"]
    end
    ERP1 --> Excel["12-Day Manual Excel Stitching"]
    ERP2 --> Excel
    ERP3 --> Excel
    Excel --> CFO["Blind CFO (No Real-Time Credit Risk View)"]
```

---

## 3. Our Target Plan & Key ADR

We refuse the Big-Bang trap and split the problem into **two smart speeds**: fast read-only data visibility first, followed by calm, self-funding application retirement waves.

### ADR-031: Day-90 Read-Only MDM Hub + 30-Month Phased Consolidation Waves

- **Status:** Accepted
- **Context:** Meridian needs unified Customer & Credit visibility in 90 days and 35% lower IT run costs in 30 months, without disrupting live trucking or cold-chain warehouses.
- **Decision:** Stand up a **Day-90 Read-Only Customer & Credit MDM Hub (Ch 10)** feeding from all 4 ERPs via lightweight connectors. Then run **three phased consolidation waves (Ch 13 & Ch 26)** guided by a **TIME portfolio map**, while explicitly protecting FrostLine's differentiating Cold-Chain WMS as **Invest**.
- **Consequences:** The CFO gets live cross-company credit exposure on Day 85 (21 months earlier than Big-Bang). Wave 1 SaaS eliminations generate cash early, reducing peak cash outlay and producing a far stronger 36-month Net Present Value (NPV).

### Speed 1: The Day-90 Read-Only MDM Hub (Ch 10)

Notice the smart trick here: you do **not** have to replace four ERPs to get one Customer & Credit view! Instead, you leave all four ERPs running safely and pull daily/hourly customer and invoice feeds into a central **Master Data Management (MDM) Hub**.

Inside the hub, **Entity Resolution** matches tax IDs, DUNS numbers, and normalized addresses to create one **Golden Customer Record** (`MDM-CUST-1001`). **Survivorship Rules** decide which source wins each field (for example, audited Tax ID from Finance ERP beats typed text from CRM), and the hub sums credit exposure across all three companies automatically.

Here is how one real grocery customer gets stitched together cleanly on Day 85 without touching any of the four ERPs:

| Source System | Local Customer ID | Local Name | Unpaid Balance | Survivorship Rule Applied |
|---|---|---|---|---|
| **ERP-A (Apex Freight)** | `CUST-4410` | `FreshMart Inc.` | \$420,000 | Matched via Tax ID `84-1190221` |
| **ERP-B (FrostLine)** | `FL-992` | `Fresh Mart LLC` | \$680,000 | Matched via Tax ID `84-1190221` |
| **ERP-C1 (HarborWholesale)** | `HW-0081` | `FRESHMART CORP` | \$510,000 | Matched via Tax ID `84-1190221` |
| **MDM Golden Record** | **`MDM-CUST-1001`** | **`FreshMart, Inc.`** | **\$1,610,000 total** | **Legal name from Finance; summed credit live** |

### Choosing What to Unify vs. Protect (Ch 5 Operating Model)

Before touching a single application, we draw one crisp line for executives using Ross's Operating Models:
- **Unify (Standardize across all 3 companies):** General Ledger, Accounts Payable/Receivable, Customer & Credit Master Data, Payroll/HR, Email, and SSO. Nobody wins customers because they run four different payroll systems.
- **Protect & Integrate (Keep local advantage):** **FrostLine's Cold-Chain IoT Warehouse System** monitors freezer sensors and spoilage alerts in real time. Replacing it with a generic ERP module would destroy the exact reason Meridian bought FrostLine!

```mermaid
flowchart LR
    E1["ERP-A (Apex)"] -->|"Read-Only Feed"| Match["MDM Match & Merge Engine (Tax ID + Address)"]
    E2["ERP-B (FrostLine)"] -->|"Read-Only Feed"| Match
    E3["ERP-C1 & C2 (Harbor)"] -->|"Read-Only Feed"| Match
    Match --> Rules["Survivorship Rules (Trusted Source Wins)"]
    Rules --> Golden[("Golden Customer & Credit Hub")]
    Golden --> CFO["CFO Credit Exposure Dashboard (Live Day 85)"]
    Golden --> Sales["Cross-Sell Account View for Sales"]
```

### Speed 2: Gartner TIME Portfolio Classification Across 114 Apps (Ch 13)

| TIME Action | App Count | What Goes Here at Meridian? | Financial Effect |
|---|---|---|---|
| **Eliminate** | **48 apps** | Duplicate email, HR, BI tools, shadow SaaS, and redundant reporting apps | Fast Year-1 savings (funds later waves!) |
| **Migrate** | **31 apps** | 3 legacy ERPs and 2 extra CRMs moving onto the 1 target Cloud ERP & CRM | Biggest Year-2 & Year-3 run-cost drop |
| **Tolerate** | **23 apps** | Stable local utilities (dock schedulers, tax plugins) — leave alone for now | Avoid wasting energy on low-ROI swaps |
| **Invest** | **12 apps** | **FrostLine Cold-Chain IoT WMS**, Target Cloud ERP, MDM Hub, Customer Portal | Protects Meridian's competitive edge |

---

## 4. Step-by-Step Rollout (30 Months, Self-Funding Waves)

```mermaid
flowchart LR
    W0["Wave 0 (Days 1-90): Read-Only MDM Hub + SSO"] --> W1["Wave 1 (Mo 4-12): Eliminate 48 Duplicate Apps"]
    W1 --> W2["Wave 2 (Mo 13-24): 1 CRM + Migrate 2 Small ERPs"]
    W2 --> W3["Wave 3 (Mo 25-30): Final ERP + MDM as System of Record"]
```

- **Wave 0 (Days 1–90 — Instant CFO Win):** Launch shared SSO (so staff log in once across all three companies) and deploy the **Read-Only MDM Hub**. Finance gets real-time cross-company credit risk on **Day 85**.
- **Wave 1 (Months 4–12 — Quick Cash Harvest):** Shut down the **48 Eliminate apps** (duplicate collaboration suites, overlapping BI tools, unused licenses). This cuts **\$5.5M/year** in run costs early and helps pay for Wave 2.
- **Wave 2 (Months 13–24 — Core Commercial Alignment):** Consolidate all three sales teams onto 1 CRM, and migrate the two smaller ERPs onto Meridian's target Cloud ERP one subsidiary at a time.
- **Wave 3 (Months 25–30 — Lock In 35%+ Savings):** Migrate the final legacy ERP, upgrade the MDM Hub from read-only to the authoritative **System of Record**, and keep FrostLine's Cold-Chain WMS cleanly integrated via APIs. Annual run spend drops from **\$27.2M to \$16.0M** (**41.3% reduction** — comfortably beating the 35% goal!).

### Why Phased Waves Beats Big-Bang ERP (CFO Comparison)

| Metric | Big-Bang ERP Replacement | Day-90 MDM + Phased Waves (Our Plan) |
|---|---|---|
| **Unified CFO Customer & Credit View** | Month 24 (too late!) | **Day 85 (Quarter 1)** |
| **Peak Cumulative Cash Outlay** | **-\$22.0M** upfront risk | **-\$6.0M** (Wave 1 savings fund Wave 2) |
| **Payback Quarter (Break-Even)** | Beyond Month 36 | **Quarter 8 (Month 24)** |
| **36-Month Net Present Value (10% discount)** | **-\$11.93M** | **+\$8.81M** |
| **Operational Risk to Warehouses** | Very High (all 3 cut over together) | **Low** (1 ERP per wave + Cold-Chain protected) |

### 3 Hard Guardrails That Keep Waves on Schedule

To stop an M&A consolidation from drifting into an endless IT project, the Steering Committee enforces three non-negotiable rules at every wave gate:
1. **No net-new duplicate purchases:** Any request to renew or buy a tool overlapping an `ELIMINATE` capability requires CFO sign-off.
2. **Archive before unplugging:** Move 7 years of read-only tax and audit tables into low-cost cloud object storage before shutting down any legacy ERP so Finance never blocks retirement.
3. **Realized savings gate Wave 2 & 3 funding:** Wave 1 server and SaaS shutoffs must show up on real vendor invoices before Wave 2 budget unlocks.

---

## Easy way to remember this

Remember the 3-step M&A rule — **M-A-W**:
- **M — Map first:** Put all apps on one **Business Capability Map** and sort them with **TIME** before spending a dollar.
- **A — Align data before replacing apps:** A **Day-90 Read-Only MDM Hub** solves the CFO's visibility crisis in 3 months, not 3 years.
- **W — Waves that pay for themselves:** Eliminate easy duplicate SaaS in Wave 1 so early savings fund harder ERP consolidations in Waves 2–3 — and never crush a differentiating app like Cold-Chain WMS!

---

## Hands-On Labs

Both labs below use only Python 3's standard library. Copy either script into a `.py` file and run it with `python3`.

### Lab 31A — TIME Portfolio Classifier & Run-Cost Savings Calculator

This script classifies Meridian's 114-app portfolio (grouped by capability category) using Gartner's **TIME model**, protects differentiating capabilities, and verifies whether our 30-month consolidation beats the CFO's **35% run-cost reduction target**.

```python
"""Lab 31A: Gartner TIME classifier and 30-month run-cost savings model."""


def classify_time(business_value, tech_fit, is_differentiator=False):
    """Map an app group into Invest, Migrate, Tolerate, or Eliminate."""
    if is_differentiator and business_value >= 7:
        return "INVEST"
    if business_value >= 7 and tech_fit >= 7:
        return "INVEST"
    if business_value >= 7 and tech_fit < 7:
        return "MIGRATE"
    if business_value < 7 and tech_fit >= 6:
        return "TOLERATE"
    return "ELIMINATE"


def evaluate_portfolio(app_groups):
    """Classify all 114 apps and compute current vs. target annual run spend ($M)."""
    totals = {"INVEST": 0, "MIGRATE": 0, "TOLERATE": 0, "ELIMINATE": 0}
    current_run_m = 0.0
    target_run_m = 0.0

    # Expected remaining run-cost multiplier after 30-month consolidation
    retention_factor = {"ELIMINATE": 0.0, "MIGRATE": 0.45, "TOLERATE": 0.90, "INVEST": 1.05}

    for g in app_groups:
        action = classify_time(g["biz_val"], g["tech_fit"], g.get("differentiator", False))
        totals[action] += g["app_count"]
        current_run_m += g["annual_run_m"]
        target_run_m += g["annual_run_m"] * retention_factor[action]
        print(f"{g['name']:28s} ({g['app_count']:2d} apps) -> {action:9s} | "
              f"now=${g['annual_run_m']:4.1f}M -> target=${g['annual_run_m'] * retention_factor[action]:4.1f}M")

    savings_m = round(current_run_m - target_run_m, 2)
    savings_pct = round((savings_m / current_run_m) * 100.0, 1)
    return {
        "total_apps": sum(totals.values()),
        "counts": totals,
        "current_run_m": round(current_run_m, 2),
        "target_run_m": round(target_run_m, 2),
        "savings_m": savings_m,
        "savings_pct": savings_pct,
    }


def main():
    # Meridian's 114 apps grouped by portfolio segment totaling $27.2M/yr run spend
    meridian_estate = [
        {"name": "Duplicate Email/HR/BI SaaS", "app_count": 48, "biz_val": 4, "tech_fit": 4, "annual_run_m": 5.6},
        {"name": "3 Legacy ERPs + 2 CRMs",     "app_count": 31, "biz_val": 9, "tech_fit": 3, "annual_run_m": 10.4},
        {"name": "Local Dock & Tax Utilities", "app_count": 23, "biz_val": 5, "tech_fit": 7, "annual_run_m": 3.2},
        {"name": "FrostLine Cold-Chain WMS",   "app_count": 1,  "biz_val": 9, "tech_fit": 6, "annual_run_m": 1.8, "differentiator": True},
        {"name": "Target Cloud ERP & Core",    "app_count": 11, "biz_val": 9, "tech_fit": 8, "annual_run_m": 6.2},
    ]

    summary = evaluate_portfolio(meridian_estate)
    print("\nSummary:", summary)

    assert summary["total_apps"] == 114
    assert summary["current_run_m"] == 27.2
    assert summary["counts"]["ELIMINATE"] == 48
    assert summary["counts"]["INVEST"] == 12   # Includes FrostLine Cold-Chain WMS!
    assert summary["savings_pct"] >= 35.0
    print("Lab 31A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Classifying all 114 apps with TIME spots **48 duplicate apps** to shut down right away and **31 legacy ERP/CRM apps** to consolidate, cutting annual run costs from **\$27.2M to \$16.0M** (**41.3% savings**, comfortably clearing the CFO's 35% target) while explicitly protecting FrostLine's Cold-Chain WMS inside `INVEST`.

---

### Lab 31B — 36-Month Phased Waves vs. Big-Bang Cash-Flow & NPV Comparison

When defending your roadmap to the CFO (Ch 26), opinions lose and **Net Present Value (NPV)** wins. This lab compares **Phased Waves (Day-90 MDM + 3 Waves)** against **Big-Bang ERP Replacement** over 12 quarters (36 months) at a 10% annual discount rate.

```python
"""Lab 31B: 36-month quarterly cash-flow, payback, and NPV comparison (Phased vs Big-Bang)."""


def calculate_financials(quarterly_net_flows, annual_discount_rate=0.10):
    """Compute NPV, peak cash exposure, and first payback quarter from quarterly cash flows ($M)."""
    q_rate = (1 + annual_discount_rate) ** 0.25 - 1
    npv = 0.0
    cumulative = 0.0
    peak_outlay = 0.0
    payback_quarter = None

    for q_idx, flow in enumerate(quarterly_net_flows, start=1):
        npv += flow / ((1 + q_rate) ** q_idx)
        cumulative += flow
        peak_outlay = min(peak_outlay, cumulative)
        if payback_quarter is None and cumulative > 0:
            payback_quarter = q_idx

    return {
        "npv_m": round(npv, 2),
        "peak_cash_outlay_m": round(peak_outlay, 2),
        "ending_cumulative_m": round(cumulative, 2),
        "payback_quarter": payback_quarter,
    }


def main():
    # 12 quarters (36 months) net cash flows in $M (savings minus project spend)
    # Phased Waves: Q1 MDM (-2.5M), Wave 1 eliminations start paying back by Q4!
    phased_waves = [-2.5, -2.0, -1.5, 0.5, 1.0, 1.5, 2.0, 2.2, 2.5, 2.7, 2.8, 2.8]

    # Big-Bang ERP: heavy upfront spend Q1-Q8 ($22M), zero savings until Q9!
    big_bang_erp = [-3.0, -3.5, -3.5, -3.0, -3.0, -2.5, -2.0, -1.5, 2.2, 2.6, 2.8, 2.8]

    phased = calculate_financials(phased_waves)
    big_bang = calculate_financials(big_bang_erp)

    print("Phased Waves (Day-90 MDM):", phased)
    print("Big-Bang ERP Replacement :", big_bang)

    assert phased["npv_m"] > 0
    assert phased["npv_m"] > big_bang["npv_m"]
    assert abs(phased["peak_cash_outlay_m"]) < abs(big_bang["peak_cash_outlay_m"]) / 3
    assert phased["payback_quarter"] <= 8
    assert big_bang["payback_quarter"] is None   # Still underwater after 36 months!
    print("Lab 31B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** The math makes the CFO's choice effortless. **Phased Waves** peaks at just **-\$6.0M** of cash outlay, pays itself back by **Quarter 8**, delivers unified customer visibility in **Quarter 1**, and ends with a strong positive NPV (**+\$8.81M**). **Big-Bang ERP** burns **-\$22.0M** upfront and finishes Month 36 deep underwater (**-\$11.93M** NPV)!

**3 Quick Practice Ideas:**
1. In Lab 31A, model what happens if 10 of the `ELIMINATE` apps have stubborn 2-year vendor contracts and can only be cut by 50% in Year 1.
2. In Lab 31B, add a realistic 2-quarter schedule slip to Big-Bang ERP (zero savings until Q11) and see how much worse its NPV becomes.
3. Imagine your own company acquired a smaller competitor tomorrow — list the top 3 data entities (like Customer, Product, Supplier) you would unify first in a Day-90 read-only hub.

---

## 5 Realistic Executive & Panel Questions (Plain Answers)

**Q1 (CFO): "If we keep all four ERPs running during Year 1, isn't our Day-90 MDM Hub just throwaway work?"**  
**A:** Not at all! Even after all four ERPs merge into one Cloud ERP in Month 30, Meridian still needs a central **Customer & Credit MDM Hub** to feed CRM, e-commerce, analytics, and future acquisitions. We build it once in Wave 0 and reuse it for the next decade.

**Q2 (President of FrostLine Cold-Chain): "Are you going to force my refrigerated warehouses onto a generic ERP module that ruins our temperature tracking?"**  
**A:** No! Using Ross's Operating Model (Ch 5), we unify back-office finance and customer credit, while classifying your Cold-Chain IoT WMS as **Invest**. It stays intact and simply connects cleanly to the unified ERP via APIs.

**Q3 (Chief Sales Officer): "How do we trust the Day-90 unified credit numbers if two subsidiaries typed the same customer's name differently?"**  
**A:** Our MDM Hub does not rely on exact spelling. It matches on Tax ID, DUNS number, and normalized billing address, automatically flags low-confidence matches to a small **Data Stewardship team** (3 people across Finance), and publishes a confidence score right on the dashboard.

**Q4 (CIO): "Where does the \$5.5M in Wave 1 savings actually come from so quickly?"**  
**A:** License and contract overlaps across the three companies: three separate email/office tenants, four BI tools, three HR payroll vendors, and dozens of duplicate SaaS contracts. Consolidating licenses also unlocks enterprise volume discounts right away.

**Q5 (Board Member): "What is the biggest hidden risk in this 30-month plan, and how do we guard against it?"**  
**A:** **Zombie legacy apps** — teams migrating to the new ERP but leaving old ERP servers running "just in case" for historical lookups. We prevent that by archiving read-only tax/audit history into a cheap cold data lake before shutting down each legacy ERP, and tying Wave 2/3 bonuses to actual server power-off dates.

---

## 30-second chapter cheat sheet

- **Decide where to standardize vs. differentiate first (Ch 5):** Unify Finance, Customer, and Credit; protect unique strengths like FrostLine's Cold-Chain WMS.
- **Solve the 90-day visibility crisis with a Read-Only MDM Hub (Ch 10):** Match customer IDs and roll up credit risk across all 4 ERPs without waiting 2 years for ERP migration.
- **Classify all 114 apps with Gartner's TIME model (Ch 13):** Eliminate 48 duplicates early, Migrate 31 legacy ERP/CRM apps in calm waves, Tolerate 23 stable utilities, and Invest in 12 core strengths.
- **Prove the roadmap with CFO math (Ch 26):** Phased Waves cuts peak cash outlay by >70%, pays back inside 2 years, and beats Big-Bang ERP overwhelmingly on 36-month NPV.
- **Never skip decommissioning:** Archive old audit data cheaply so legacy ERPs are truly powered off and the 35%+ run-cost savings hit the bottom line.

**Next chapter — Practice 4 (Level 4) — Expanding Globally Under Strict Country Data Laws.**

---

## References

- Jeanne W. Ross, Peter Weill & David C. Robertson, *Enterprise Architecture as Strategy* (Harvard Business School Press, 2006)
- Gartner, *Application Rationalization Using the TIME Model (Tolerate, Invest, Migrate, Eliminate)*
- DAMA International, *DAMA-DMBOK: Data Management Body of Knowledge* (2nd ed., Master Data Management, 2017)
- J.R. Storment & Mike Fuller, *Cloud FinOps* (2nd ed., O'Reilly, 2023)
- Gregor Hohpe, *Cloud Strategy: A Decision-Based Approach to Successful Cloud Migration* (2020)
