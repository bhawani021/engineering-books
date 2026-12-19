# Chapter 24 — Practice 4 (Capstone) — CTO Board Defense: A 3-Year Global Technology Strategy & Investment Case

*Technology Strategy: From Zero to Expert · Part 6 — Step-by-Step Practice Scenarios*  
**Bhawani Shanker**

> **Where we are:** Step 24 of 24 · Part 6 (Practice Scenarios — Level 4 Capstone) · Skills practiced: Everything from Ch 1–23 (D-G-A, Wardley, Build/Buy, Platforms/APIs, AI Moats, Security, FinOps, 70-20-10 Portfolio, Org/Vendors, 5-Page Strategy, Board Pitch & Governance)  
> **One-sentence big idea:** Winning a global boardroom requires a crisp 5-page strategy that pairs a **70-20-10 portfolio** and an honest **3-option proposal** with a **stress-tested financial case** proving value even in a downturn.

---

## 1. The Situation (Plain Brief)

Meet **Meridian Commerce Group**, a **\$2B revenue** global retail and B2B supply enterprise formed by acquiring four regional brands across North America, Europe, and Asia-Pacific. Today Meridian employs **850 engineers across 6 hubs** with an annual technology budget of **\$140M** (7% of revenue).

You joined six months ago as Global CTO. Next Tuesday, you face the Board of Directors with four colliding realities:

- **Exploding cloud unit costs:** Because all four acquired brands run separate commerce stacks, data warehouses, and cloud contracts, cloud spend jumped 44% last year to **\$42M/yr**—raising cloud cost per order from \$0.27 to **\$0.35** across 120M annual orders.
- **Untapped API ecosystem demand:** Large B2B partners want clean APIs to plug directly into Meridian's global inventory and fulfillment network (an estimated **\$90M/yr** new revenue channel by Year 3).
- **Targeted AI opportunity:** Better demand forecasting and dynamic markdown pricing across all four brands could save **\$35M+/yr** in wasted inventory—if built on unified, clean sales history rather than disconnected brand silos.
- **Deep Board skepticism:** Three years ago, the previous executive team burned **\$18M** on a failed "big-bang global ERP rewrite" that shipped zero software. The Board will reject any vague multi-year wish list.

Your Board mandate: present a **3-Year Global Technology Strategy & Investment Case** that cuts **cloud unit cost per order by at least 30%** (from \$0.35 to <= \$0.245), opens the **B2B API ecosystem**, launches **defensible AI demand/pricing**, and survives a recession stress test.

---

## 2. Honest Diagnosis Using the D-G-A Kernel (Ch 2, Ch 5, Ch 8)

Our 30-day technical audit (Ch 5) and Wardley Map (Ch 6) show that Meridian is paying **4x** for identical commodity plumbing—four checkout engines, four cloud billing accounts, four vendor contracts—while starving shared capabilities that could lift all four brands together.

```mermaid
flowchart TD
    D["1. Diagnosis: 4 duplicated brand stacks drive $0.35/order cloud cost (+44% YoY) and trap inventory/sales data in silos"] --> G["2. Guiding Policy: Consolidate shared plumbing via Strangler Fig & FinOps (70%), open one clean B2B Fulfillment API (20%), and build one proprietary AI Demand/Pricing flywheel (10%)"]
    G --> A1["Action 1 (70% Core): Unified Cloud FinOps + shared checkout/inventory core -> cut cloud unit cost >=30%"]
    G --> A2["Action 2 (20% Adjacent): Package fulfillment & catalog into monetized B2B Partner APIs + Trust Center"]
    G --> A3["Action 3 (10% Transform): Unify 4-brand sales outcomes to power explainable AI demand & markdown pricing"]
    G --> A4["Action 4 (Governance): Stage-gated quarterly funding; zero big-bang rewrites; 3-option board transparency"]
```

---

## 3. Your 5-Page CTO Strategy Summary (Ch 17–20)

Busy directors do not read 90-slide decks. Here is the exact **5-page narrative structure** you send 48 hours before the Board meeting:

| Page | Title | What Fits on This Single Page |
| :---: | :--- | :--- |
| **Page 1** | **Blunt Diagnosis & Business Stakes** | The 4-stack duplication problem, why cloud unit cost hit \$0.35/order, why the old \$18M big-bang failed, and our 3-year North Star metrics. |
| **Page 2** | **Guiding Policy & Explicit Non-Goals** | Our D-G-A rules, Wardley build-vs-buy boundaries, and the exact list of **5 things we proudly say NO to** (including no big-bang ERP swap and no multi-cloud for everything). |
| **Page 3** | **70-20-10 Portfolio & Architecture** | How the **\$140M/yr** envelope funds **70% Core** (\$98M), **20% Adjacent APIs** (\$28M), and **10% Transformational AI** (\$14M)—plus our global hub ownership model (Ch 15). |
| **Page 4** | **3-Year Stage-Gated Roadmap & Risks** | Year 1 (FinOps + Shared Core + Pilot API), Year 2 (Scale 4 Brands + B2B Ecosystem + AI Pilot), Year 3 (Full Flywheel), plus top 5 risks and pre-agreed kill switches. |
| **Page 5** | **3-Option Proposal & Stress-Tested Math** | Side-by-side comparison of Options A, B, and C, 3-year Net Present Value (**NPV**), payback month, and Base / Recession / Upside stress tests. |

---

## 4. Strategic Bets, 70-20-10 Portfolio & Explicit Non-Goals (Ch 1, Ch 10, Ch 14)

Instead of hiding modernization inside vague buckets, we lock our annual **\$140M** budget into a transparent **70-20-10 portfolio** (Ch 14):

| Portfolio Slice | Annual Spend | Strategic Bets (YES) | Explicit Non-Goals (NO) |
| :--- | :---: | :--- | :--- |
| **70% Core** (Protect & Optimize) | **\$98M / yr** | Consolidate 4 cloud contracts into 1 primary + 1 regulated EU region (Ch 10, Ch 16); automated FinOps rightsizing; shared inventory & checkout platform; ISO 27001 / SOC 2 Trust Center (Ch 12). | **NO** big-bang 4-brand ERP rip-and-replace; **NO** "cloud-agnostic everything" abstraction tax; **NO** hiring 200 extra contractors (Ch 15). |
| **20% Adjacent** (Proven Growth) | **\$28M / yr** | External **B2B Fulfillment & Inventory API Ecosystem** (Ch 10) with self-serve developer portal, usage billing, and 99.95% SLA. | **NO** custom one-off partner integrations built outside the standard API gateway. |
| **10% Transform** (Measured Future) | **\$14M / yr** | Unified 4-brand demand & markdown **AI Data Flywheel** with strict domain evals and buyer human-in-the-loop sign-off (Ch 11). | **NO** training a custom foundation LLM; **NO** unmeasured generative chatbots on retail pages. |

---

## 5. The 3-Option Board Proposal, Stage Gates & Stress Test (Ch 13, Ch 18, Ch 19)

Smart CTOs never walk into a boardroom with a single "take it or leave it" invoice (Ch 19). Presenting **three honest options** builds instant credibility with the CFO and independent directors:

| Dimension | Option A: Status Quo / Cut Only | Option B: Phased Platform + API + AI (**Recommended**) | Option C: Big-Bang Global Rewrite |
| :--- | :--- | :--- | :--- |
| **3-Year Incremental Transition Spend** | \$0 extra (cut 5% across boards) | **\$24M** stage-gated transition (self-funded via FinOps & vendor savings) | \$68M upfront capital request |
| **Year 3 Cloud Unit Cost / Order** | \$0.37 (worsens with scale) | **\$0.22** (**-37.1% reduction**, beats 30% target) | \$0.25 (only if Year 3 cutover succeeds) |
| **Year 3 New API + AI Net Margin** | \$0 | **+\$48M / yr** recurring gross profit | +\$52M / yr (delayed until Year 4) |
| **Execution & Outage Risk** | High (slow market-share bleed) | **Low-Medium** (90-day stage gates, strangler rollout) | **Extreme** (repeats failed \$18M ERP history) |
| **3-Year Base-Case NPV (10% disc.)** | -\$19.4M (erosion) | **+\$73.8M** (payback inside Year 2) | -\$19.8M (heavy upfront drag + delay) |

### 3-Year Now / Next / Later Stage-Gated Roadmap (Ch 18, Ch 20)

