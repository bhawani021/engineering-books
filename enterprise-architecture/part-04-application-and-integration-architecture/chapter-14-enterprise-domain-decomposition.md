# Chapter 14 — Splitting the Business into Clean Domains

*Enterprise Architecture: From Zero to Expert · Part 4 — Pillar 3 (A): Application and Integration Architecture*  
**Bhawani Shanker**

> **Where we are:** Step 14 of 34 · Pillar 3 of 4 (A in B-D-A-T: Application) · Previously: Managing the Application Portfolio · Now: Splitting the Business into Clean Domains · Next: Choosing Application Styles: Monoliths to Microservices  
> **One-sentence big idea:** Split a giant, tangled business into clear domain neighborhoods—each with its own language, fence, and translator wall—so teams can ship fast without breaking each other's work.

---

## Why one giant "company model" always collapses

Once you inventory your apps (Chapter 13), you notice something painful. Five teams are editing the same giant database table called `CUSTOMERS`, and every time Billing adds a tax field, Shipping's warehouse label printer crashes.

Why does this happen? Because engineers tried to build one single, shared model of the entire company. In real life, large companies do not speak one single dialect—they are made of specialized neighborhoods doing very different jobs.

The practical cure is **Domain-Driven Design (DDD)**. Ignore the intimidating academic reputation. In plain English, DDD simply means: *draw your software boundaries along the same lines as the real business, and let each area use the exact words its people already speak.*

Think of it like a busy hospital. The Emergency Room, Pharmacy, and Billing Office all help the same human being, yet each department has its own room, its own clipboard, and its own shorthand. If you forced a surgeon and an insurance clerk to scribble on the exact same single sheet of paper at the same time, chaos would follow.

---

## Step 1: Sort every part of the business into Core, Supporting, or Generic

Not all parts of your business deserve the same engineering love. DDD asks you to sort your business domains (areas of work) into three simple buckets:

| Bucket | Plain-English meaning | BrightCart Retail example | How to staff & source it |
|---|---|---|---|
| **Core Domain** | Your secret sauce—why customers choose you over rivals | Smart Delivery Promising, Dynamic Pricing | Put your **best engineers** here; build custom software |
| **Supporting Subdomain** | Needed for your core to work, unique to you, but not a market winner | Warehouse Slot Scheduling, Promo Campaign Setup | Keep it **simple and clean**; small team or lean internal app |
| **Generic Subdomain** | Every company needs it and does it the same way | Payroll, Corporate Email, Tax Calculation, Auth | **Buy or rent SaaS**; never spend top talent rebuilding it |

```mermaid
flowchart LR
    subgraph CORE["Core Domain (Secret Sauce — Build Best)"]
        C1["Smart Delivery Promising"]
        C2["Dynamic Pricing Engine"]
    end
    subgraph SUP["Supporting Subdomains (Needed — Keep Simple)"]
        S1["Warehouse Slot Scheduling"]
        S2["Returns & Exchanges Desk"]
    end
    subgraph GEN["Generic Subdomains (Commodity — Buy/SaaS)"]
        G1["Employee Payroll"]
        G2["Transactional Email"]
        G3["Sales Tax Lookup"]
    end

    CORE -->|"Uses lean helpers"| SUP
    CORE -->|"Calls vendor APIs"| GEN
    SUP -->|"Calls vendor APIs"| GEN
```

Notice how cleanly this aligns with Chapter 13's Buy vs. Build rule. **Core = Build with your A-team. Supporting = Build simple. Generic = Buy or rent SaaS.**

---

## Step 2: Draw fences with Bounded Contexts

Here is the single biggest lightbulb moment in enterprise application architecture: **the same word means different things in different departments.**

Take the word **"Customer"** at BrightCart Retail:
- To **Sales & Marketing**, a Customer is a shopper with a wishlist, loyalty tier, and email opt-in.
- To **Billing**, a Customer is a legal payer with a credit limit, tax ID, and saved payment method.
- To **Shipping**, a Customer is simply a recipient name, street address, gate code, and delivery window.

If you jam all 80 fields into one giant `Customer` class shared by every app, all three teams are handcuffed together forever. Instead, you draw a clear fence around each area. That fence is called a **Bounded Context**.

In plain English, a **Bounded Context** is a fenced neighborhood where every word (like "Customer" or "Order") has one exact, agreed meaning (**Ubiquitous Language**) and one owning team controls the code and database inside the fence.

