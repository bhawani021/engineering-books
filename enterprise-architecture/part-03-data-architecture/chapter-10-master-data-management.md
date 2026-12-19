# Chapter 10 — Master Data Management and One Source of Truth

*Enterprise Architecture: From Zero to Expert · Part 3 — Pillar 2 (D): Data Architecture*  
**Bhawani Shanker**

> **Where we are:** Step 10 of 34 · Pillar 2 of 4 (D in B-D-A-T: Data) · Previously: Enterprise Data Basics and Data Modeling (Ch 9) · Now: Master Data Management and One Source of Truth · Next: Analytics Platforms: Warehouses, Lakes, Lakehouses, and Data Mesh (Ch 11)  
> **One-sentence big idea:** Pick one clear boss for every core business fact and merge duplicates with clear rules, so Sales, Billing, and Shipping stop arguing over who the customer really is.

---

## Why Three Departments Have Three Versions of One Customer

Meet your best customer, Priya Nair. Six months ago she moved apartments and updated her shipping address in the mobile app. Last month she updated her billing email with Finance. Meanwhile, Sales still has her old phone number and spelled her name "P. Nayar" at a trade show.

Now three systems hold three conflicting records for the same person. Marketing sends her duplicate coupons. Shipping delivers a package to her old landlord. The CFO's report counts her as two separate customers.

Think of it like a big family where Mom has your old phone number, Dad has your work email, and your sister has your new apartment address. Nobody has one complete contact card until the family agrees on a single shared address book.

---

## System of Record vs. Copies

To fix conflicting data, every core fact needs one clear boss. In architecture, that boss is called the **System of Record (`SoR`)**—the single authoritative system allowed to own and certify a piece of data.

Every other app that keeps a local copy for speed is just a **copy** (sometimes called a *System of Reference*). Copies may read the truth, but they never invent a competing version.

Here is a practical twist that surprises beginners: **different fields of the same customer can have different bosses.**

| Customer field | Authoritative boss (System of Record) | Why |
|---|---|---|
| Legal name & Tax ID | Billing / ERP | Checked against invoices and tax filings |
| Verified shipping address | Shipping / Warehouse (WMS) | Confirmed by carrier delivery scans |
| Contact preferences | CRM / Customer Portal | Updated directly by the customer |

Agreeing on who owns which field ends 80% of cross-department data arguments overnight.

---

## Master Data Management (MDM) and Golden Records

**Master Data Management (`MDM`)** is the process and tooling that creates one clean, trusted view of your core business nouns (customers, products, suppliers) across all your apps. That single clean record is called a **Golden Record**—your "one source of truth."

Building a Golden Record takes two simple steps:

1. **Match duplicates (Entity Resolution):** Spot that `P. Nayar`, `Priya Nair`, and `priya.nair@mail.com` are actually the same human. You use **exact rules** first (same verified email or phone) and **fuzzy matching** second (similar spelling + same postal code).
2. **Pick the winning field (Survivorship Rules):** Once duplicates are grouped, follow clear written rules to choose the best value for each field—for example: *"For address, trust Shipping first; if empty, pick the most recently updated value."*

```mermaid
flowchart LR
    CRM["Sales CRM (P. Nayar, old phone, new email)"] --> Match["Step 1: Match Duplicates (Entity Resolution)"]
    ERP["Billing ERP (Priya Nair, verified Tax ID)"] --> Match
    WMS["Shipping WMS (Priya Nair, verified new address)"] --> Match
    Match --> Surv["Step 2: Apply Survivorship Rules (Pick Best Field)"]
    Surv --> Gold["Golden Record (Priya Nair, Verified Tax ID, New Address, New Email)"]
```

Without explicit survivorship rules, whoever ran their nightly script last silently overwrites everyone else's clean data.

---

## The Four MDM Styles: Lightest to Strictest

Not every company needs a massive central hub on day one. `MDM` comes in four styles, arranged from fastest and cheapest to strictest and most powerful:

```mermaid
flowchart LR
    R["1. Registry (Phonebook Index Only)"] --> C1["2. Consolidation (Nightly Copy for Reports)"]
    C1 --> C2["3. Coexistence (Hub Syncs Fixes Back)"]
    C2 --> H["4. Central Hub (Everyone Writes Here Directly)"]
```

