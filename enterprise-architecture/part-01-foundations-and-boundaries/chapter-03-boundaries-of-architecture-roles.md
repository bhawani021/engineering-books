# Chapter 3 — The Boundaries of Architecture Roles

*Enterprise Architecture: From Zero to Expert · Part 1 — Foundations and Boundaries of Enterprise Architecture*  
**Bhawani Shanker**

> **Where we are:** Step 3 of 34 · Previously: Core EA concepts, principles, and stakeholders · Now: Who does what across the 7 architecture roles · Next: Boundaries with non-architecture teams  
> **One-sentence big idea:** Architecture is not one giant job—it is a zoom lens from the whole city down to a single room, and each architect owns a clear zoom level so decisions do not collide or fall through the cracks.

---

## 1. Why So Many People Have "Architect" in Their Job Title

Walk into any medium or large company and you will meet seven different people who all call themselves "Architect." Beginners often wonder why one person cannot just do all of it.

Think of building a modern city. You would never ask the **city planner** to also wire the light switches inside Bedroom #3 of Apartment 4B, and you would never ask the **electrician** to decide where to build the next highway. Each role works at a different **zoom level** or owns a different **specialty**.

Here is the everyday city map of all **7 architecture roles**:

1. **Enterprise Architect (EA) = The City Planner.** Zoomed all the way out. Connects business goals, multi-year roadmaps, shared rules, and all four B-D-A-T layers across the whole company.
2. **Domain Architect = The District Planner.** Owns one big neighborhood of the company—like *Payments*, *Retail Stores*, or *Supply Chain*—making sure every app inside that district fits together and follows city rules.
3. **Solution Architect (SA) = The Building Architect.** Owns one specific project or product launch (for example, *"Launch a new Buy-Now-Pay-Later feature"*). Combines existing apps, new services, and vendor tools into one workable end-to-end plan.
4. **Software / Application Architect = The Room & Interior Architect.** Zoomed inside one software app or microservice group. Decides code structure, frameworks, API shapes, and clean internal design.
5. **Cloud / Technical Architect = The Power Grid & Plumbing Engineer.** Designs the cloud accounts, networks, servers, reliability, backups, and infrastructure running underneath the apps.
6. **Data Architect = The City Water & Library Master.** Decides where trusted company data lives, how data flows safely into analytics, and which system holds the single source of truth.
7. **Security Architect = The Vault, Locks & Alarm Designer.** Designs login rules, encryption, network firewalls, and safety controls so attackers stay out and customer secrets stay safe.

```mermaid
flowchart TD
    EA["1. Enterprise Architect (Whole City: 3-5 yr roadmap & shared rules)"]
    DOM["2. Domain Architect (One District: e.g., Payments or Retail)"]
    SOL["3. Solution Architect (One Building: One project or product launch)"]
    APP["4. Software / App Architect (Inside Rooms: Code, APIs & app internals)"]

    CLOUD["5. Cloud / Tech Architect (Power & Plumbing: Cloud, networks & uptime)"]
    DATA["6. Data Architect (Water & Library: Trusted data & analytics flow)"]
    SEC["7. Security Architect (Vault & Locks: Identity, encryption & defense)"]

    EA -->|"Sets city guardrails for"| DOM
    DOM -->|"Guides district design for"| SOL
    SOL -->|"Hands app design to"| APP

    CLOUD -.->|"Cross-cutting tech foundation"| SOL
    DATA -.->|"Cross-cutting data truth"| SOL
    SEC -.->|"Cross-cutting safety rules"| SOL
```

Notice the clean split: the first four roles (**Enterprise → Domain → Solution → Software**) form a **zoom ladder** from widest to narrowest. The last three roles (**Cloud/Tech, Data, Security**) are **deep specialists** who partner across every zoom level.

---

## 2. Clear Boundaries: What Each Architect Owns vs. Does NOT Own

Most conflict between architects happens when two people think they own the same decision. This table draws the exact fence around every role.

| Role | City Analogy | Owns (Their Core Decisions) | Does NOT Own (Leave to Others) |
|---|---|---|---|
| **Enterprise Architect** | City Planner | Company-wide B-D-A-T blueprint, architecture principles, buy-vs-build standards, multi-year roadmap | Writing app code, picking a team's daily sprint tasks, configuring individual cloud firewalls |
| **Domain Architect** | District Planner | Target architecture for one business area (e.g., Payments), app boundaries inside that domain | Company-wide budget rules, low-level code inside one microservice |
| **Solution Architect** | Building Architect | End-to-end design of one initiative/project across apps, vendors, and teams; project trade-offs | Rewriting company-wide principles, managing developer HR, or writing every line of code |
| **Software / App Architect** | Room Designer | Internal code architecture, libraries, API contracts, testing and performance inside one app | Choosing company-wide ERP vendors or setting corporate cloud billing strategy |
| **Cloud / Tech Architect** | Power & Plumbing | Cloud landing zones, networking, scaling patterns, disaster recovery, infrastructure standards | Defining business product features or deciding customer pricing workflows |
| **Data Architect** | Water & Library | Enterprise data models, master data ("single truth"), data pipelines, retention and warehouse design | Building mobile UI screens or choosing front-end web frameworks |
| **Security Architect** | Vault & Locks | Identity/SSO standards, encryption, zero-trust network design, threat modeling, security guardrails | Owning product roadmaps or running day-to-day helpdesk password resets |