```mermaid
flowchart LR
    subgraph SALES["Sales Bounded Context"]
        SC["Customer\n(loyalty_tier, wishlist, email_opt_in)"]
    end
    subgraph BILL["Billing Bounded Context"]
        BC["Customer\n(tax_id, credit_limit, payment_token)"]
    end
    subgraph SHIP["Shipping Bounded Context"]
        SHC["Customer\n(recipient_name, address, gate_code)"]
    end

    ID["Shared Customer ID\n(CUST-9042)"] -.->|"Links quietly by ID only"| SC
    ID -.->|"Links quietly by ID only"| BC
    ID -.->|"Links quietly by ID only"| SHC
```

Think of Bounded Contexts like fenced backyards in a friendly neighborhood. Each family chooses how to arrange its own yard without asking permission from the whole street, while the shared street address (`CUST-9042`) lets mail find the right house.

---

## Step 3: Choose how neighborhoods talk (Context Maps)

Fences stop accidental mess, but neighborhoods still need to cooperate. When Checkout finishes an order, Shipping still needs to pack the box and Billing still needs to collect payment.

A **Context Map** is simply a plain diagram showing *how* two Bounded Contexts talk to each other. Textbooks list nine patterns, but in real enterprises you only need four to handle 95% of situations:

1. **Shared Kernel (Shared Small Library):** Two tightly allied teams agree to co-own one tiny shared library (for example, `Money(amount, currency)`). Use rarely—every change requires both teams to agree.
2. **Customer-Supplier (Friendly Upstream/Downstream):** An upstream team (Supplier, e.g., Catalog) serves a downstream team (Customer, e.g., Checkout) and plans API changes together in sprint planning.
3. **Open API / Open Host Service (Public Menu):** One context publishes a clean, versioned, well-documented API (like a restaurant menu) so ten other teams can self-serve without endless meetings.
4. **Anti-Corruption Layer — ACL (Translator Wall):** Your clean new app must talk to an ugly, 20-year-old legacy system whose fields are named `CUST_FLD_X9` and `STAT_CD = "04"`. You put a thin translator module at your fence that converts messy legacy payloads into your clean domain words.

```mermaid
flowchart LR
    OLD["Legacy Mainframe ERP\n(CUST_FLD_X9, STAT_CD='04')"]
    ACL["Anti-Corruption Layer (ACL)\nTranslator Wall"]
    NEW["Modern Delivery Context\n(CustomerId, OrderStatus.PAID)"]
    OHS["Catalog Context\n(Open Host API)"]
    CHK["Checkout Context\n(Customer)"]

    OLD -->|"Messy legacy codes"| ACL
    ACL -->|"Clean domain objects"| NEW
    OHS -->|"Versioned public API"| CHK
    OHS -->|"Versioned public API"| NEW
```

Think of an **Anti-Corruption Layer** like a universal travel power adapter. You do not rewire your laptop when you land in another country—you snap a small adapter onto the wall socket so foreign voltage never fries your clean hardware.

---

## Quick comparison: picking the right Context Map pattern

When two teams sit down to plan an integration, use this quick table to pick the cleanest pattern in under two minutes:

| Situation | Best pattern | Why it works |
|---|---|---|
| Two small, friendly teams share tiny math/currency helpers | **Shared Kernel** | Avoids copy-pasting basic value types, as long as the library stays tiny |
| One downstream team depends closely on one upstream team | **Customer-Supplier** | Both teams plan changes together so downstream is never surprised |
| One core context (like Catalog) serves 5+ different apps | **Open API (Open Host)** | One clean, versioned menu scales without endless team-to-team meetings |
| A modern app must talk to a legacy ERP, mainframe, or vendor | **Anti-Corruption Layer** | Keeps ugly legacy codes and broken schemas outside your clean domain |

A helpful rule for architects: **whenever you are unsure, default to Open API on the provider side and an Anti-Corruption Layer on the consumer side.** That single habit prevents 90% of cross-team coupling.

---

## Hands-on Labs (Python 3, stdlib only)

### Lab A — Domain Classifier & Talent Allocation Planner

This script classifies BrightCart's business domains into **Core**, **Supporting**, and **Generic**, checks whether senior engineers are accidentally trapped working on Generic commodity software, and recommends where to move them.