| MDM style | Everyday analogy | How it works | Best used when |
|---|---|---|---|
| **1. Registry** | A phonebook index | Leaves data inside source apps; stores only a cross-reference ID linking duplicates | Fast first step with zero changes to legacy apps |
| **2. Consolidation** | A nightly summary binder | Copies data into an `MDM` hub to build Golden Records for reporting, but does not write back | You need clean dashboards and executive counts quickly |
| **3. Coexistence** | Two-way contact sync | Hub builds the Golden Record and pushes clean updates back to Sales, Billing, and Shipping | Operational apps need accurate data but cannot be replaced yet |
| **4. Central Hub** | One master vault | Every app reads and writes core master data directly in the central hub | Greenfield platforms or strict regulated industries (banking, healthcare) |

Most healthy enterprises start with **Consolidation** to fix reporting quickly, then graduate to **Coexistence** for their highest-value entities (usually Customer and Product).

---

## Reference Data: Small Codes, Big Damage

While Master Data holds unique entities (millions of customers), **Reference Data** holds the small standard lookup lists every app uses: country codes (`ISO 3166`: `US`, `IN`, `DE`), currency codes (`ISO 4217`: `USD`, `INR`, `EUR`), tax rates, and order statuses.

Reference data looks tiny and boring—until one team stores `"USA"`, another stores `"United States"`, and a third stores `"U.S."`. Suddenly, a simple query for US revenue misses two-thirds of the company's sales.

Treat Reference Data like shared street signs: maintain one small, versioned catalog of official codes, publish it to every app, and reject unknown values at the front door.

---

## Common MDM Pitfalls (and How to Dodge Them)

Many companies spend millions on `MDM` software and still end up with dirty data. Almost every failure comes down to three avoidable mistakes:

1. **Starting with every domain at once.** Trying to unify Customers, Products, Suppliers, Locations, and Employees in one giant project takes three years and dies from fatigue. Pick **one** high-pain entity first (usually Customer or Product) and prove value in 90 days.
2. **Buying a tool before naming owners.** Software cannot decide whether Sales or Billing wins an address dispute. Write plain-English survivorship rules and assign a human owner *before* configuring any matching engine.
3. **Forgetting to fix the front door.** Cleaning duplicates every night while your signup form still lets users type `"U.S.A."` or skip email verification is like mopping the floor while the faucet is still open. Add validation right at data entry.

```mermaid
flowchart LR
    Entry["Front-Door Validation (Block Bad Formats Early)"] --> Match2["Match & Deduplicate (MDM Engine)"]
    Match2 --> Owner["Human Steward Review (Edge Cases Only)"]
    Owner --> Pub["Publish Clean Golden Record (To All Apps)"]
```

---

## Easy way to remember this

- **Golden Record formula:** **Match** the duplicates → **Pick** winning fields (Survivorship) → **Share** the truth.
- **Four MDM styles = R-C-C-C:** **R**egistry points, **C**onsolidation collects, **C**oexistence syncs back, **C**entral Hub owns it all.
- **System of Record rule:** Every core field gets **one boss**; everyone else holds a copy.
- **Reference Data rule:** Standardize tiny codes (`US`, `INR`) early so dashboards never split one country into four spelling variants.

---

## Hands-On Labs

### Lab A — Matching Duplicates and Building a Golden Record

This lab takes messy records for the same customer from Sales, Billing, and Shipping, matches duplicates, and applies clear field-level **Survivorship Rules** to assemble one Golden Record.

