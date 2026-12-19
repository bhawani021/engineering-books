# Chapter 6 — Mapping Customer Journeys and Finding Real Friction

*Digital Transformation: From Zero to Expert · Part 2 — Seeing Today Clearly and Setting the Goal*  
**Bhawani Shanker**

> **Where we are:** Step 6 of 24 · Part 2 (Diagnosis & Goal) · Previously: Measuring Digital Maturity Without Guessing (Ch 5) · Now: Walking in the customer's shoes to find real delays and drop-offs before buying software · Next: Building a Business Case Executives Trust (Ch 7)  
> **One-sentence big idea:** Customers never see your org chart—they only feel the handoffs, waiting rooms, and dead ends between your departments, so map their real journey before spending a dime on tools.

---

## The 30-second upload into a 6-day black hole

A mid-sized auto insurer wanted happier customers, so it spent $2 million building a sleek mobile app. Policyholders could now snap photos of a dented bumper and submit a claim in 30 seconds flat.

Three months later, customer complaints had not dropped at all. Why?

Someone finally sat beside a real customer and followed one claim from start to finish. The 30-second photo upload dropped straight into a shared email inbox, where it sat untouched for **six business days** waiting for a clerk to manually look up the policy in an old green-screen system.

The company had paid $2 million to help customers sprint into a brick wall.

Think of it like visiting a barbershop. If your haircut takes **10 minutes**, but you sit in the waiting room for **110 minutes**, buying the barber faster scissors to cut hair in 8 minutes barely helps you. The real problem was never the scissors—it was the waiting room.

---

## Outside-in beats inside-out every time

Most companies plan digital upgrades **inside-out**. Marketing asks for a shiny new campaign tool, Sales wants a fancier CRM, and Support wants a chatbot. Each department polishes its own room, while the hallways between rooms stay dark and locked.

**Outside-in discovery** flips the camera around. Instead of starting with your org chart or software catalog, you follow one real customer from the moment they feel a need until their problem is completely solved.

```mermaid
flowchart LR
    subgraph IO["Inside-Out (Department Silos)"]
        M["Marketing App"] -. "Broken Handoff" .- S["Sales CRM"]
        S -. "Manual Re-Entry" .- B["Billing System"]
        B -. "Zero Context" .- U["Support Desk"]
    end

    subgraph OI["Outside-In (One Customer Journey)"]
        C1["1. Discover"] --> C2["2. Buy or Apply"]
        C2 --> C3["3. Wait for Approval"]
        C3 --> C4["4. Receive & Use"]
        C4 --> C5["5. Get Help"]
    end
```

Customers do not care that Billing reports to Finance while Support reports to Operations. When a customer has to repeat their account number three times to three different agents, they do not blame a department—they blame **your entire brand**.

---

## The 4 things to measure on every journey map

A **customer journey map** is simply a left-to-right timeline of every step a customer takes to get something done. Ignore artistic posters full of buzzwords. A useful journey map fits on one whiteboard and tracks **four plain facts** at every step:

1. **Touchpoint:** Where does the interaction happen? (Website, phone call, PDF form, email, physical counter.)
2. **Drop-off rate:** Out of every 100 people who reach this step, how many give up and walk away? Think of your journey as a **leaky garden hose**—patching the biggest hole brings back the most water.
3. **Work time vs. Waiting time:** How many minutes is someone *actively working* on the request (**work time**), versus how many minutes is the request just sitting in a queue (**waiting time**)?
4. **Customer pain:** Where do people feel confused, stuck, or forced to repeat themselves?

Look at a real-world example of a small-business loan application mapped across five steps:

| Journey Step | Touchpoint | Work Time | Waiting Time | Step Drop-Off | Real Friction Found |
|---|---|---|---|---|---|
| **1. Check Eligibility** | Web form | 5 min | 0 min | 10% | Clear and fast |
| **2. Upload Documents** | Email PDFs | 15 min | 30 min | 35% | Confusing file rules; mobile users quit |
| **3. Verify Policy / Credit** | Back-office queue | 12 min | 2,880 min (2 days) | 20% | Sits in shared inbox waiting for manual check |
| **4. Approve & Sign** | Printed & scanned | 10 min | 1,440 min (1 day) | 15% | Requires printing, signing, and scanning |
| **5. Send Funds** | Bank transfer | 3 min | 60 min | 2% | Smooth once approved |