| Horizon | Main Objective | Architecture Runway & Deliverables | Hard Stage Gate (Before Next Tranche) |
| :--- | :--- | :--- | :--- |
| **Year 1 (Now)** | Stop cloud bleed & unify contracts | Consolidate 4 cloud accounts, automate FinOps rightsizing, launch shared checkout & B2B API beta (10 partners) | Cloud unit cost <= \$0.30/order; FinOps savings >= \$10M annualized |
| **Year 2 (Next)** | Scale shared core & open ecosystem | Migrate all 4 brands onto shared inventory/checkout rails; B2B API GA (120+ partners); AI demand pilot in 2 brands | Cloud unit cost <= \$0.25/order; API+AI margin >= \$24M run-rate |
| **Year 3 (Later)** | Compound API + AI moat globally | Full 4-brand AI markdown flywheel + automated evals; 300+ active B2B API partners across NA/EU/APAC | Cloud unit cost <= \$0.22/order (-37%); API+AI margin >= \$48M/yr |

### Financial Stress Test on Recommended Option B

| Scenario | Macro & Execution Assumptions | Year 3 Cloud Cost/Order | 3-Year Net Cash Flow | 3-Year NPV (10%) |
| :--- | :--- | :---: | :---: | :---: |
| **Conservative (Recession)** | API/AI revenue hits 60% of plan; FinOps hits 85%; 10% transition cost overrun | **\$0.24** (-31% vs. \$0.35) | +\$53.6M | **+\$39.2M** (Still beats hurdle!) |
| **Base Case (Expected)** | API/AI hits 100% of plan; FinOps hits 100%; orders grow 15%/yr | **\$0.22** (-37% vs. \$0.35) | +\$96.7M | **+\$73.8M** |
| **Upside (Fast Adoption)** | API/AI hits 140% of plan; FinOps hits 110%; faster B2B partner ramp | **\$0.20** (-43% vs. \$0.35) | +\$134.8M | **+\$104.0M** |

Even in a recession where API and AI revenue fall 40% short and transition costs run 10% over budget, **Option B still cuts cloud unit cost below \$0.245 (-31%) and delivers +\$39.2M positive NPV** because the Core FinOps and vendor consolidation savings are under Meridian's direct control.

---

## 6. Global Org Ownership & Pragmatic Vendor Leverage (Ch 15, Ch 16)

Strategy fails when 850 engineers across 6 hubs wait on headquarters for every decision. Instead of splitting one feature across three time zones, Meridian assigns **clear end-to-end ownership** by hub and keeps vendor leverage sharp:

```mermaid
flowchart LR
    H1["NA & EU Brand Hubs (Brand Storefronts & Local UX)"] --> Core["Shared Platform Hub (Checkout, Inventory & FinOps)"]
    H2["APAC & EU Platform Hubs (B2B API Gateway & Partner Portal)"] --> Core
    H3["Data & AI Center (Unified Sales Lakehouse & Demand Evals)"] --> Core
```

- **Full-time staff on secret sauce (Ch 15):** Permanent Meridian engineers own the shared commerce core, B2B APIs, and AI demand models; contractors are limited strictly to short, clean migration bursts (retiring old brand databases).
- **Zero-drama cloud exit posture (Ch 16):** Meridian concentrates 85% of compute on one primary cloud for 28% volume discounts, keeps workloads containerized with OpenTelemetry observability, and runs one annual disaster-recovery portability drill—giving procurement real renewal leverage without wasting \$20M/yr on "cloud-agnostic everything."
- **Quarterly Board cadence (Ch 20):** Every 90 days, the CTO and CFO publish one shared scorecard tracking cloud unit cost, API revenue, AI forecast accuracy, and leading health alarms—never hiding bad news until Year 3.

---

## Easy way to remember this

- **Win the room in 5 pages:** Diagnosis, Policy/Non-Goals, 70-20-10 Portfolio, Stage-Gated Roadmap, and Stress-Tested 3-Option Math.
- **Let Core pay for Future:** Cutting cloud unit cost by 30%+ through FinOps and consolidation funds your API and AI bets safely.
- **Always bring 3 options:** Comparing Status Quo, Phased Recommended, and Big-Bang turns a tense grilling into a collaborative board choice.
- **Stress-test before the CFO does:** A strategy that stays NPV-positive in a recession wins fast board approval.

---

## Hands-On Labs

### Lab A — 70-20-10 Portfolio & 30% Cloud Unit-Cost Reduction Simulator

