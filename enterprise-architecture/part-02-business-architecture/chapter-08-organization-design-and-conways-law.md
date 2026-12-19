# Chapter 8 — Team Structure and Conway’s Law

*Enterprise Architecture: From Zero to Expert · Part 2 — Pillar 1 (B): Business Architecture*  
**Bhawani Shanker**

> **Where we are:** Step 8 of 34 · Pillar 1 of 4 (B in B-D-A-T: Business) · Previously: Value Streams, Processes, and Customer Journeys (Ch 7) · Now: Designing teams so they naturally build clean, fast-moving software · Next: Enterprise Data Basics and Data Modeling (Ch 9 — Pillar 2: Data)  
> **One-sentence big idea:** Your software architecture will always mirror how your teams talk to each other—so if you want cleaner systems, start by shaping your teams around value streams.

---

## Conway’s Law in plain English

In 1967, programmer Melvin Conway noticed a startling rule that still holds true in every company today. In plain English, **Conway’s Law** says:

> **Your software ends up looking just like your team org chart.**

If four separate teams build a software compiler, you will get a four-stage compiler. If you split your engineers into three separate departments—a **Frontend Team**, a **Backend API Team**, and a **Database Team**—your software will harden into three rigid layers with painful handoffs between them.

Think of four roommates cooking a big holiday dinner in one kitchen. Imagine you split them by *skill silo*: Roommate A only chops vegetables, Roommate B only boils water, Roommate C only seasons food, and Roommate D only plates dishes. Every single dish now requires four handoffs, waiting in line, and constant shouting across the kitchen!

Now imagine instead each roommate owns **one complete dish** (turkey, mashed potatoes, pie, salad) while sharing the oven and sink. Suddenly everyone moves fast, nobody waits on three other people to add a pinch of salt, and dinner lands hot on the table.

```mermaid
flowchart TD
    subgraph BAD["Siloed Org Chart -> Slow Handoff Software"]
        U["UI Team"] -->|Ticket + Wait| B["API Team"]
        B -->|Ticket + Wait| D["DBA Team"]
    end
    subgraph GOOD["Value-Stream Teams -> Clean Independent Services"]
        T1["Checkout Team (UI + API + Data)"]
        T2["Inventory Team (UI + API + Data)"]
        T1 -.->|Clean API| T2
    end
```

That is Conway's Law in action. Every ticket queue you saw hurting Flow Efficiency in Chapter 7 is usually an org-chart wall in disguise.

---

## The Inverse Conway Move

Trying to draw a super-clean modular architecture on a whiteboard while leaving siloed teams untouched is like fighting gravity. Over time, the org chart always wins and pulls the code back into a tangled mess.

Smart Enterprise Architects use gravity instead of fighting it. This trick is called the **Inverse Conway Move** (or *Inverse Conway Maneuver*):

1. First, decide the clean system boundaries and Value Streams you **want** (like *Checkout*, *Inventory*, and *Shipping*).
2. Next, reshape your teams to match those exact boundaries **before** rewriting the code.
3. Let Conway’s Law do the heavy lifting—as each small, cross-functional team works inside its own boundary, the software naturally untangles to match!

In short: **organize your teams the way you want your software to look.**

---

## Team Topologies made super memorable

Once you decide to organize around Value Streams, a practical question pops up: *"Should every feature team also manage its own cloud servers, security firewalls, and AI models?"*

No! That would crush them. Matthew Skelton and Manuel Pais created **Team Topologies**—a simple, wildly popular playbook with just **4 team shapes** and **3 ways teams talk**.

### The 4 team shapes

Think of building a modern city. You need homebuilders, road pavers, safety inspectors who train builders, and bridge specialists for tricky rivers.