```python
# lab_14a_domain_classifier.py — Classify subdomains and audit engineer allocation
from dataclasses import dataclass


@dataclass(frozen=True)
class Subdomain:
    name: str
    uniqueness: int        # 1 (everyone does it same) to 5 (unique to us)
    business_impact: int   # 1 (low revenue impact) to 5 (high revenue impact)
    senior_engineers: int  # How many senior engineers are assigned today


def classify_subdomain(d: Subdomain) -> str:
    """Classify into CORE, SUPPORTING, or GENERIC."""
    if d.uniqueness >= 4 and d.business_impact >= 4:
        return "CORE"
    if d.uniqueness <= 2:
        return "GENERIC"
    return "SUPPORTING"


def audit_engineering_focus(domains: list[Subdomain]) -> dict:
    classification = {d.name: classify_subdomain(d) for d in domains}
    misplaced_seniors = [
        (d.name, d.senior_engineers)
        for d in domains
        if classification[d.name] == "GENERIC" and d.senior_engineers > 0
    ]
    starved_core = [
        d.name
        for d in domains
        if classification[d.name] == "CORE" and d.senior_engineers < 3
    ]
    return {
        "classification": classification,
        "misplaced_seniors": misplaced_seniors,
        "starved_core": starved_core,
        "reclaimable_seniors": sum(n for _, n in misplaced_seniors),
    }


if __name__ == "__main__":
    brightcart_domains = [
        Subdomain("Smart Delivery Promising", 5, 5, 2),
        Subdomain("Dynamic Pricing", 4, 5, 4),
        Subdomain("Warehouse Slot Scheduling", 3, 3, 2),
        Subdomain("In-House Payroll Engine", 1, 2, 3),
        Subdomain("Custom Email Sender", 1, 2, 2),
    ]

    report = audit_engineering_focus(brightcart_domains)
    for name, bucket in report["classification"].items():
        print(f"{name:26s} -> {bucket}")
    print("Misplaced senior engineers on Generic work:", report["misplaced_seniors"])
    print("Understaffed Core domains:", report["starved_core"])
    print("Senior engineers you can move to Core:", report["reclaimable_seniors"])

    assert report["classification"]["Smart Delivery Promising"] == "CORE"
    assert report["classification"]["Warehouse Slot Scheduling"] == "SUPPORTING"
    assert report["classification"]["In-House Payroll Engine"] == "GENERIC"
    assert report["reclaimable_seniors"] == 5
    assert report["starved_core"] == ["Smart Delivery Promising"]
    print("PASS")
```

**What this lab proves:** Many companies think they have a "hiring shortage" when they actually have a *domain allocation* problem—five senior engineers maintaining generic payroll and email tools while a Core domain is understaffed.

### Lab B — Anti-Corruption Layer (ACL) Translator Wall

Watch how a tiny Anti-Corruption Layer protects BrightCart's clean modern Shipping context from cryptic legacy mainframe codes, isolating legacy weirdness in one testable place.

```python
# lab_14b_anti_corruption_layer.py — Translate messy legacy records cleanly
from dataclasses import dataclass


@dataclass(frozen=True)
class ShippingOrder:
    """Clean domain model used inside the modern Shipping Bounded Context."""
    order_id: str
    recipient_name: str
    postal_code: str
    status: str        # "READY_TO_PACK", "ON_HOLD", or "CANCELLED"
    priority: str      # "EXPRESS" or "STANDARD"


class LegacyErpAcl:
    """Anti-Corruption Layer: converts cryptic ERP codes into clean domain terms."""
    STATUS_MAP = {
        "04": "READY_TO_PACK",
        "09": "ON_HOLD",
        "99": "CANCELLED",
    }

    def to_shipping_order(self, legacy_row: dict) -> ShippingOrder:
        raw_status = str(legacy_row.get("STAT_CD", "")).strip()
        if raw_status not in self.STATUS_MAP:
            raise ValueError(f"Unknown legacy status code: {raw_status!r}")

        # Legacy ERP packs priority inside flag 'X_PRIO' as 'Y'/'N'
        priority = "EXPRESS" if legacy_row.get("X_PRIO") == "Y" else "STANDARD"
        postal = str(legacy_row["ZIP_FLD_02"]).strip().upper()

        return ShippingOrder(
            order_id=f"ORD-{str(legacy_row['ORD_NBR']).strip()}",
            recipient_name=str(legacy_row["CUST_NM_1"]).strip().title(),
            postal_code=postal,
            status=self.STATUS_MAP[raw_status],
            priority=priority,
        )


if __name__ == "__main__":
    legacy_payloads = [
        {"ORD_NBR": " 8821 ", "CUST_NM_1": "  ANITA RAO ", "ZIP_FLD_02": "94107", "STAT_CD": "04", "X_PRIO": "Y"},
        {"ORD_NBR": " 8822 ", "CUST_NM_1": "  LIAM CHEN ", "ZIP_FLD_02": "10001", "STAT_CD": "09", "X_PRIO": "N"},
    ]

    acl = LegacyErpAcl()
    clean_orders = [acl.to_shipping_order(row) for row in legacy_payloads]
    for order in clean_orders:
        print(order)

    assert clean_orders[0] == ShippingOrder("ORD-8821", "Anita Rao", "94107", "READY_TO_PACK", "EXPRESS")
    assert clean_orders[1].status == "ON_HOLD"
    assert clean_orders[1].priority == "STANDARD"

    # Verify invalid legacy codes fail fast at the fence instead of corrupting downstream state
    failed_safely = False
    try:
        acl.to_shipping_order({"ORD_NBR": "8823", "CUST_NM_1": "SAM", "ZIP_FLD_02": "98101", "STAT_CD": "77"})
    except ValueError:
        failed_safely = True
    assert failed_safely is True
    print("PASS")
```