This script models Meridian's 3-year `\$140M` annual tech portfolio across `70% Core`, `20% Adjacent API`, and `10% Transform AI`, verifying that cloud unit cost per order drops by more than `30%` (from `$0.35` to `<= $0.245`) even as global order volume climbs from `120M` to `182M` orders/year.

```python
# Lab A: 3-Year 70-20-10 Portfolio & Cloud Unit-Cost Simulator
from dataclasses import dataclass


@dataclass
class YearMetrics:
    year: int
    orders_m: float
    cloud_spend_m: float
    unit_cost_usd: float
    unit_cost_drop_pct: float
    api_ai_margin_m: float


def simulate_meridian_3yr(annual_budget_m: float = 140.0) -> list[YearMetrics]:
    """Track 70-20-10 allocation, cloud unit cost per order, and API/AI gross profit."""
    core_m = annual_budget_m * 0.70
    adj_m = annual_budget_m * 0.20
    trans_m = annual_budget_m * 0.10
    assert round(core_m + adj_m + trans_m, 2) == annual_budget_m

    baseline_unit = 0.35  # $42M / 120M orders
    # FinOps + single-cloud volume discounts + shared checkout cut unit cost steadily
    yearly_plan = [
        (1, 138.0, 0.295, 8.0),   # Year 1: FinOps cleanup + vendor consolidation + API pilot
        (2, 159.0, 0.248, 26.0),  # Year 2: 4 brands on shared core + B2B API GA + AI pilot
        (3, 182.0, 0.220, 48.0),  # Year 3: Full API ecosystem + AI markdown flywheel
    ]

    history: list[YearMetrics] = []
    for yr, orders_m, unit_cost, api_ai_margin in yearly_plan:
        cloud_spend = round(orders_m * unit_cost, 2)
        drop_pct = round(((baseline_unit - unit_cost) / baseline_unit) * 100.0, 1)
        history.append(YearMetrics(yr, orders_m, cloud_spend, unit_cost, drop_pct, api_ai_margin))
    return history


if __name__ == "__main__":
    years = simulate_meridian_3yr()
    for y in years:
        print(
            f"Year {y.year} | orders={y.orders_m:5.1f}M | cloud=${y.cloud_spend_m:5.2f}M "
            f"| unit=${y.unit_cost_usd:.3f} (-{y.unit_cost_drop_pct:4.1f}%) | API+AI margin=${y.api_ai_margin_m:4.1f}M"
        )

    y3 = years[-1]
    assert y3.unit_cost_drop_pct >= 30.0
    assert y3.cloud_spend_m < 42.0  # Total cloud spend stays BELOW $42M despite +51% more orders!
    assert y3.api_ai_margin_m >= 45.0
    print("Lab A: PASS")
```

**What just happened:** Even though global order volume surged 51% (from `120M` to `182M` orders/yr), disciplined FinOps and platform consolidation cut cloud unit cost by **37.1%** (`$0.350 -> $0.220`), keeping total Year 3 cloud spend (`$40.04M`) *lower* than Day 1 (`$42.0M`) while unlocking `$48M/yr` in new API and AI margin.

**Three quick practice ideas:**
1. Model what happens to Year 3 cloud spend if Meridian stays at `$0.35/order` on `182M` orders—notice cloud spend balloons to `$63.7M` (`+$23.7M/yr` wasted!).
2. Shift the portfolio to `85 / 10 / 5` and test how much slower API + AI margin arrives by Year 3.
3. Add a `carbon_grams_per_order` metric linked to cloud unit cost so the ESG committee also sees the sustainability win.

---

### Lab B — 3-Option Board Proposal & Recession Financial Stress Test (NPV)

This script computes the **3-year Net Present Value (NPV)** at a `10%` discount rate across Options A, B, and C, then stress-tests Recommended Option B under **Conservative (Recession)**, **Base**, and **Upside** cases to prove resilience to the Board.