| Team Shape | Everyday Analogy | Plain-English Job | Example |
|---|---|---|---|
| **Stream-Aligned** | Feature chef / homebuilder | Delivers customer features end-to-end for one value stream. (The main engine—most teams are this type!) | *Checkout Team*, *Order Tracking Team* |
| **Platform** | Road & utility crew | Builds self-service **"paved roads"** (cloud, CI/CD, login, logging) so Stream teams ship fast without reinventing plumbing. | *Cloud & Developer Platform Team* |
| **Enabling** | Coach / personal trainer | Short-term experts who teach Stream teams new skills and remove blockers, then step back. | *Security Coaching Team*, *Testing Guild* |
| **Complicated-Subsystem** | Rocket-science specialist | Deep niche experts protecting hard math, AI, or video-codec work so other teams don't drown in it. | *Fraud ML Engine Team*, *Video Codec Team* |

### The 3 ways teams talk (Interaction Modes)

Team Topologies also cuts down endless meetings by limiting how teams interact to just three clear modes:

1. **Collaboration:** Two teams work closely side-by-side for a short burst (say, 3 weeks) to discover a brand-new design together. Great for discovery, expensive to keep forever.
2. **X-as-a-Service:** One team offers a clean, self-service API or tool that another team simply consumes with almost zero meetings (like a Stream team using the Platform team's one-click deploy button).
3. **Facilitating:** One team coaches and unblocks another team until they can walk on their own (the signature move of an Enabling team).

| Interaction Mode | Best Used When... | Warning Sign You Overused It |
|---|---|---|
| **Collaboration** | Exploring a brand-new interface or tricky problem | Still having daily joint standups 6 months later |
| **X-as-a-Service** | Consuming a stable, predictable platform or API | Teams constantly file manual tickets instead of self-serving |
| **Facilitating** | Teaching a new skill (cloud, security, testing) | The Enabling team starts doing the daily work permanently |

```mermaid
flowchart LR
    EN["Enabling Team (Security Coaches)"] -.->|Facilitating| SA1["Stream-Aligned: Checkout"]
    SA1 -->|X-as-a-Service| PL["Platform Team (Paved Roads: CI/CD & Cloud)"]
    SA2["Stream-Aligned: Inventory"] -->|X-as-a-Service| PL
    SA1 -->|X-as-a-Service| CS["Complicated-Subsystem (Fraud ML Engine)"]
    SA1 <-->|Short-Term Collaboration| SA2
```

---

## Keeping team mental load manageable (Cognitive Load)

Why not just give one giant Stream-Aligned team 25 microservices to own? Because human brains have a hard limit!

In plain English, **Cognitive Load** is simply the amount of stuff a team has to hold in its head just to do its daily job safely. If a team's mental bucket overflows, bugs spike, deploys slow down, and good engineers burn out.

Psychologists split this mental load into three simple buckets:

- **Intrinsic load (Job basics):** The normal skills needed to code (knowing Python, SQL, or HTTP).
- **Extraneous load (Annoying friction):** Wasted brainpower spent fighting flaky builds, cryptic cloud permissions, or broken test environments. **Platform teams exist to crush this!**
- **Germane load (Business thinking):** Brainpower spent solving the actual customer problem (pricing rules, faster checkout). **This is the good stuff—protect space for it!**

```mermaid
flowchart LR
    subgraph BEFORE["Overloaded Team (Bucket Spilling Over)"]
        B1["Intrinsic: 25%"] --- B2["Extraneous Friction: 55% (Flaky Deploys & IAM)"] --- B3["Germane: 20% (No Room for Customers!)"]
    end
    subgraph AFTER["Healthy Team + Platform Paved Roads"]
        A1["Intrinsic: 25%"] --- A2["Extraneous Friction: 15% (Self-Service Platform)"] --- A3["Germane: 60% (Focused on Customer Value)"]
    end
    BEFORE -->|Add Platform Team| AFTER
    style B2 fill:#ffcccc,stroke:#cc0000,color:#000000
    style A3 fill:#d4edda,stroke:#1e7e34,color:#000000
```

When a Stream-Aligned team still feels overloaded even after extraneous friction is low, the answer is simple: **split the domain** into two smaller Stream-Aligned teams so each team can hold its whole world comfortably in its head.

### Keep teams small (the 5-to-9 person rule)

There is a practical reason Team Topologies favors small **5-to-9 person** teams (often called "two-pizza teams"). As a team grows, the number of communication paths explodes:

- A **5-person** team has just **10** one-on-one links—everyone stays aligned in a 10-minute chat.
- A **15-person** team has **105** links—half the week disappears into status meetings and misunderstandings.

Small, long-lived teams build deep trust, hold their domain cleanly in their heads, and ship reliably week after week.

---

## Mini-story: Turning 4 slow silos into 3 fast teams

An online retailer took **six weeks** to add a simple promo-code field to checkout. Every tiny change bounced across four departments: Web UI, Backend API, Database Ops, and Cloud Infra. Each handoff sat in a ticket queue for days, and nobody felt responsible for the full customer experience.

Using the **Inverse Conway Move**, leadership reshaped the same engineers into two **Stream-Aligned** teams (*Checkout* and *Catalog*), each with its own UI, API, and database engineers, backed by one small **Platform** team providing self-service deploys and monitoring. Within three months, delivery time dropped from **6 weeks to 4 days**—without hiring a single extra person!

### 3 common beginner mistakes to avoid

- **Calling an IT ticket queue a "Platform Team":** A real Platform team builds self-service tools (*X-as-a-Service*). If Stream teams still file tickets and wait a week for a server, that is an old silo wearing a new hat.
- **Leaving teams in permanent Collaboration:** Working closely together is great for a 2-week discovery spike, not forever. Long-term collaboration means your boundaries are blurry and everyone is stuck in meetings.
- **Ignoring cognitive load when adding scope:** Dropping three more legacy apps onto a high-performing Stream team is the fastest way to break its flow and burn out its engineers.

---

## Easy way to remember this

Remember **S-P-E-C** for the 4 Team Topologies and one short rule for Conway's Law:

- **S**tream-Aligned = builds customer value end-to-end
- **P**latform = paves self-service roads (kills friction)
- **E**nabling = coaches teams and steps away
- **C**omplicated-Subsystem = handles deep rocket science
- **Conway Rule:** *"Shape teams first, code follows."* Never draw clean software boxes while keeping siloed teams.

---

## Hands-on Python labs

Both labs use Python 3 standard library only. Run them to see Conway's Law handoff costs and spot teams drowning in cognitive load.

### Lab A — Conway’s Law Handoff & Coupling Simulator

This script compares a **siloed org** (UI, API, DBA departments) against a **stream-aligned org** shipping the exact same 5 customer features—counting cross-team handoffs and total wait days.

```python
# Lab A: Compare cross-team handoffs in a Siloed Org vs. Stream-Aligned Org

def simulate_delivery(features: list[dict], team_ownership: dict[str, str], wait_days_per_handoff: int) -> dict:
    """Count how many times work crosses team boundaries to ship all features."""
    total_handoffs = 0
    for feat in features:
        layers = feat["layers_touched"]
        teams_in_order = [team_ownership[layer] for layer in layers]
        # Every time the owner changes along the chain, a cross-team handoff occurs
        handoffs = sum(1 for i in range(1, len(teams_in_order)) if teams_in_order[i] != teams_in_order[i - 1])
        total_handoffs += handoffs

    total_wait_days = total_handoffs * wait_days_per_handoff
    return {"handoffs": total_handoffs, "wait_days": total_wait_days}


def main() -> None:
    # 5 typical checkout features, each touching UI, API, and Database
    features = [
        {"name": "Add Apple Pay", "layers_touched": ["checkout_ui", "checkout_api", "checkout_db"]},
        {"name": "Promo Code Box", "layers_touched": ["checkout_ui", "checkout_api", "checkout_db"]},
        {"name": "Saved Addresses", "layers_touched": ["checkout_ui", "checkout_api", "checkout_db"]},
        {"name": "Gift Note Field", "layers_touched": ["checkout_ui", "checkout_api", "checkout_db"]},
        {"name": "Tax Breakdown", "layers_touched": ["checkout_ui", "checkout_api"]},
    ]

    # Org 1: Classic functional silos (each layer owned by a separate department)
    silo_org = {
        "checkout_ui": "UI Department",
        "checkout_api": "Backend Department",
        "checkout_db": "DBA Department",
    }

    # Org 2: Inverse Conway Move (one Stream-Aligned team owns UI + API + DB)
    stream_org = {
        "checkout_ui": "Checkout Stream Team",
        "checkout_api": "Checkout Stream Team",
        "checkout_db": "Checkout Stream Team",
    }

    silo_res = simulate_delivery(features, silo_org, wait_days_per_handoff=3)
    stream_res = simulate_delivery(features, stream_org, wait_days_per_handoff=3)

    print(f"SILOED ORG         | Handoffs: {silo_res['handoffs']:2d} | Wait Days: {silo_res['wait_days']:2d}")
    print(f"STREAM-ALIGNED ORG | Handoffs: {stream_res['handoffs']:2d} | Wait Days: {stream_res['wait_days']:2d}")

    assert silo_res == {"handoffs": 9, "wait_days": 27}
    assert stream_res == {"handoffs": 0, "wait_days": 0}
    print("Lab A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Shipping 5 ordinary features through functional silos triggers **9 cross-team handoffs and 27 lost waiting days**. Putting UI, API, and DB inside one Stream-Aligned team drops internal handoffs to **zero**.

### Lab B — Team Cognitive Load & Topology Recommender

This script evaluates each team's mental load (`intrinsic + extraneous + germane`) against a healthy cap of 100 points and recommends the exact Team Topologies fix when a team is overloaded.

```python
# Lab B: Detect overloaded teams and recommend the right Team Topologies move

def diagnose_team(team: dict, max_capacity: int = 100) -> tuple[str, str]:
    """Check team mental load and suggest a clear Team Topologies action."""
    total_load = team["intrinsic"] + team["extraneous"] + team["germane"]

    if total_load <= max_capacity:
        return "HEALTHY", "Keep current shape; mental load is sustainable."
    if team["extraneous"] >= 35:
        return "OVERLOADED", "Offload deploy/infra friction to a Platform Team (X-as-a-Service)."
    if team["has_niche_math_core"]:
        return "OVERLOADED", "Extract niche engine into a Complicated-Subsystem Team."
    return "OVERLOADED", "Split bloated value stream into two smaller Stream-Aligned Teams."


def main() -> None:
    teams = [
        {"name": "Checkout Team", "intrinsic": 20, "extraneous": 45, "germane": 50, "has_niche_math_core": False},
        {"name": "Pricing Team", "intrinsic": 25, "extraneous": 15, "germane": 75, "has_niche_math_core": True},
        {"name": "Orders & Returns", "intrinsic": 25, "extraneous": 20, "germane": 70, "has_niche_math_core": False},
        {"name": "Catalog Team", "intrinsic": 20, "extraneous": 15, "germane": 50, "has_niche_math_core": False},
    ]

    outcomes = {}
    for team in teams:
        total = team["intrinsic"] + team["extraneous"] + team["germane"]
        status, advice = diagnose_team(team)
        outcomes[team["name"]] = (status, advice)
        print(f"{status:10s} | {team['name']:18s} | Load: {total:3d}/100 | {advice}")

    assert outcomes["Checkout Team"][0] == "OVERLOADED" and "Platform Team" in outcomes["Checkout Team"][1]
    assert outcomes["Pricing Team"][0] == "OVERLOADED" and "Complicated-Subsystem" in outcomes["Pricing Team"][1]
    assert outcomes["Orders & Returns"][0] == "OVERLOADED" and "Split" in outcomes["Orders & Returns"][1]
    assert outcomes["Catalog Team"][0] == "HEALTHY"
    print("Lab B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Not every overloaded team needs to be split! First kill extraneous friction with a Platform team; next isolate rocket science if needed; only then split a genuinely huge business stream.

### Try it yourself (3 quick practice ideas)

1. In Lab A, add a shared `fraud_ml` service owned by a **Complicated-Subsystem** team with 0 wait days (self-service API) and see how clean X-as-a-Service boundaries keep speed high.
2. In Lab B, add a `missing_skill_gap: bool` flag so teams struggling with a brand-new technology get paired with an **Enabling Team** for 4 weeks of coaching.
3. Look at a software team you work with today: list its top 3 sources of **extraneous** friction and decide what a Platform team could automate away.

---

## Review and interview Q&As

**Q1: How do you explain Conway’s Law to an executive in 15 seconds?**  
Your software systems naturally grow to copy how your teams communicate. If you organize teams into separate tech silos, your software becomes siloed and slow—no matter how nice your architecture diagrams look.

**Q2: What is the Inverse Conway Move?**  
Instead of fighting Conway's Law, you design your desired team boundaries around clean Value Streams *first*, so that over time your teams naturally build modular, loosely coupled software to match.

**Q3: What is the difference between a Platform Team and an Enabling Team?**  
A **Platform Team** builds and runs ongoing self-service tools ("paved roads" like cloud pipelines and auth) consumed via *X-as-a-Service*. An **Enabling Team** acts as temporary coaches who teach Stream-Aligned teams new skills via *Facilitating* and then move on.

**Q4: When should you actually create a Complicated-Subsystem Team?**  
Rarely! Only when a piece of the system requires deep specialist expertise (like a fraud ML engine, video codec, or trading algorithm) that would overwhelm an ordinary Stream-Aligned team's mental capacity.

**Q5: Why does Enterprise Architecture care about team Cognitive Load?**  
Because overloaded teams take shortcuts, create brittle coupling, and ship bugs. Keeping cognitive load inside each team's safe limit is how you sustain clean architecture over years, not just on launch day.

---

## 30-second chapter cheat sheet

- **Conway’s Law:** Software architecture always mirrors team communication lines—siloed teams build siloed, slow systems.
- **Inverse Conway Move:** Shape teams around clean Value Streams *first*, and let clean software follow naturally.
- **Remember S-P-E-C:** **S**tream-Aligned (delivers value), **P**latform (builds paved roads), **E**nabling (coaches), **C**omplicated-Subsystem (deep specialists).
- **Use 3 clear interaction modes:** **Collaboration** (short discovery), **X-as-a-Service** (low-friction self-service), and **Facilitating** (coaching).
- **Protect team brainpower:** Use Platform paved roads to slash annoying extraneous load so teams focus on customer problems.

**Next chapter — Enterprise Data Basics and Data Modeling.** Congratulations—you just completed **Pillar 1 (B: Business)** of **B-D-A-T**! You now know how to clarify strategy and operating models, map stable business capabilities, streamline value streams, and shape fast-moving teams. In Part 3 (starting with Chapter 9), we step into **Pillar 2 (D: Data)** to learn how to turn messy company records into clean, trustworthy enterprise data.

---

## Authoritative references

1. Melvin E. Conway, *"How Do Committees Invent?"*, *Datamation*, Vol. 14, No. 4 (April 1968), pp. 28–31.
2. Matthew Skelton and Manuel Pais, *Team Topologies: Organizing Business and Technology Teams for Fast Flow* (IT Revolution Press, 2019).
3. Nicole Forsgren, Jez Humble, and Gene Kim, *Accelerate: The Science of Lean Software and DevOps* (IT Revolution Press, 2018).
4. ThoughtWorks Technology Radar, *"Inverse Conway Maneuver"* (2014).
5. John Sweller, *"Cognitive Load During Problem Solving: Effects on Learning"*, *Cognitive Science*, Vol. 12, No. 2 (1988), pp. 257–285.