```python
# Lab A: Entity resolution + Survivorship rules -> Golden Record
from dataclasses import dataclass
from difflib import SequenceMatcher


@dataclass
class SourceRecord:
    source: str       # "CRM", "ERP", or "WMS"
    name: str
    email: str
    phone: str
    address: str
    updated_at: str   # ISO date YYYY-MM-DD


# Trust rank per field: first source in list wins if non-empty
SURVIVORSHIP_RULES = {
    "name": ["ERP", "CRM", "WMS"],      # Billing legal name is most trusted
    "email": ["CRM", "ERP", "WMS"],     # Customer portal / CRM owns email
    "phone": ["CRM", "WMS", "ERP"],
    "address": ["WMS", "ERP", "CRM"],   # Shipping verified address wins
}


def normalize(text: str) -> str:
    return " ".join(text.strip().lower().split())


def is_same_person(a: SourceRecord, b: SourceRecord) -> bool:
    """Exact match on email/phone, or fuzzy name match + same phone digits."""
    if a.email and normalize(a.email) == normalize(b.email):
        return True
    if a.phone and a.phone == b.phone:
        return True
    name_score = SequenceMatcher(None, normalize(a.name), normalize(b.name)).ratio()
    return name_score >= 0.85 and a.address and normalize(a.address) == normalize(b.address)


def build_golden_record(records: list[SourceRecord]) -> dict[str, str]:
    by_source = {r.source: r for r in records}
    golden: dict[str, str] = {}

    for field, priority in SURVIVORSHIP_RULES.items():
        # Pick the highest-trust source that has a non-empty value
        winner = ""
        for src in priority:
            val = getattr(by_source[src], field) if src in by_source else ""
            if val.strip():
                winner = val.strip()
                break
        golden[field] = winner

    # Record freshest timestamp across all merged records
    golden["last_verified"] = max(r.updated_at for r in records)
    return golden


if __name__ == "__main__":
    crm = SourceRecord("CRM", "P. Nayar", "priya.nair@mail.com", "+91-98000-11111", "Old Lane 12", "2026-04-10")
    erp = SourceRecord("ERP", "Priya Nair", "priya.nair@mail.com", "", "Old Lane 12", "2026-03-01")
    wms = SourceRecord("WMS", "Priya Nair", "", "+91-98000-11111", "44 Lakeview Rd, Bengaluru", "2026-05-02")

    assert is_same_person(crm, erp)
    assert is_same_person(crm, wms)

    golden = build_golden_record([crm, erp, wms])
    print("Golden Record:", golden)

    assert golden["name"] == "Priya Nair"                     # ERP won
    assert golden["email"] == "priya.nair@mail.com"           # CRM won
    assert golden["address"] == "44 Lakeview Rd, Bengaluru"   # WMS won
    assert golden["last_verified"] == "2026-05-02"
    print("Lab A: PASS")
```

**What just happened:** Even though none of the three systems had a complete, accurate record on its own, matching on email/phone grouped them together and field-level survivorship rules pulled the legal name from `ERP`, email from `CRM`, and verified address from `WMS`.

**Three quick practice ideas:**
1. Add a tie-breaker rule: when two sources share the same trust rank, pick the newer `updated_at`.
2. Add a second customer (`Rohan Das`) and write a clustering loop that outputs one Golden Record per cluster.
3. Add a `confidence_score` that flags uncertain matches (0.70–0.85) for human Data Steward review.

---

### Lab B — Reference Data Guard and MDM Style Picker

This lab normalizes messy country and currency inputs against an official Reference Data catalog (rejecting invalid codes) and recommends the right MDM style for a company's maturity.

```python
# Lab B: Reference data normalizer + MDM style recommender
VALID_COUNTRIES = {"IN", "US", "DE", "GB"}
COUNTRY_ALIASES = {
    "india": "IN",
    "u.s.": "US",
    "usa": "US",
    "united states": "US",
    "germany": "DE",
    "uk": "GB",
}
VALID_CURRENCIES = {"INR", "USD", "EUR", "GBP"}


def standardize_reference(country_raw: str, currency_raw: str) -> tuple[str, str]:
    c_clean = country_raw.strip().lower()
    country = COUNTRY_ALIASES.get(c_clean, country_raw.strip().upper())
    currency = currency_raw.strip().upper()

    if country not in VALID_COUNTRIES:
        raise ValueError(f"Unknown country code: {country_raw!r}")
    if currency not in VALID_CURRENCIES:
        raise ValueError(f"Unknown currency code: {currency_raw!r}")
    return country, currency


def recommend_mdm_style(
    can_modify_source_apps: bool,
    needs_operational_sync: bool,
    greenfield_central_write: bool,
) -> str:
    """Pick the lightest MDM style that actually solves the business need."""
    if greenfield_central_write and can_modify_source_apps:
        return "Central Hub"
    if needs_operational_sync and can_modify_source_apps:
        return "Coexistence"
    if not needs_operational_sync and can_modify_source_apps:
        return "Consolidation"
    return "Registry" if not needs_operational_sync else "Consolidation"


if __name__ == "__main__":
    # Normalize messy inputs into clean ISO codes
    assert standardize_reference("United States", "usd") == ("US", "USD")
    assert standardize_reference("india", "INR") == ("IN", "INR")

    # Reject bogus reference codes at the door
    rejected = False
    try:
        standardize_reference("Atlantis", "USD")
    except ValueError as err:
        rejected = True
        print("Blocked bad reference code:", err)
    assert rejected

    # Verify MDM style recommendations
    style_1 = recommend_mdm_style(False, False, False)
    style_2 = recommend_mdm_style(True, True, False)
    style_3 = recommend_mdm_style(True, True, True)
    print("Recommended styles:", style_1, "->", style_2, "->", style_3)

    assert style_1 == "Registry"
    assert style_2 == "Coexistence"
    assert style_3 == "Central Hub"
    print("Lab B: PASS")
```