**What this lab proves:** None of your Shipping code ever has to know that `"04"` means ready-to-pack or that `X_PRIO == "Y"` means Express. When the old mainframe is finally replaced next year, you only swap out `LegacyErpAcl`—your Shipping app barely notices!

**Three quick practice ideas:**
1. Extend Lab A to flag **Supporting** domains that have more senior engineers than a **Core** domain.
2. Add a second translator method to Lab B that maps clean Shipping updates (`"DISPATCHED"`) *back* into legacy ERP status code `"07"`.
3. Pick one overloaded word at your own workplace (like `Account`, `Product`, or `User`) and write down how three different departments define it differently.

---

## Easy way to remember this

Remember **C-S-G + Fences + Adapters**:
- **C-S-G (Core, Supporting, Generic):** Put your **A-team on Core**, keep **Supporting simple**, and **buy Generic**.
- **Bounded Context = Fenced Yard:** Same word ("Customer") can safely mean different things in different yards.
- **Anti-Corruption Layer (ACL) = Travel Adapter:** Translate ugly legacy codes at the border so they never leak into your clean new code.

---

## Review and interview Q&A

**1. What is Domain-Driven Design (DDD) in one plain sentence?**  
It is organizing your software boundaries and code vocabulary to mirror the real business areas so teams stay aligned and independent.

**2. Why is one company-wide `Customer` database table usually a bad idea?**  
Because Sales, Billing, and Shipping need completely different fields and change on different schedules. Putting them in one shared table forces teams to coordinate every tiny schema change and causes surprise breakages.

**3. How do you tell the difference between a Core domain and a Generic subdomain?**  
Ask: *"If we did this twice as well as competitors, would customers pay us more or switch to us?"* If yes, it is **Core**. If customers simply expect it to work cleanly (like payroll or password reset), it is **Generic**.

**4. When should you build an Anti-Corruption Layer (ACL)?**  
Whenever a clean, strategic application has to integrate with a legacy system, third-party vendor, or newly acquired company whose data model is messy or outside your control.

**5. What is the danger of using a Shared Kernel between too many teams?**  
A Shared Kernel couples everyone who imports it. If five teams share a big model library, a small edit by one team can break builds or require synchronized releases across all five teams—prefer an Open API instead.

---

## 30-second chapter cheat sheet

- **Classify every domain as Core, Supporting, or Generic** so your best engineers build your secret sauce instead of reinventing payroll.
- **Use Bounded Contexts to draw clear fences** around each business neighborhood so terms like "Customer" stay simple and unambiguous inside each fence.
- **Link contexts by IDs, not giant shared tables,** keeping each team free to evolve its own internal model.
- **Map relationships with 4 practical patterns:** Shared Kernel (tiny & rare), Customer-Supplier, Open API (self-serve menu), and Anti-Corruption Layer (translator wall against legacy mess).

**Next chapter — Choosing Application Styles: Monoliths to Microservices.**

---

## References

1. Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software*, Addison-Wesley.
2. Vlad Khononov, *Learning Domain-Driven Design*, O'Reilly Media (especially Core/Supporting/Generic and Context Mapping).
3. Vaughn Vernon, *Domain-Driven Design Distilled*, Addison-Wesley.
4. Matthew Skelton and Manuel Pais, *Team Topologies*, IT Revolution Press (aligning team boundaries with Bounded Contexts).
5. Martin Fowler, *Bounded Context* and *Anti-Corruption Layer* bliki articles, martinfowler.com.
