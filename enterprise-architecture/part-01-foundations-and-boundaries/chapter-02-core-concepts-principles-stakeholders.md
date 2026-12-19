# Chapter 2 — Core EA Concepts, Principles, and Stakeholders

*Enterprise Architecture: From Zero to Expert · Part 1 — Foundations and Boundaries of Enterprise Architecture*  
**Bhawani Shanker**

> **Where we are:** Step 2 of 34 · Previously: What EA is and the B-D-A-T pillars · Now: Everyday EA words, rules, and people · Next: The boundaries of architecture roles  
> **One-sentence big idea:** Every Enterprise Architecture plan is built from four simple pieces: maps of today and tomorrow, reusable building blocks, honest rules with trade-offs, and tailored views for the people who care.

---

## 1. Why Learn the Basic Words First?

Before we compare different architect job titles in Chapter 3, we need four simple building words that every architect uses every week. None of them are complicated, even though textbooks sometimes dress them up in fancy names.

Think of renovating an old house into a modern home while your family still lives inside it. You need four things:

1. **Three Maps:** What the house looks like today, what you want it to look like in two years, and the safe step-by-step phases in between.
2. **Building Blocks:** Knowing *what* you need (a heating system) before picking *which brand* to buy (a specific heat pump).
3. **House Rules (Principles):** Clear rules everyone agrees on before buying materials ("safety beats speed").
4. **Tailored Pictures (Views):** The plumber needs a pipe map, the bank needs a budget sheet, and your kids just want to see their new bedroom.

Let us unpack each of the four pieces in plain English.

---

## 2. The Three Maps: As-Is, To-Be, and Transition States

Companies rarely shut down for two years to rebuild everything from scratch. They have to upgrade while keeping customers happy every single day. That is why EA always uses **three maps**:

- **As-Is Architecture (Baseline / Today):** An honest map of how the company actually works right now—including messy spreadsheets, old servers, and slow manual steps. Never draw how you *wish* today looked; draw the truth.
- **To-Be Architecture (Target / Future Goal):** A clear picture of how the company should work 2 to 5 years from now to hit its business goals.
- **Transition States (Safe Stepping Stones):** Working mid-way milestones between Today and Tomorrow. Each step must deliver real business value and keep the lights on if budgets pause halfway.

```mermaid
flowchart LR
    ASIS["As-Is (Today: 3 separate customer apps)"]
    T1["Transition 1 (Shared login + read-only sync)"]
    T2["Transition 2 (Move small brand to new CRM)"]
    TOBE["To-Be (Tomorrow: 1 unified customer platform)"]

    ASIS -->|"Months 1-6"| T1
    T1 -->|"Months 7-12"| T2
    T2 -->|"Months 13-18"| TOBE
```

Think of crossing a wide river. You do not jump 50 feet in one leap and hope for the best. You place sturdy stepping stones (**Transition States**) so you are standing on dry rock at every step.

---

## 3. Building Blocks: What We Need vs. What We Buy

Enterprise Architecture separates *what capability we need* from *which vendor product we pick*. Official guides call these **ABBs** and **SBBs**, which sound intimidating until you translate them:

- **Architecture Building Block (ABB) = What we need (the blank slot).** It describes a job or function without naming a brand. *Example:* "Customer Login Service," "Payment Processor," or "Document Storage."
- **Solution Building Block (SBB) = What we buy or build (the real product).** It is the concrete software, vendor, or custom service that fills that slot. *Example:* "Okta," "Stripe," or "Amazon S3."

Think of it like LEGO or kitchen appliances. The kitchen blueprint says **"Refrigerator Slot: 36 inches wide, 120V power"** (that is the **ABB**). At the store, you choose **"Brand X Fridge Model 500"** (that is the **SBB**).

Why separate them? Because your needs stay stable for 10 years, while products and vendors change every 3 years. If a vendor triples its price, you can swap out the **SBB** without redesigning your entire company blueprint.