---

## 3. How They Work Together: One Real Product Launch (RACI)

To make these boundaries concrete, imagine a bank launching **"Instant Mobile Loan Approval."** We use a **RACI** chart—a plain 4-letter table that prevents confusion:

- **R = Responsible:** Does the actual design work.
- **A = Accountable:** Signs off and owns the final call (only ONE **A** per row!).
- **C = Consulted:** Gives expert advice *before* the decision is locked.
- **I = Informed:** Kept in the loop *after* the decision is made.

Think of RACI like cooking dinner with friends: one person is **Accountable** for the meal tasting good (the host), two friends are **Responsible** for chopping and cooking, a friend with allergies is **Consulted** before choosing ingredients, and late arrivals are **Informed** when dinner hits the table.

| Key Launch Decision | Enterprise | Domain (Lending) | Solution | Software | Cloud/Tech | Data | Security |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1. Check fit with 3-yr strategy & "Buy vs. Build" rule | **A / R** | C | C | I | I | C | C |
| 2. Decide which lending apps own each step | C | **A / R** | R | C | I | C | I |
| 3. Design end-to-end loan launch blueprint | I | C | **A / R** | C | C | C | C |
| 4. Design mobile & loan microservice code + APIs | I | I | C | **A / R** | C | C | C |
| 5. Approve cloud region, scaling & failover setup | I | I | C | C | **A / R** | I | C |
| 6. Define golden customer & credit-score record | C | C | C | I | I | **A / R** | C |
| 7. Approve customer login, encryption & fraud locks | I | I | C | C | C | C | **A / R** |

Look at how clean that is: every single row has **exactly one A**, so nobody ever wonders who breaks a tie.

---

## 4. Clean Handoffs Without Drop-Offs

Good roles do not work in sealed boxes—they pass the baton smoothly, like runners in a relay race.

```mermaid
sequenceDiagram
    participant EA as Enterprise Architect
    participant DOM as Domain Architect
    participant SOL as Solution Architect
    participant SPEC as Specialists (Cloud/Data/Sec)
    participant APP as Software Architect

    EA->>DOM: Share 3-yr strategy & company principles
    DOM->>SOL: Define lending district boundaries & target apps
    SOL->>SPEC: Request cloud, data-truth & security guardrails
    SPEC-->>SOL: Return approved building blocks & safety checks
    SOL->>APP: Hand off end-to-end blueprint & integration contracts
    APP-->>EA: Feed back real-world lessons & tech limits
```

Notice the dotted arrow at the bottom! Information flows **both ways**. When a Software Architect discovers that a company rule slows teams down or breaks on modern cloud tech, they feed that truth back up to the Enterprise Architect so the rule gets updated.

### Quick Decision Tree: Which Architect Should You Call?

When a tricky technical or business question pops up, follow this 10-second flow to call the right person first:

```mermaid
flowchart TD
    Q["New Architecture Question"] --> Q1{"Is it about security, trusted data, or cloud uptime?"}
    Q1 -->|"Yes"| SPEC["Call Specialist (Security, Data, or Cloud Architect)"]
    Q1 -->|"No"| Q2{"Does it affect the whole company for 1-5 years?"}
    Q2 -->|"Yes"| EA2["Call Enterprise Architect (City Planner)"]
    Q2 -->|"No"| Q3{"Does it span multiple apps in one project or district?"}
    Q3 -->|"Yes"| DOMSOL["Call Domain or Solution Architect"]
    Q3 -->|"No"| SW["Call Software / App Architect (Inside One App)"]
```

### What If You Work at a Small Company? (Hats vs. Job Titles)

You do **not** need seven full-time people to practice good architecture. Think of these seven roles as **seven hats**:

- **20-person startup:** The CTO wears the Enterprise, Cloud, and Security hats; two lead engineers wear the Solution, Software, and Data hats.
- **200-person mid-size firm:** One Enterprise Architect partners with 2–3 Solution/Domain Architects and dedicated Security, Data, and Cloud leads.
- **5,000-person enterprise:** Full teams staff every single zoom level and specialty.

No matter the company size, knowing all seven hats ensures nobody accidentally drops a critical responsibility like data ownership or disaster recovery.

---

## 5. Four Common Role-Mixing Mistakes (And How to Fix Them)