Do the quick math on that table. Total **work time** across the entire loan is just **45 minutes**. Total **waiting time** is **4,410 minutes** (more than three full days!).

```mermaid
flowchart LR
    T["Total Customer Time: 4,455 min"] --> W["Active Work Time: 45 min (1%)"]
    T --> Q["Waiting Room Time: 4,410 min (99%)"]
    Q --> F1["Back-Office Inbox Queue: 2,880 min"]
    Q --> F2["Print-and-Scan Delay: 1,440 min"]
```

That ratio is shocking—yet completely normal in established businesses. In most legacy workflows, **90% to 99% of the time a customer waits is pure queue time**, not active work. That metric is called **process efficiency** (`work time ÷ total time`). Here, efficiency is barely **1%**.

---

## Turning customer pain into prioritized digital fixes

Once you see the real leaks and waiting rooms, resist the urge to fix everything at once. Use a simple rule to turn customer pain into a smart shortlist of digital fixes:

1. **Fix the biggest leak first** if you want more revenue right away (like fixing the 35% mobile upload drop-off).
2. **Crush the longest waiting room** if you want happier customers and lower support calls (like replacing the 2-day manual inbox check with an automated API lookup).
3. **Divide impact by effort** so quick, high-pain fixes ship in weeks—not years.

```mermaid
flowchart TD
    O["Observe 10 Real Customers"] --> M["Measure Drop-Offs & Wait Queues"]
    M --> L["List Top Friction Points"]
    L --> R["Rank by Customer Impact Divided by Effort"]
    R --> F["Ship Top 2 Fixes in 60-90 Days"]
    F --> V["Re-Measure the Journey"]
```

### 3 common journey-mapping traps to avoid

- **Mapping from a conference room:** Never let managers guess what customers experience. Sit with five real customers and five frontline support reps—you will learn more in two hours than in two months of meetings.
- **Mapping only the "happy path":** Everyone draws the journey where the password works and the address matches. Real friction lives in exceptions—wrong sizes, lost receipts, declined cards, and name changes.
- **Speeding up work time while ignoring wait time:** Cutting Step 1 from 5 minutes to 2 minutes looks nice in a demo, while customers still wait two days at Step 3. Always attack the waiting room first.

---

## Easy way to remember this

Remember **W-L-W-P** whenever you start a digital project:

- **W**alk in the customer's shoes (**outside-in**, never org-chart-first).
- **L**eaks first (find the step with the biggest **drop-off rate**).
- **W**ait vs. work (attack the **waiting room**, not the 10-minute haircut).
- **P**rioritize by impact per week of effort (ship small, high-pain fixes first).

---

## Hands-on Python labs

Both labs use only the Python 3 standard library. Run them to spot hidden waiting rooms and turn messy customer pain into a ranked sprint plan.

### Lab A — Journey Waiting-Room & Leaky-Funnel Analyzer

This script takes a 5-step customer journey, computes how many out of 1,000 customers actually finish, calculates process efficiency (work time vs. waiting time), and pinpoints the #1 leak and #1 waiting room.