```mermaid
flowchart LR
    subgraph BLUEPRINT["Stable Blueprint (ABBs — What We Need)"]
        ABB1["Single Sign-On Login"]
        ABB2["Card Payments"]
        ABB3["Cloud File Storage"]
    end

    subgraph TODAY["Today's Vendors (As-Is SBBs)"]
        S1["LegacyAuth"]
        S2["OldPay"]
        S3["OnPremNAS"]
    end

    subgraph TOMORROW["Tomorrow's Vendors (To-Be SBBs)"]
        N1["CloudSSO"]
        N2["ModernPay"]
        N3["ObjectCloud"]
    end

    ABB1 -.-> S1
    ABB2 -.-> S2
    ABB3 -.-> S3
    S1 -->|"Swap cleanly"| N1
    S2 -->|"Swap cleanly"| N2
    S3 -->|"Swap cleanly"| N3
```

| Architecture Building Block (ABB — *What we need*) | Solution Building Block (SBB — *What we buy/build*) |
|---|---|
| Single Sign-On Login | Okta or Microsoft Entra ID |
| Online Card Payments | Stripe or Adyen |
| Customer Database (CRM) | Salesforce or HubSpot |
| Cloud File Storage | Amazon S3 or Google Cloud Storage |

---

## 4. Architecture Principles: Honest Rules, Not Empty Slogans

An **Architecture Principle** is a short, lasting rule that helps teams make tough choices without calling a committee meeting every week.

The secret test of a real principle is simple: **Can a smart person reasonably disagree with it?**

- **Useless slogan:** *"Our systems should be fast, secure, reliable, and cheap."* Nobody disagrees with that, so it helps nobody decide what to do when "fast" conflicts with "cheap."
- **Useful principle:** *"Buy Before Build for everyday tools."* Here, someone might disagree (engineers often love building custom tools). That proves the rule actually settles arguments!

Every good principle has **4 plain parts**:

1. **Name:** Short, memorable label (*"Buy Before Build"*).
2. **Rule (Statement):** What teams must do (*"Use off-the-shelf software for non-unique jobs like payroll and email; write custom code only where we beat competitors"*).
3. **Why (Rationale):** The business reason (*"Our engineering hours are scarce and should go into features customers actually pay us for"*).
4. **Trade-off (Implications):** The honest price we accept (*"We must adapt our internal process to fit the vendor tool instead of demanding heavy customizations"*).

If a principle hides the **Trade-off**, teams will ignore it the moment it gets inconvenient.

| Useless Slogan (Avoid!) | Useful 4-Part Principle (Use This!) | Honest Trade-Off Accepted |
|---|---|---|
| *"Always pick the best tech."* | **Buy Before Build:** Buy off-the-shelf software for standard jobs like HR and payroll. | We accept vendor workflows instead of heavy custom tweaks. |
| *"Keep our data super clean."* | **One Trusted Owner per Record:** Every core record (like Customer) has one master app. | Other apps must read from that master app instead of keeping private copies. |
| *"Be modern and cloud-ready."* | **Cloud First for New Apps:** New apps launch in managed cloud services by default. | Teams must learn cloud cost control and cannot buy private closet servers. |

---

## 5. Stakeholders, Concerns, and Views

A **Stakeholder** is any person or group affected by how the company runs—the CEO, CFO, CTO, CISO (security chief), Product Managers, Engineers, and Auditors. Each stakeholder has different **Concerns** (the questions that keep them awake at night).

The biggest rookie mistake in EA is showing one giant, cluttered diagram to everyone. A CEO does not care about database table names, and a software engineer cannot code from a high-level pie chart.

Instead, EA keeps **one shared truth** in the middle and creates simple, tailored **Views** (custom pictures) for each audience—just like Google Maps shows traffic to drivers, bike lanes to cyclists, and bus stops to commuters, all from the same underlying map.

```mermaid
flowchart TD
    MODEL["One Shared Company Blueprint (Single Source of Truth)"]

    MODEL --> V1["CEO View (Growth goals & market speed)"]
    MODEL --> V2["CFO View (Annual costs & duplicate spend)"]
    MODEL --> V3["CISO & Auditor View (Data privacy & locks)"]
    MODEL --> V4["CTO & Engineer View (Apps, APIs & cloud tech)"]
    MODEL --> V5["Product View (Customer steps & launch speed)"]
```

| Stakeholder | Their Main Concern (What keeps them up at night) | Best Simple View to Show Them |
|---|---|---|
| **CEO** | "Can we launch new products faster than rivals?" | 1-page business capability map & strategy roadmap |
| **CFO** | "Where is our tech budget going, and what is wasted?" | Cost heatmap showing duplicate apps and savings |
| **CTO** | "Will our tech stack scale cleanly for 5 years?" | Target platform & integration roadmap |
| **CISO** | "Where is sensitive customer data, and who can touch it?" | Data-flow and security-zone map |
| **Product Manager** | "Which systems slow down our customer journey?" | Customer journey linked to backing apps |
| **Software Engineer** | "Which APIs and standards should my service use?" | Clean service boundaries and approved building blocks |
| **Auditor** | "Can you prove we follow privacy and finance laws?" | Traceable log of decisions, data owners, and controls |