1. **The "Micro-Managing EA" (Zooming too far in):** An Enterprise Architect spends three hours arguing over variable names or whether a team should use React or Vue.  
   *Fix:* Step back up to the city level. Care about how the app connects to shared login and data—let the Software Architect pick the UI library.
2. **The "Hero Solution Architect" (Ignoring the city):** A Solution Architect delivers one fast project by spinning up a private database and bypassing company security standards. Six months later, nobody can support it.  
   *Fix:* Every Solution Architect must pull from approved **Architecture Building Blocks** or request a time-boxed exception.
3. **The "Two Bosses" Trap (Missing the single A):** Both the Domain Architect and the Solution Architect think they own the final call on vendor selection, stalling the team for a month.  
   *Fix:* Write a 5-row RACI table on Day 1 of every project with strictly one **A** per decision.
4. **The "Late Specialist" Ambush:** Security, Data, and Cloud Architects are only invited one week before launch, so they have to hit the emergency brake.  
   *Fix:* Consult specialists during the early Solution blueprint stage—when changes cost five minutes on a whiteboard instead of five weeks in code.

### Quick Sanity Check: Who Joins Which Meeting?

To keep calendars light and decisions sharp, invite only the zoom levels that match the meeting's goal:

- **Quarterly Strategy & Budget Review:** Enterprise Architect + Domain Architects (plus executives).
- **New Project Kickoff:** Solution Architect + Domain Architect + early consult with Cloud, Data, and Security Architects.
- **Weekly App Design Review:** Software / App Architect + engineering team (Solution Architect drops in only when cross-app seams change).

---

## Easy way to remember this

Picture a **Camera Zoom Lens + 3 Utility Crews**:

> - **Zoom Ladder (4 roles):** **City** (Enterprise) → **District** (Domain) → **Building** (Solution) → **Room** (Software/App).
> - **3 Utility Crews:** **Power & Plumbing** (Cloud/Tech) · **Water & Library** (Data) · **Vault & Locks** (Security).
> - **Golden RACI Rule:** Many people can be **C**onsulted, but only **ONE** person is **A**ccountable for each decision.

---

## Hands-on labs (Python 3)

Run both labs with standard Python 3 to verify RACI governance rules and route architecture questions to the exact right role.

### Lab 3A — RACI Validator: Enforcing "Exactly One Accountable Owner"

In real organizations, broken RACI charts silently cause project delays—either nobody is Accountable (decisions stall) or two people are Accountable (turf wars erupt). This script catches both bugs automatically.

```python
# Lab 3A: Validating an architecture RACI matrix for clear accountability


def validate_raci(matrix: dict[str, dict[str, str]]) -> list[str]:
    """Ensure every decision has exactly one 'A' and at least one 'R'."""
    errors: list[str] = []
    for decision, roles in matrix.items():
        a_owners = [role for role, code in roles.items() if "A" in code]
        r_owners = [role for role, code in roles.items() if "R" in code]
        if len(a_owners) != 1:
            errors.append(f"'{decision}': expected 1 'A', found {len(a_owners)} ({a_owners})")
        if len(r_owners) < 1:
            errors.append(f"'{decision}': expected at least 1 'R', found 0")
    return errors


def main() -> None:
    good_raci = {
        "3-yr Buy vs Build": {"EA": "A/R", "Domain": "C", "Solution": "C"},
        "End-to-End Loan Plan": {"EA": "I", "Domain": "C", "Solution": "A/R"},
        "Encryption Standards": {"EA": "I", "Solution": "C", "Security": "A/R"},
    }

    broken_raci = {
        "Vendor Choice": {"EA": "A/R", "Domain": "A", "Solution": "R"},   # Two A's!
        "Cloud Failover": {"EA": "I", "Cloud": "A", "Solution": "C"},     # Nobody R!
    }

    good_errors = validate_raci(good_raci)
    bad_errors = validate_raci(broken_raci)

    print("Good RACI errors  :", good_errors)
    print("Broken RACI errors:", bad_errors)

    assert good_errors == []
    assert len(bad_errors) == 2
    assert "expected 1 'A', found 2" in bad_errors[0]
    assert "expected at least 1 'R', found 0" in bad_errors[1]
    print("Lab 3A: PASS")


if __name__ == "__main__":
    main()
```

**What this shows:** Checking RACI tables with a simple rule immediately exposes hidden turf wars (two **A**s) and orphan tasks (zero **R**s) before a project kicks off.

### Lab 3B — Architecture Question Router (Zoom-Level Classifier)

Given an everyday question from a team, this tiny router sends it to the exact architect role that owns that zoom level or specialty.