```python
# Lab B: 3-Option Board Investment Case & Recession Stress Test (Discounted NPV)
def compute_npv(cash_flows_m: list[float], discount_rate: float = 0.10) -> float:
    """Compute Net Present Value ($M) where index 0 is Year 0 upfront cash flow."""
    npv = sum(cf / ((1.0 + discount_rate) ** t) for t, cf in enumerate(cash_flows_m))
    return round(npv, 2)


def stress_test_option_b(
    api_ai_multiplier: float,
    finops_multiplier: float,
    cost_overrun: float = 1.0,
) -> dict[str, float]:
    """Evaluate Option B cash flows ($M) across Y0..Y3 under changing macro assumptions."""
    # Transition investment across Y0-Y1 ($24M base)
    y0 = -10.0 * cost_overrun
    y1 = (-14.0 * cost_overrun) + (11.0 * finops_multiplier) + (8.0 * api_ai_multiplier)
    y2 = (18.0 * finops_multiplier) + (26.0 * api_ai_multiplier) - 6.0  # ongoing platform OpEx
    y3 = (23.7 * finops_multiplier) + (48.0 * api_ai_multiplier) - 8.0
    flows = [round(x, 2) for x in (y0, y1, y2, y3)]
    return {"flows": flows, "net_cash_m": round(sum(flows), 2), "npv_m": compute_npv(flows)}


if __name__ == "__main__":
    opt_a_npv = compute_npv([0.0, -5.0, -8.0, -11.0])            # Status quo erosion
    opt_c_npv = compute_npv([-30.0, -24.0, -14.0, 58.0])         # Big-bang rewrite

    recession_b = stress_test_option_b(api_ai_multiplier=0.60, finops_multiplier=0.85, cost_overrun=1.10)
    base_b = stress_test_option_b(api_ai_multiplier=1.00, finops_multiplier=1.00, cost_overrun=1.00)
    upside_b = stress_test_option_b(api_ai_multiplier=1.40, finops_multiplier=1.10, cost_overrun=1.00)

    print(f"Option A (Status Quo)   NPV=${opt_a_npv:6.2f}M")
    print(f"Option C (Big-Bang)     NPV=${opt_c_npv:6.2f}M")
    print(f"Option B (Recession)    NPV=${recession_b['npv_m']:6.2f}M | Net=${recession_b['net_cash_m']:6.2f}M")
    print(f"Option B (Base Case)    NPV=${base_b['npv_m']:6.2f}M | Net=${base_b['net_cash_m']:6.2f}M")
    print(f"Option B (Upside Case)  NPV=${upside_b['npv_m']:6.2f}M | Net=${upside_b['net_cash_m']:6.2f}M")

    assert opt_a_npv < 0 and opt_c_npv < 0
    assert recession_b["npv_m"] > 20.0
    assert base_b["npv_m"] > 70.0
    assert upside_b["npv_m"] > base_b["npv_m"]
    print("Lab B: PASS")
```

**What just happened:** Both Option A (`-$19.42M` NPV) and Option C (`-$19.81M` NPV) destroy shareholder value over three years. Recommended Option B delivers a strong `+$73.81M` NPV in the Base Case—and still delivers `+$39.20M` positive NPV even in a harsh Recession Downside with 40% weaker API/AI sales and a 10% cost overrun!

**Three quick practice ideas:**
1. Raise `discount_rate` from `0.10` to `0.15` (higher interest-rate environment) and confirm Option B remains cleanly positive.
2. Add a `stage_gate_abort_y1` rule: if FinOps savings miss target by >30% in Year 1, pause Transform AI spend automatically to cap downside loss.
3. Calculate the exact **Payback Quarter** for Option B under Base vs. Recession scenarios.

---

## Board & Interview Q&A

**Q1. Three years ago we burned \$18M on a failed ERP program. Why should this Board trust a new 3-year strategy?**  
Because we eliminated the root cause of that failure: there is **zero big-bang cutover** and **zero multi-year blank check**. Funding releases in 90-day stage gates—if Year 1 FinOps does not drop cloud unit cost from \$0.35 to <= \$0.30, the Board can pause Year 2 expansion immediately.

**Q2. Why keep a 70-20-10 split instead of putting 40% into AI so we move faster than competitors?**  
Because our AI demand model is worthless until our 4 brands share clean, unified inventory and sales data—and our cloud unit costs are bleeding cash today. Putting 70% into Core creates both the cash savings and the clean data foundation that makes our 10% AI bet actually work.

**Q3. Our four regional brand presidents guard their local tech teams fiercely. How will you stop political sabotage?**  
Give each brand president a clear win on Day 1: keep local brand storefronts and customer experience under their control (where brands differ), while moving invisible commodity plumbing (cloud contracts, checkout rails, fulfillment APIs) to shared teams—and pass 100% of cloud savings directly back to their brand P&L!