---

## Easy way to remember this

Remember the **4-Piece EA Starter Kit** using **"M-B-P-V" (Maps, Blocks, Principles, Views)**:

> 1. **M**aps — **As-Is** (today) → **Transitions** (stepping stones) → **To-Be** (tomorrow).
> 2. **B**locks — **ABB** (*what we need*) vs. **SBB** (*what we buy or build*).
> 3. **P**rinciples — Name + Rule + Why + **Honest Trade-off** (never empty slogans!).
> 4. **V**iews — One shared truth, different simple pictures for each stakeholder.

---

## Hands-on labs (Python 3)

Run both labs with standard Python 3 to practice building-block mapping and principle quality checks.

### Lab 2A — Swapping a Vendor (SBB) Without Breaking the Blueprint (ABB)

Notice how the business blueprint only references **ABBs** (needs). We can swap a vendor **SBB** cleanly and check the cost change in seconds.

```python
# Lab 2A: Separating Architecture Building Blocks (ABB) from Solution Building Blocks (SBB)


def calculate_annual_cost(required_abbs: list[str], sbb_choices: dict[str, dict]) -> int:
    """Sum the annual cost of the chosen SBB for every required ABB."""
    total = 0
    for abb in required_abbs:
        assert abb in sbb_choices, f"Missing SBB for required ABB: {abb}"
        total += sbb_choices[abb]["annual_cost_usd"]
    return total


def main() -> None:
    # Stable company blueprint: what we need (ABBs)
    blueprint_abbs = ["Single Sign-On", "Card Payments", "Cloud Storage"]

    # Today's chosen products (As-Is SBBs)
    as_is_sbbs = {
        "Single Sign-On": {"product": "LegacyAuth", "annual_cost_usd": 90000},
        "Card Payments": {"product": "OldPay", "annual_cost_usd": 110000},
        "Cloud Storage": {"product": "OnPremNAS", "annual_cost_usd": 80000},
    }

    # Tomorrow's chosen products (To-Be SBBs) — same blueprint, better products
    to_be_sbbs = {
        "Single Sign-On": {"product": "CloudSSO", "annual_cost_usd": 65000},
        "Card Payments": {"product": "ModernPay", "annual_cost_usd": 95000},
        "Cloud Storage": {"product": "ObjectCloud", "annual_cost_usd": 40000},
    }

    as_is_cost = calculate_annual_cost(blueprint_abbs, as_is_sbbs)
    to_be_cost = calculate_annual_cost(blueprint_abbs, to_be_sbbs)
    savings = as_is_cost - to_be_cost

    print(f"As-Is annual cost : ${as_is_cost:,}")
    print(f"To-Be annual cost : ${to_be_cost:,}")
    print(f"Annual savings    : ${savings:,}")

    assert as_is_cost == 280000
    assert to_be_cost == 200000
    assert savings == 80000
    print("Lab 2A: PASS")


if __name__ == "__main__":
    main()
```

**What this shows:** Keeping the blueprint written in **ABBs** makes vendor upgrades simple to compare, price, and execute without rewriting the whole plan.

### Lab 2B — Principle Linter: Catching Empty Slogans vs. Useful Rules

This small script checks whether a written Architecture Principle has all 4 required parts and flags weak buzzword slogans that avoid stating a real trade-off.