```python
# Lab 3B: Routing everyday architecture questions to the right architect role

ROUTING_RULES = [
    ("Security Architect", ("encrypt", "login", "sso", "firewall", "zero-trust")),
    ("Data Architect", ("golden record", "warehouse", "data model", "retention")),
    ("Cloud / Tech Architect", ("multi-region", "failover", "vpc", "kubernetes", "backup")),
    ("Software Architect", ("class structure", "rest api", "unit test", "react", "code")),
    ("Solution Architect", ("end-to-end launch", "project blueprint", "integrate vendor")),
    ("Domain Architect", ("payments district", "lending apps", "domain boundary")),
    ("Enterprise Architect", ("3-year roadmap", "company principle", "buy vs build", "duplicate crm")),
]


def route_question(question: str) -> str:
    """Match a question to the architect role that owns that concern."""
    lowered = question.lower()
    for role, keywords in ROUTING_RULES:
        if any(word in lowered for word in keywords):
            return role
    return "Enterprise Architect"


def main() -> None:
    samples = [
        ("Should we keep three duplicate CRM tools across brands?", "Enterprise Architect"),
        ("How do we structure the REST API inside the Billing service?", "Software Architect"),
        ("What encryption standard protects customer credit scores?", "Security Architect"),
        ("Which system holds the golden record for customer addresses?", "Data Architect"),
        ("How should our multi-region failover work if one zone dies?", "Cloud / Tech Architect"),
        ("What is the end-to-end launch plan for Instant Loans?", "Solution Architect"),
    ]

    for question, expected in samples:
        assigned = route_question(question)
        print(f"Q: {question}\n   -> Assigned to: {assigned}")
        assert assigned == expected

    print("\nLab 3B: PASS")


if __name__ == "__main__":
    main()
```

**What this shows:** Every technical question belongs to a specific zoom level or specialty. Routing questions cleanly keeps every architect focused on their highest-value work.

### 3 quick practice ideas

1. Look at your own company or school team and write down who currently plays the **City Planner (EA)** and **Building Architect (SA)**—even if they have a different job title!
2. Add a 4th row to `good_raci` in Lab 3A for *"Approve Golden Customer Record"* and verify it passes validation.
3. Think of a time two teams argued over a tech choice; use the 7-role table in Section 2 to identify which single role should have held the **A**.

---

## Review and interview questions

1. **Q: What is the clearest difference between an Enterprise Architect and a Solution Architect?**  
   **A:** An Enterprise Architect plans the whole company over 1–5 years (the city planner), setting shared rules and roadmaps. A Solution Architect designs one specific project or product launch (the building architect) within those city rules.

2. **Q: How does a Software Architect differ from a Solution Architect?**  
   **A:** A Solution Architect stitches together multiple apps, vendors, and teams to deliver a business initiative end-to-end. A Software Architect zooms inside one specific application to design its code modules, frameworks, and APIs cleanly.

3. **Q: Why are Cloud, Data, and Security Architects shown as cross-cutting specialists?**  
   **A:** Because uptime, trusted data, and strong security cannot be bolted on by just one team—they span across the whole company, every business domain, and every individual project.

4. **Q: In a RACI chart, why is having two "A"s on one row almost as bad as having zero "A"s?**  
   **A:** Zero "A"s means nobody feels responsible for making the final call, so work stalls. Two "A"s means two leaders can block each other with no tie-breaker, creating politics and confusion.

5. **Q: What happens in a small 30-person startup that does not have seven separate architect job titles?**  
   **A:** The seven *hats* still exist—they are just worn by fewer people (often the CTO and two principal engineers). Knowing the seven hats helps a small team make sure none of the jobs (like security or data truth) gets accidentally skipped.

---

## 30-second chapter cheat sheet

- **4 Zoom Levels:** Enterprise (Whole City) → Domain (District) → Solution (One Project/Building) → Software (Inside One App/Room).
- **3 Cross-Cutting Specialists:** Cloud/Tech (Power & Plumbing), Data (Water & Library), and Security (Vault & Locks).
- **Clear Fences:** Every role has clear *Owns* vs. *Does NOT Own* boundaries so senior leaders do not micro-manage code and projects do not break city rules.
- **RACI Rule:** Always assign **exactly one A (Accountable)** per decision and involve specialists early, never one week before launch.

**Next chapter — Boundaries with Non-Architecture Teams.**

---

## References

1. Gregor Hohpe, *The Software Architect Elevator: Redefining the Architect's Role in the Digital Enterprise* (O'Reilly Media, 2020).
2. Mark Richards and Neal Ford, *Fundamentals of Software Architecture: An Engineering Approach* (O'Reilly Media, 2020).
3. The Open Group, *The TOGAF® Standard, 10th Edition — Architecture Skills Framework* (2022).
4. Michael Keeling, *Design It!: From Programmer to Software Architect* (Pragmatic Bookshelf, 2017).
5. Martin Fowler, *Who Needs an Architect?* (IEEE Software / martinfowler.com).
