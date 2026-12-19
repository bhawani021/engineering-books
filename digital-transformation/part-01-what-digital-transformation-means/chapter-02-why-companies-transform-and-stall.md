# Chapter 2 — Why Companies Transform (and Why Most Stall)

*Digital Transformation: From Zero to Expert · Part 1 — Start Here: What Digital Transformation Actually Means*  
**Bhawani Shanker**

> **Where we are:** Step 2 of 24 · Part 1 (Start Here) · Previously: What digital transformation really means · Now: Why companies start transforming and why most get stuck halfway · Next: The Four Pillars of Transformation (C-O-B-P)  
> **One-sentence big idea:** Companies start transforming because the outside world forces their hand, yet they stall because old systems and old habits pull them backward.

---

## The bank with the five-star app and the ten-day wait

Consider a century-old regional bank called Crestline Bank. Young customers started leaving for phone-only banks that opened accounts in three minutes. Crestline's board panicked and hired an agency to build a gorgeous mobile app.

The app looked amazing. You could tap "Apply for Home Loan," upload photos of your pay stubs, and click submit in two minutes. Everyone applauded on launch day.

Here is what happened behind the curtain: the app emailed those photos to a shared inbox. A clerk printed the photos, typed the numbers into a 1998 mainframe (an old giant computer running the bank's core ledgers), and mailed a paper letter ten days later. Customers got furious, left one-star reviews, and the bank's transformation quietly stalled.

This story plays out in almost every industry. Understanding *why* companies feel pushed to change—and *what* quietly drags them to a halt—is the best defense against repeating Crestline's mistake.

---

## The four real triggers that push companies to transform

Companies rarely transform just for fun. Change is messy and expensive. Almost every real transformation starts because one or more of four external pressures become impossible to ignore.

```mermaid
flowchart LR
    T1["1. Customer Expectations (Instant and Easy)"] --> D["Decision to Transform"]
    T2["2. Agile Competitors (Faster and Cheaper Rivals)"] --> D
    T3["3. Cost Pressure (Thin Margins and Manual Waste)"] --> D
    T4["4. New Regulations (Privacy, Speed, and Compliance Rules)"] --> D
```

1. **Customer expectations:** People compare *your* service to the best app on their phone—not just to your direct competitors. If someone can track a grocery delivery to the exact minute, they will not tolerate a vague "your technician will arrive between 8 AM and 5 PM" window.
2. **Agile competitors:** Small, software-native newcomers do not carry decades of old rules or old hardware. They launch new features in weeks while traditional firms spend nine months debating in committees.
3. **Cost pressure:** Manual re-typing, paper handling, and constant error fixes eat profit margins alive. When inflation rises or prices drop, companies with bloated manual steps simply cannot compete.
4. **Regulation and compliance:** Governments constantly introduce stricter rules around data privacy (like GDPR), instant banking payments, e-invoicing, or safety reporting. Meeting these rules by hand becomes impossible at scale.

**Everyday analogy:** Think about fixing a leaky roof. Nobody climbs onto the roof on a sunny Saturday just because they love roofing. People fix the roof when rain starts dripping onto the sofa (cost pressure), the neighbor's house looks brand new (competitors), the family refuses to sit in the living room (customers), or the city inspector sends a notice (regulation).

---

## Legacy gravity and the "lipstick on a pig" trap

Once a company decides to change, it immediately hits two invisible walls.

### Wall 1: Legacy gravity

**Legacy gravity** is the heavy pull of old technology, old data, and old habits that keep dragging a company back to how it used to work. Legacy software is often tangled together like a bowl of cold spaghetti—pull one noodle, and three other systems break.

**Everyday analogy:** Trying to renovate an airplane *while it is still flying*. You cannot shut down the engines for six months to rewire the cockpit, because your passengers (current customers) are paying for today's flight. So teams get scared to touch core systems and only decorate the cabin.

### Wall 2: The "lipstick on a pig" trap

When teams avoid touching the messy core, they fall into the **lipstick on a pig** trap: building a slick website or mobile app on the front while leaving manual spreadsheets, emails, and copy-paste work on the back.

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as Shiny Mobile App
    participant S as Staff With Spreadsheets
    participant L as Old Core System
    C->>A: Submits request in 2 minutes
    A->>S: Drops CSV file into shared email inbox
    Note over S: Sits in queue for 3 days
    S->>L: Manually re-types data (20% typo rate)
    L-->>C: Sends confirmation 5 days later
```

Customers quickly notice the trick. A pretty front door does not hide a messy house behind it—in fact, it makes customers angrier because the app promised instant speed and delivered a week-long wait.

---

## The 5 most common stall patterns

Even when teams avoid cosmetic apps, programs still lose steam after 6 to 12 months. Almost every stalled effort falls into one of five patterns.

| Stall Pattern | What It Looks Like in Real Life | Why It Kills Momentum | Plain-English Fix |
| :--- | :--- | :--- | :--- |
| **1. Pilot Purgatory** | Twelve cute "innovation demos" that never serve real customers | Money runs out before any pilot scales into daily operations | Pick 1–2 core workflows and fund them all the way to full rollout |
| **2. Lipstick on a Pig** | Pretty new app wired to manual spreadsheets behind the scenes | Customers still wait days; staff does double data entry | Automate the hidden backend handoffs before celebrating launch |
| **3. Sponsor Drift** | CEO kicks off the project in January and disappears by April | Middle managers revert to old targets and block changes | Keep top leaders reviewing live customer metrics every two weeks |
| **4. Zombie Legacy** | New platform launches, yet nobody ever turns off the old system | Company pays double cost and maintains two conflicting databases | Set a firm retirement date for each old system before building |
| **5. Forgotten Frontline** | Leaders design new software without asking clerks, nurses, or drivers | Frontline workers hate the tool and quietly bypass it | Co-design workflows with frontline users from week one |

Notice a theme across all five patterns? None of them happen because "the coding language was wrong." They happen because leaders treated transformation as a side experiment instead of changing how the real business runs.

---

## How to beat legacy gravity without crashing the business

If you cannot shut down an old system overnight, how do winning companies replace it? They replace it **one small slice at a time**—a technique software architects call the **Strangler Fig pattern** (named after a vine that gradually grows around an old tree until it can stand on its own).

**Everyday analogy:** Imagine replacing an old wooden highway bridge. You do not blow up the wooden bridge while cars are driving on it! Instead, you build one new concrete lane right next to it, move half the cars over, verify it holds heavy trucks safely, move the remaining cars, and *only then* take down the wooden bridge.

```mermaid
flowchart LR
    S1["Phase 1: Move 1 Painful Workflow to New System"] --> S2["Phase 2: Prove Speed and Accuracy Live"]
    S2 --> S3["Phase 3: Shift Next Workflow Slice"]
    S3 --> S4["Phase 4: Shut Off Old Legacy System (No Zombies)"]
```

This slice-by-slice path beats both extremes:
- Unlike a scary "big bang" rewrite, customers never face a six-month outage.
- Unlike "lipstick on a pig," each slice genuinely retires old manual steps and old code behind the scenes.
- Every 60 to 90 days, the business sees measurable wins—which keeps sponsors excited and frontline teams on board.

---

## Easy way to remember this

Remember the **P-L-S-Z-F Stall Check** ("**P**lease **L**ook **S**traight at **Z**ombie **F**rontlines"):
- **P**ilot purgatory (demos that never scale)
- **L**ipstick on a pig (pretty front, manual back)
- **S**ponsor drift (executives vanish after kickoff)
- **Z**ombie legacy (old systems never get turned off)
- **F**orgotten frontline (daily workers never consulted)

If you spot even two of these inside your company, hit pause and fix them before spending another dollar on software.

---

## Hands-on Lab A: The "Lipstick on a Pig" Bottleneck Detector

This script calculates total customer wait time across a shiny frontend plus a manual backend. It proves why making a 2-minute app twice as fast barely helps if a manual spreadsheet queue sits behind it.

```python
# Lab 2A: Compare "Lipstick on a Pig" vs End-to-End Backend Modernization
def total_wait_minutes(steps: dict[str, int]) -> int:
    return sum(steps.values())


# Scenario 1: Original slow process (paper form + manual back office)
baseline = {
    "customer_submission": 15,
    "inbox_wait_queue": 2880,      # 2 days sitting in shared email
    "manual_spreadsheet_retype": 45,
    "legacy_batch_sync": 1440,     # 1 day overnight batch wait
}

# Scenario 2: "Lipstick on a Pig" (spend $500k to shrink submission from 15m to 2m)
lipstick = dict(baseline)
lipstick["customer_submission"] = 2

# Scenario 3: End-to-End Transformation (app + automated API directly to core)
transformed = {
    "customer_submission": 2,
    "inbox_wait_queue": 0,
    "manual_spreadsheet_retype": 0,
    "legacy_batch_sync": 1,        # Real-time automated check
}

t_base = total_wait_minutes(baseline)
t_lip = total_wait_minutes(lipstick)
t_trans = total_wait_minutes(transformed)

lip_reduction_pct = (t_base - t_lip) / t_base * 100
trans_reduction_pct = (t_base - t_trans) / t_base * 100

print(f"Baseline wait:    {t_base} mins ({t_base / 1440:.2f} days)")
print(f"Lipstick wait:    {t_lip} mins ({lip_reduction_pct:.2f}% faster)")
print(f"Transformed wait: {t_trans} mins ({trans_reduction_pct:.2f}% faster)")

assert lip_reduction_pct < 1.0, "Frontend-only polish should cut less than 1% of total wait"
assert trans_reduction_pct > 99.0, "End-to-end flow should cut over 99% of total wait"
print("Lab 2A: PASS")
```

### How to read the output
Spending half a million dollars to shrink customer submission from 15 minutes to 2 minutes only cut total wait time by **0.30%**. Removing the hidden email queue and batch wait cut wait time by **99.93%**. Always measure the whole customer clock, not just the app screen.

### 3 quick practice ideas
1. Add a `manual_error_rework_rate` (say 20%) that adds another 2,880 minutes whenever a clerk makes a typo.
2. Calculate the exact share of wait time caused by each step so you always know which bottleneck to fix first.
3. Model a "partial fix" that removes `inbox_wait_queue` while keeping `legacy_batch_sync` to see the middle-ground gain.

---

## Hands-on Lab B: Early-Warning Stall Scanner

This script inspects five health signals of an ongoing transformation and flags every active stall pattern before the budget burns out.

```python
# Lab 2B: Scan a transformation program for the 5 common stall patterns
def scan_program(metrics: dict) -> list[str]:
    flags = []
    if metrics["pilots_started"] >= 4 and metrics["pilots_scaled"] == 0:
        flags.append("Pilot Purgatory")
    if metrics["app_speed_score"] >= 80 and metrics["manual_handoffs_remaining"] >= 3:
        flags.append("Lipstick on a Pig")
    if metrics["days_since_exec_review"] > 30:
        flags.append("Sponsor Drift")
    if metrics["new_systems_launched"] >= 2 and metrics["legacy_systems_retired"] == 0:
        flags.append("Zombie Legacy")
    if metrics["frontline_feedback_sessions"] == 0:
        flags.append("Forgotten Frontline")
    return flags


troubled_program = {
    "pilots_started": 7,
    "pilots_scaled": 0,
    "app_speed_score": 92,
    "manual_handoffs_remaining": 5,
    "days_since_exec_review": 65,
    "new_systems_launched": 3,
    "legacy_systems_retired": 0,
    "frontline_feedback_sessions": 0,
}

healthy_program = {
    "pilots_started": 2,
    "pilots_scaled": 2,
    "app_speed_score": 88,
    "manual_handoffs_remaining": 0,
    "days_since_exec_review": 14,
    "new_systems_launched": 2,
    "legacy_systems_retired": 2,
    "frontline_feedback_sessions": 6,
}

troubled_flags = scan_program(troubled_program)
healthy_flags = scan_program(healthy_program)

print("Troubled program alerts:", troubled_flags)
print("Healthy program alerts: ", healthy_flags)

assert len(troubled_flags) == 5, "Should detect all 5 stall patterns"
assert len(healthy_flags) == 0, "Healthy program should have zero alerts"
print("Lab 2B: PASS")
```

### How to read the output
The scanner catches all five silent killers early—using simple counts anyone can gather in ten minutes without hiring expensive auditors.

### 3 quick practice ideas
1. Assign a severity level (`"HIGH"` or `"MEDIUM"`) to each stall pattern and sort the report by risk.
2. Add a `"health_grade"` (`A` through `F`) based on how many stall patterns are active.
3. Run the scanner on a real or imagined project at your workplace and see which single metric would be easiest to fix this month.

---

## 5 plain-English Q&As

**Q1: Why don't companies just delete their old legacy systems on day one?**  
Because those old systems usually process today's payroll, billing, and customer orders. Turning them off before the replacement is proven would stop revenue overnight. Smart teams replace them slice by slice.

**Q2: Are small pilot projects always bad?**  
Not at all! Small pilots are great for testing risky ideas cheaply. The trap is **Pilot Purgatory**—running endless demos without a clear plan (or budget) to roll winners out to real customers.

**Q3: How can I tell if my company is building "lipstick on a pig"?**  
Walk through one customer request from start to finish and count how many times a human has to export a CSV, copy-paste between two screens, or send an internal email. More than zero is a warning sign.

**Q4: What if our CEO says they support transformation, yet never shows up to reviews?**  
That is classic **Sponsor Drift**. People watch what leaders spend time on, not what they say in kickoff speeches. A 20-minute review every two weeks keeps everyone honest.

**Q5: Why do frontline workers resist new software so strongly?**  
Usually not because they hate technology—it is because nobody asked how their real shift works. When a new app adds twelve extra clicks during a busy rush, bypassing it is self-defense.

---

## 30-second chapter cheat sheet

- **Four real triggers:** Rising customer expectations, agile competitors, cost pressure, and stricter regulations.
- **Legacy gravity:** The heavy pull of old systems and old habits that makes changing core work feel scary.
- **Lipstick on a pig:** Putting a shiny app on top of slow, manual spreadsheets—it barely moves real customer wait time.
- **5 stall patterns:** Pilot Purgatory, Lipstick on a Pig, Sponsor Drift, Zombie Legacy, and Forgotten Frontline.
- **Rule of thumb:** Always measure end-to-end customer wait time and retire old systems as new ones go live.

**Next chapter — The Four Pillars of Transformation (C-O-B-P).**

---

## Technical References

1. [McKinsey & Company — Why Do Most Transformations Fail? A Conversation With Harry Robinson](https://www.mckinsey.com/capabilities/transformation/our-insights/why-do-most-transformations-fail-a-conversation-with-harry-robinson)
2. [Harvard Business Review — Why So Many High-Profile Digital Transformations Fail](https://hbr.org/2018/03/why-so-many-high-profile-digital-transformations-fail)
3. [MIT Sloan Management Review — Overcoming Legacy Debt in Digital Transformation](https://sloanreview.mit.edu/article/how-to-overcome-the-legacy-problem-in-digital-transformation/)
4. [Martin Fowler — Strangler Fig Application Pattern (Replacing Legacy Safely)](https://martinfowler.com/bliki/StranglerFigApplication.html)
5. [OECD — Going Digital: Shaping Policies, Improving Lives](https://www.oecd.org/en/publications/going-digital-shaping-policies-improving-lives_9789264312012-en.html)