```python
# Lab 2B: Checking whether an Architecture Principle is complete and actionable

REQUIRED_PARTS = ("name", "rule", "why", "trade_off")
VAGUE_BUZZWORDS = ("world-class", "best-in-class", "always fast and cheap")


def check_principle(principle: dict[str, str]) -> list[str]:
    """Return a list of problems found in a principle definition."""
    issues: list[str] = []
    for part in REQUIRED_PARTS:
        text = principle.get(part, "").strip()
        if not text:
            issues.append(f"Missing '{part}'")

    combined = " ".join(principle.values()).lower()
    for word in VAGUE_BUZZWORDS:
        if word in combined:
            issues.append(f"Contains vague slogan: '{word}'")
    return issues


def main() -> None:
    good_principle = {
        "name": "Buy Before Build",
        "rule": "Buy SaaS tools for everyday jobs like payroll and HR.",
        "why": "Save engineering hours for customer-facing products.",
        "trade_off": "Teams must accept vendor workflows instead of heavy custom tweaks.",
    }

    bad_principle = {
        "name": "Be Great",
        "rule": "Build world-class apps that are always fast and cheap.",
        "why": "Everyone likes great apps.",
        "trade_off": "",
    }

    good_issues = check_principle(good_principle)
    bad_issues = check_principle(bad_principle)

    print("Good principle issues:", good_issues)
    print("Bad principle issues :", bad_issues)

    assert good_issues == []
    assert "Missing 'trade_off'" in bad_issues
    assert "Contains vague slogan: 'world-class'" in bad_issues
    print("Lab 2B: PASS")


if __name__ == "__main__":
    main()
```

**What this shows:** A clear rule always names the **trade-off** you are willing to pay. If there is no trade-off, it is just a poster slogan.

### 3 quick practice ideas

1. Write one **4-part Architecture Principle** for a small coffee shop (e.g., *"One Shared Menu Across All Stores"*), making sure to name an honest trade-off.
2. In Lab 2A, add a Transition State where only `Cloud Storage` is swapped first, and print the savings at that stepping stone.
3. Pick one stakeholder from Section 5 (like a CFO or CISO) and list two details you should *hide* from their view so it stays crystal clear.

---

## Review and interview questions

1. **Q: Why do we need Transition States instead of jumping straight from As-Is to To-Be?**  
   **A:** A big-bang jump takes years, carries huge risk, and delivers zero value until the very end. Transition States give the company safe, working milestones every few months.

2. **Q: Explain ABB vs. SBB using an everyday example.**  
   **A:** An ABB (*Architecture Building Block*) is the blank need, like "we need a car that seats five." An SBB (*Solution Building Block*) is the exact product you buy, like "a blue 2026 Toyota Camry."

3. **Q: How can you tell the difference between a real Architecture Principle and a useless slogan?**  
   **A:** A real principle states an honest trade-off that someone reasonable could disagree with (like "Buy Before Build"). A slogan says something nobody disagrees with (like "Be reliable and cheap") and settles zero debates.

4. **Q: Why shouldn't an Enterprise Architect show the same detailed system diagram to the CEO and to a backend engineer?**  
   **A:** Each stakeholder has different concerns. The CEO needs to see business goals, speed, and cost; the engineer needs clear service boundaries and technical rules. Tailored views from one shared blueprint keep everyone aligned without drowning anyone in clutter.

5. **Q: What happens if a company skips drawing an honest As-Is map?**  
   **A:** Teams build plans based on wishful thinking, get surprised by hidden legacy dependencies mid-project, and blow past budgets and deadlines.

---

## 30-second chapter cheat sheet

- **Three Maps:** Always plan with **As-Is** (honest today), **Transition States** (safe stepping stones), and **To-Be** (clear future goal).
- **Building Blocks:** Separate **ABB** (*what we need*) from **SBB** (*what we buy or build*) so vendors can change without breaking the plan.
- **Principles:** Good rules have 4 parts—Name, Rule, Why, and **Trade-off**. No trade-off means it is just an empty slogan.
- **Stakeholders & Views:** Keep one shared blueprint, and show each stakeholder (CEO, CFO, CTO, CISO, Product, Engineers, Auditors) only the view that answers their questions.

**Next chapter — The Boundaries of Architecture Roles.**

---

## References

1. The Open Group, *The TOGAF® Standard, 10th Edition — Architecture Principles and Building Blocks* (2022).
2. ISO/IEC/IEEE 42010:2022, *Software, Systems and Enterprise — Architecture Description* (Stakeholders, Concerns, Viewpoints, and Views).
3. Martin Fowler, *Architecture Principles and Evolutionary Design* (martinfowler.com).
4. Nick Rozanski and Eoin Woods, *Software Systems Architecture: Working With Stakeholders Using Viewpoints and Perspectives*, 2nd ed. (Addison-Wesley, 2011).
5. Gregor Hohpe, *The Software Architect Elevator: Redefining the Architect's Role in the Digital Enterprise* (O'Reilly Media, 2020).