**What just happened:** Messy spellings like `"United States"` and `"usd"` were normalized into standard `ISO` codes (`US`, `USD`), fake codes like `"Atlantis"` were blocked immediately, and the advisor picked the lightest MDM style matching each organization's constraints.

**Three quick practice ideas:**
1. Add a country-to-currency check warning when an Indian domestic invoice uses `EUR` unexpectedly.
2. Add version numbers (`v2026.1`) to the reference catalog so historical reports can look up retired tax codes.
3. Extend `recommend_mdm_style` to include estimated timeline and migration risk for each style.

---

## Plain-English Review & Interview Q&A

**Q1. What is a System of Record (`SoR`) in one sentence?**  
It is the single authoritative system trusted to own and certify a specific piece of business data; every other system only holds a copy.

**Q2. Can one customer have more than one System of Record?**  
Yes—at the *field* level. Billing can be the System of Record for a customer's tax ID while Shipping is the System of Record for their verified delivery address, and `MDM` merges them into one Golden Record.

**Q3. What is a Survivorship Rule?**  
A clear, repeatable rule that decides which source system's value "survives" into the Golden Record when two systems disagree (for example, trusting verified Shipping addresses over Sales guesses).

**Q4. Why shouldn't every company jump straight to a Central Hub MDM?**  
Rewriting ten legacy apps to read and write to one new central hub takes years and often stalls. Starting with Registry or Consolidation delivers clean reporting in months, then you can add Coexistence sync where it pays off most.

**Q5. How is Reference Data different from Master Data?**  
Master Data lists unique business entities (Customer #9921, Product SKU-404). Reference Data lists the small, standardized codes used to classify them (`IN`, `USD`, `TAX_EXEMPT`).

---

## 30-second chapter cheat sheet

- **One boss per fact:** Assign a clear System of Record (`SoR`) for every core entity or field.
- **Golden Record = Match + Survive:** Link duplicates across apps, then pick the most trustworthy value per field using written Survivorship Rules.
- **Climb the MDM ladder:** Start light with **Registry** or **Consolidation** before paying the cost of **Coexistence** or a **Central Hub**.
- **Guard Reference Data:** Publish one official catalog of country, currency, and status codes and reject rogue spellings at entry.

---

**Next chapter — Analytics Platforms: Warehouses, Lakes, Lakehouses, and Data Mesh.**  
Once your master records are clean and trustworthy, where do you store terabytes of historical transactions so analysts and AI models can actually use them? Let's demystify Warehouses, Lakes, Lakehouses, and Data Mesh in plain English.

---

## References

1. David Loshin, *Master Data Management* (Morgan Kaufmann, 2008).
2. Dalton Cervo and Mark Allen, *Multi-Domain Master Data Management* (Morgan Kaufmann, 2015).
3. DAMA International, *DAMA-DMBOK* (2nd ed., 2017), Chapter 10: Reference and Master Data.
4. ISO 3166 Country Codes & ISO 4217 Currency Codes (International Organization for Standardization).
5. Martin Fowler, *Patterns of Enterprise Application Architecture* (Addison-Wesley, 2002).