```python
# Lab A: Measure drop-offs and waiting-room waste across a customer journey

def analyze_journey(steps: list[dict], starting_customers: int = 1000) -> dict:
    """Compute funnel survival, work vs. wait time, and top bottlenecks."""
    remaining = float(starting_customers)
    total_work = 0
    total_wait = 0
    biggest_leak = ("", 0.0)
    biggest_wait = ("", 0)

    print(f"{'Step':24s} | {'Work':6s} | {'Wait':8s} | {'Drop%':6s} | {'Lost':6s} | Left")
    print("-" * 74)

    for step in steps:
        lost = remaining * (step["drop_off_pct"] / 100.0)
        remaining -= lost
        total_work += step["work_mins"]
        total_wait += step["wait_mins"]

        if lost > biggest_leak[1]:
            biggest_leak = (step["name"], round(lost, 1))
        if step["wait_mins"] > biggest_wait[1]:
            biggest_wait = (step["name"], step["wait_mins"])

        print(
            f"{step['name']:24s} | {step['work_mins']:4d}m | "
            f"{step['wait_mins']:6d}m | {step['drop_off_pct']:5.1f}% | "
            f"{lost:6.1f} | {remaining:6.1f}"
        )

    total_time = total_work + total_wait
    efficiency_pct = round((total_work / total_time) * 100.0, 2)
    completion_pct = round((remaining / starting_customers) * 100.0, 1)

    return {
        "completed": round(remaining, 1),
        "completion_pct": completion_pct,
        "total_work_mins": total_work,
        "total_wait_mins": total_wait,
        "efficiency_pct": efficiency_pct,
        "biggest_leak": biggest_leak,
        "biggest_wait": biggest_wait,
    }


def main() -> None:
    loan_journey = [
        {"name": "1. Check Eligibility", "work_mins": 5, "wait_mins": 0, "drop_off_pct": 10.0},
        {"name": "2. Upload Documents", "work_mins": 15, "wait_mins": 30, "drop_off_pct": 35.0},
        {"name": "3. Verify Policy/Credit", "work_mins": 12, "wait_mins": 2880, "drop_off_pct": 20.0},
        {"name": "4. Approve & Sign", "work_mins": 10, "wait_mins": 1440, "drop_off_pct": 15.0},
        {"name": "5. Send Funds", "work_mins": 3, "wait_mins": 60, "drop_off_pct": 2.0},
    ]

    result = analyze_journey(loan_journey, starting_customers=1000)
    print(f"\nFinished: {result['completed']} / 1000 ({result['completion_pct']}%)")
    print(f"Work time: {result['total_work_mins']}m | Wait time: {result['total_wait_mins']}m "
          f"(Efficiency: {result['efficiency_pct']}%)")
    print(f"Top leak: {result['biggest_leak'][0]} ({result['biggest_leak'][1]} customers lost)")
    print(f"Top wait: {result['biggest_wait'][0]} ({result['biggest_wait'][1]}m waiting)")

    assert result["total_work_mins"] == 45
    assert result["total_wait_mins"] == 4410
    assert result["efficiency_pct"] == 1.01
    assert result["biggest_leak"][0] == "2. Upload Documents"
    assert result["biggest_wait"] == ("3. Verify Policy/Credit", 2880)
    print("Lab A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Even when each step looks "not too bad" on its own, drop-offs compound fast—nearly 62% of starting customers vanish before the finish line, and 99% of their time is spent sitting in queues.

### Lab B — Customer Pain-to-Fix Prioritizer

This script scores candidate digital fixes by **customer impact per engineering week** and selects the highest-leverage fixes that fit inside an 8-week delivery window.

```python
# Lab B: Turn customer friction points into a prioritized 8-week fix plan

def prioritize_fixes(
    fixes: list[dict],
    capacity_weeks: int,
    min_impact_per_week: float = 150.0,
) -> tuple[list[str], int, int]:
    """Rank fixes by monthly impact per effort week and skip low-impact busywork."""
    scored = []
    for fix in fixes:
        # Simple transparent score: recovered customers * 10 + wait hours saved / 10
        impact_score = (fix["recovered_customers_mo"] * 10) + (fix["wait_hours_saved_mo"] / 10)
        roi_per_week = impact_score / fix["effort_weeks"]
        scored.append((roi_per_week, impact_score, fix))

    scored.sort(key=lambda item: (-item[0], item[2]["name"]))

    chosen = []
    used_weeks = 0
    total_recovered = 0
    print(f"{'Fix Name':30s} | {'Wks':3s} | {'Impact/Wk':9s} | Decision")
    print("-" * 68)

    for roi_per_week, _, fix in scored:
        if roi_per_week < min_impact_per_week:
            decision = "SKIP (Low Impact)"
        elif used_weeks + fix["effort_weeks"] <= capacity_weeks:
            chosen.append(fix["name"])
            used_weeks += fix["effort_weeks"]
            total_recovered += fix["recovered_customers_mo"]
            decision = "SHIP NOW"
        else:
            decision = "LATER (Next Wave)"
        print(f"{fix['name']:30s} | {fix['effort_weeks']:3d} | {roi_per_week:9.1f} | {decision}")

    return chosen, used_weeks, total_recovered