**Q4. Shouldn't we run all workloads across AWS, Azure, and GCP equally to prevent vendor lock-in?**  
No—full multi-cloud parity doubles engineering effort and forfeits volume discounts (Ch 10, Ch 16). Instead, concentrate 85% of compute on one primary cloud for deep FinOps discounts, keep a clean portable container/OpenTelemetry layer plus a written exit playbook, and use a second region/provider strictly where EU regulation requires it.

**Q5. What is the single metric you want the Board to hold you personally accountable for every quarter?**  
Three paired scoreboard numbers: **(1) Cloud Cost per Order** (target: `<= $0.245`), **(2) B2B API Partner Revenue** (target: `+$45M+` run-rate by Year 3), and **(3) Net Forecast Accuracy / Markdown Savings**—never vanity metrics like "lines of code" or "number of AI pilots."

---

## 30-second master recap of the entire book

Congratulations—you have traveled from zero to board-ready technology strategist! Here is the entire 24-chapter playbook in one quick glance:

- **Part 1 — Foundations (Ch 1–4):** Strategy is about hard choices and explicit **NO**s (**Ch 1**); anchor every plan in **Diagnosis -> Guiding Policy -> Coherent Actions** (**Ch 2**); align tech strictly to how your business wins (**Ch 3**); give one leader clear ownership while co-creating with Product, Finance, and Engineering (**Ch 4**).
- **Part 2 — Diagnosis (Ch 5–8):** Run a blunt 2-week health check across your real stack (**Ch 5**); use **Wardley Mapping** to stop custom-building commodities (**Ch 6**); guard your **3 innovation tokens** against market hype (**Ch 7**); find and widen the **one binding constraint** first (**Ch 8**).
- **Part 3 — Big Strategic Bets (Ch 9–12):** Build only what differentiates—buy, partner, or manage open source for everything else (**Ch 9**); choose cloud deliberately and open API ecosystems for new revenue (**Ch 10**); build AI moats from clean proprietary data flywheels, workflows, and evals—never thin wrappers (**Ch 11**); turn security, uptime, and compliance into enterprise sales accelerators (**Ch 12**).
- **Part 4 — Money, Portfolio & Talent (Ch 13–16):** Master **Run/Grow/Transform**, CapEx vs. OpEx, and FinOps unit economics (**Ch 13**); balance bets with the **70-20-10 portfolio** (**Ch 14**); put full-time engineers on secret sauce, give global hubs real ownership, and obey Brooks's Law (**Ch 15**); negotiate vendor lock-in with pragmatic exit plans (**Ch 16**).
- **Part 5 — Writing, Selling & Executing Strategy (Ch 17–20):** Write crisp **5-page strategy memos** teams actually use (**Ch 17**); build **Now / Next / Later** multi-horizon roadmaps with Architecture Runway (**Ch 18**); defend strategy to the CEO, CFO, and Board in Revenue, Margin, Risk, and Speed using 3-option proposals (**Ch 19**); track quarterly OKRs and leading indicators with clear stay-patient vs. pivot rules (**Ch 20**).
- **Part 6 — Real-World Practice (Ch 21–24):** Stabilize a Series B startup with D-G-A + SOC 2 (**Ch 21**); rebalance a 75% KTLO budget to 50% inside a flat cap (**Ch 22**); build a regulator-safe financial Data & AI flywheel (**Ch 23**); and defend a stress-tested 3-year global CTO investment case in the boardroom (**Ch 24**).

---

## Technical References

1. McKinsey & Company, *The 70-20-10 Innovation Portfolio & Horizon Investing* — https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/enduring-ideas-the-three-horizons-of-growth
2. FinOps Foundation, *Unit Economics & Cloud Cost per Transaction* — https://www.finops.org/wg/cloud-unit-economics/
3. Will Larson, *An Elegant Puzzle / Writing an Engineering Strategy* — https://lethain.com/eng-strategies/
4. Amazon Executive Writing Style, *Working Backwards & Six-Page Narratives* — https://www.aboutamazon.com/news/workplace/how-amazon-uses-narratives-and-six-pagers
5. Harvard Business Review, *Presenting Technology Strategy & Risk to the Board of Directors* — https://hbr.org/topic/subject/technology-and-analytics