def main() -> None:
    candidate_fixes = [
        {"name": "Mobile Guided Photo Upload", "recovered_customers_mo": 180, "wait_hours_saved_mo": 400, "effort_weeks": 3},
        {"name": "Auto Policy Lookup API", "recovered_customers_mo": 95, "wait_hours_saved_mo": 18000, "effort_weeks": 4},
        {"name": "E-Signature Instead of Print", "recovered_customers_mo": 70, "wait_hours_saved_mo": 9000, "effort_weeks": 2},
        {"name": "Redesign Home Page Colors", "recovered_customers_mo": 10, "wait_hours_saved_mo": 0, "effort_weeks": 3},
        {"name": "Shave 2m Off Step 1 Form", "recovered_customers_mo": 15, "wait_hours_saved_mo": 100, "effort_weeks": 2},
    ]

    chosen, weeks_used, recovered = prioritize_fixes(candidate_fixes, capacity_weeks=8)
    print(f"\nSelected {len(chosen)} fixes using {weeks_used}/8 weeks -> +{recovered} customers/month")

    assert chosen == ["E-Signature Instead of Print", "Auto Policy Lookup API"]
    assert weeks_used == 6
    assert recovered == 165
    print("Lab B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Cosmetic tweaks and shaving 2 minutes off an already-fast form lose cleanly to e-signatures and automated policy checks that wipe out days of waiting and recover real customers.

### Try it yourself (3 quick practice ideas)

1. In Lab A, simulate shipping the **Mobile Guided Photo Upload** (cut Step 2 drop-off from 35% to 15%) and **Auto Policy Lookup** (cut Step 3 wait from 2,880m to 10m), then check how much completion rate and efficiency jump.
2. In Lab B, increase `capacity_weeks` from 8 to 9 and notice how adding just one week unlocks all three high-impact journey fixes while cosmetic work stays parked.
3. Map one annoying errand you did last month (returning a package, renewing a license, or disputing a bill). Write down your own **Work Time** versus **Waiting Time**—you will be amazed how low the efficiency is.

---

## Plain-English Q&As

**Q1: What does "outside-in" mean in plain English?**  
It means designing improvements by watching what the customer actually experiences from start to finish, rather than letting each internal department buy tools for its own narrow wishlist.

**Q2: Why do we separate work time from waiting time?**  
Because most customer frustration comes from waiting in queues between departments, not from the actual minutes of work. Separating them stops teams from wasting money speeding up a 5-minute task while ignoring a 3-day waiting room.

**Q3: How many customers do we need to watch to find real friction?**  
You do not need a giant 10,000-person study to start. Watching just **5 to 10 real customers** and sitting beside frontline support agents for one afternoon usually reveals 80% of the biggest broken handoffs.

**Q4: What if our biggest friction point crosses three different departments?**  
That is actually the norm! The biggest leaks almost always live *between* departments. Put one named journey owner in charge of the end-to-end number—like total days to approve a claim—so all three teams share the same scoreboard.

**Q5: Should we map every customer journey in the company before fixing anything?**  
No. Pick **one high-value journey** (like new customer onboarding, checkout, or claims), map it in one week, fix its top two leaks in 60 to 90 days, and prove real results before mapping the next journey.

---

## 30-second chapter cheat sheet

- **Walk the shoes first:** Map journeys **outside-in** before picking software or vendors.
- **Track 4 plain facts:** Touchpoint, **drop-off rate**, **work time vs. waiting time**, and **customer pain**.
- **Attack the waiting room:** Most legacy journeys spend 90%+ of their time sitting in queues—cut waits, not 2-minute work steps.
- **Watch real people, not slides:** Include messy real-world exceptions, not just the neat happy path.
- **Rank pain by impact per week:** Fix the biggest leak and longest wait first.

**Next chapter — Building a Business Case Executives Trust.** Now that you know exactly which customer leaks and waiting rooms to fix, Chapter 7 shows you how to turn those fixes into honest financial numbers and staged funding tranches that even the toughest CFO will sign off on.

---

## Technical References

1. Nielsen Norman Group, *Journey Mapping 101*: https://www.nngroup.com/articles/journey-mapping-101/
2. GOV.UK Service Manual, *User Research — Learning About Users and Their Needs*: https://www.gov.uk/service-manual/user-research
3. Harvard Business Review, *The Truth About Customer Experience*: https://hbr.org/2013/09/the-truth-about-customer-experience
4. Lean Enterprise Institute, *Value Stream Mapping Overview*: https://www.lean.org/lexicon-terms/value-stream-mapping/
5. Interaction Design Foundation, *Customer Journey Maps — Walking a Mile in Your User's Shoes*: https://www.interaction-design.org/literature/article/customer-journey-maps-walking-a-mile-in-your-user-s-shoes
