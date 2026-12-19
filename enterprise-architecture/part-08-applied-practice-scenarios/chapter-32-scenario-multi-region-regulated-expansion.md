# Chapter 32 — Practice 4 (Level 4) — Expanding Globally Under Strict Country Data Laws

*Enterprise Architecture: From Zero to Expert · Part 8 — Step-by-Step Practice Scenarios*  
**Bhawani Shanker**

> **Where we are:** Step 32 of 34 · Part 8 (Practice Scenarios — Level 4 of 6) · Skills practiced: Ch 12, 17, 18, 19, 24 · Next: Practice 5 — Data Mesh and Safe Enterprise AI (Ch 33)  
> **One-sentence big idea:** To expand safely across strict privacy borders, keep the global front door blind to personal data, lock each country's customers and backups inside their own **Regional Cell**, and enforce residency and uptime rules automatically in CI/CD.

---

## The Situation (Plain Brief)

Meet **PayPulse**, a fast-growing US B2B SaaS and payments platform making `$180M` in annual recurring revenue across 14,000 US merchants. Today, PayPulse runs everything in one US cloud region (`us-east-1`).

The CEO just signed `$95M` in expansion deals across the **European Union (EU)** and **India (IN)**. You have **12 months** to launch safely in both markets without breaking a single country law or dropping a payment.

Four non-negotiable rules govern your design:
1. **Strict country data laws (Ch 12):** EU personal and payment data must stay inside the European Economic Area (**GDPR**). Indian personal and payment data must stay inside India (**India DPDP Act** and **RBI payment localization**).
2. **Tier-0 ledger reliability (Ch 18):** Payment ledgers need **`99.99%` uptime**, **`RTO <= 15 minutes`** (back online fast), and **`RPO = 0`** (zero lost money transactions).
3. **Zero Trust & Right-to-Erasure (Ch 12 & 19):** No shared cross-border database passwords, mutual TLS everywhere, and instant proof that a deleted customer's data is unreadable even in old backups.
4. **Continuous audit proof (Ch 24):** Regulators want automated weekly evidence—not a frantic 3-week spreadsheet scramble once a year.

---

## What Is Broken Today (As-Is)

If PayPulse simply turns on EU and India signups on today's architecture, it breaks the law on Day 1:

- **One global US database:** Every customer name, email, and payment row lands in Virginia (`us-east-1`). Storing Indian payment records only in the US violates RBI rules immediately.
- **One shared database encryption key:** If an EU citizen invokes GDPR Right-to-Erasure, deleting their live row leaves their personal details sitting inside 90 days of read-only backups.
- **Raw logs shipped to one US analytics bucket:** App servers dump full request logs (including customer emails and phone numbers) into a single US S3 bucket—creating silent cross-border PII leaks.
- **Manual 4-hour Disaster Recovery:** Failover today relies on a human-run wiki checklist that takes 4 hours—sixteen times slower than the 15-minute RTO target.

```mermaid
flowchart LR
    US["US Merchants"] --> Single["Single US Region (us-east-1)"]
    EU["EU Merchants (GDPR)"] -->|"ILLEGAL Cross-Border PII"| Single
    IN["India Merchants (DPDP + RBI)"] -->|"ILLEGAL Cross-Border Payments"| Single
    Single --> SharedDB["One Shared DB & One Shared Key"]
    Single --> GlobalLogs["US Raw Log Bucket (Leaks PII)"]
```

---

## Our Target Plan & Key ADR

Instead of trying to stretch one fragile database across three continents, we build **Sovereign Regional Cells**—connecting **Data Sovereignty (Ch 12)**, **Cloud Landing Zones (Ch 17)**, **Cell-Based DR (Ch 18)**, **Zero Trust (Ch 19)**, and **CI Fitness Functions (Ch 24)**.

Four simple building blocks make the whole system work:

1. **Zero-PII Global Router (Edge):** Sits at the global front door and stores *only* a tiny, anonymous lookup map: `tenant_id -> cell_id` (for example, `mer_eu_88 -> EU-Cell`). It holds zero names, zero emails, and zero card numbers, so routing never leaks personal data.
2. **Sovereign Regional Cells (`US`, `EU`, `IN`):** Each jurisdiction is a completely self-contained **Cloud Landing Zone (Ch 17)** with its own compute, local payment ledger, local analytics, and **in-country backup region**:
   - `US-Cell`: `us-east-1` (Primary) + `us-west-2` (In-country Backup)
   - `EU-Cell`: `eu-central-1` Frankfurt (Primary) + `eu-west-1` Dublin (In-country Backup)
   - `IN-Cell`: `ap-south-1` Mumbai (Primary) + `ap-south-2` Hyderabad (In-country Backup)
   Synchronous ledger replication *inside the same border* achieves `RPO = 0` and `RTO <= 15 min` without ever sending a byte across international lines.
3. **Zero Trust & Per-Customer Crypto-Shredding (Ch 12 & 19):** Every service authenticates with short-lived workload identity (`mTLS`), and every regional KMS key is locked inside its home country. Each customer's PII is encrypted with **their own unique key**—so erasing a customer destroys their key and instantly turns all old backups into scrambled noise.
4. **Automated Compliance Fitness Functions (Ch 24):** CI/CD checks every infrastructure pull request before merge. If any engineer accidentally points an India backup bucket to Singapore or enables raw PII export to a global dashboard, the build fails automatically.

```mermaid
flowchart TB
    Users["Global Merchants (US / EU / IN)"] --> Router["Zero-PII Global Edge Router (tenant_id -> cell_id only)"]

    subgraph USCell["US Sovereign Cell"]
        USP["us-east-1 Primary + Local KMS"] <-->|"Sync RPO=0"| USB["us-west-2 In-Country Backup"]
    end

    subgraph EUCell["EU Sovereign Cell (GDPR)"]
        EUP["Frankfurt Primary + EU KMS"] <-->|"Sync RPO=0"| EUB["Dublin In-Country Backup"]
    end

    subgraph INCell["India Sovereign Cell (DPDP + RBI)"]
        INP["Mumbai Primary + IN KMS"] <-->|"Sync RPO=0"| INB["Hyderabad In-Country Backup"]
    end

    Router --> USP
    Router --> EUP
    Router --> INP
    USP -.->|"Anonymized Metrics Only"| GlobalBI["Global Executive Rollup (Zero PII)"]
    EUP -.->|"Anonymized Metrics Only"| GlobalBI
    INP -.->|"Anonymized Metrics Only"| GlobalBI
```

### Key Decision — ADR-032: Sovereign Regional Cells Over One Global Multi-Region Database

- **Status:** Accepted · **Door type (Ch 23):** One-way door (very costly to unwind after customers onboard)
- **Context:** PayPulse must meet GDPR, India DPDP/RBI residency, `99.99%` availability, `RTO <= 15m`, and `RPO = 0` within 12 months.
- **Decision:** Deploy isolated **Regional Cells** with in-country primary/backup pairs and a Zero-PII global router. Global dashboards receive only aggregated, non-personal counts (e.g., total transaction volume per country).
- **Trade-offs accepted:** We run three regional stacks instead of one (`~18%` higher baseline cloud spend) and cannot run one cross-country SQL join over raw customer rows.
- **Why it wins:** A bad deploy or cloud outage in Europe never touches US or Indian merchants (small blast radius, Ch 18), and legal boundaries match physical infrastructure boundaries one-for-one.

---

## Step-by-Step Rollout (12-Month Plan)

We do not build three snowflake setups by hand. We build **one reusable Cell Blueprint** in Terraform/IaC and stamp it out safely:

```mermaid
flowchart LR
    P1["Months 1-3: Blueprint & Guardrails"] --> P2["Months 4-6: Launch EU-Cell + DR Drill"]
    P2 --> P3["Months 7-9: Launch IN-Cell + Erasure Audit"]
    P3 --> P4["Months 10-12: Migrate US-Cell + Global Audit"]
```

- **Months 1–3 (Blueprint & CI Guardrails):** Build the Zero-PII Global Router, reusable Sovereign Landing Zone module (Ch 17), regional KMS crypto-shredding library, and CI compliance gates (Ch 24).
- **Months 4–6 (`EU-Cell` Launch):** Deploy Frankfurt + Dublin cell. Strip PII from all cross-border telemetry. Run a live, timed regional failover drill proving `RTO <= 15 min` and `RPO = 0`. Onboard first EU pilot merchants.
- **Months 7–9 (`IN-Cell` Launch):** Stamp out the exact same blueprint in Mumbai + Hyderabad. Validate RBI local-storage audit logs and run a live DPDP crypto-shredding erasure test. Go live in India.
- **Months 10–12 (`US-Cell` Alignment & Certification):** Move existing US merchants onto the same `US-Cell` (`us-east-1` + `us-west-2`) dual-region standard, shut down the old global raw-log bucket, and pass external GDPR, DPDP/RBI, and SOC 2 audits.

---

## Easy way to remember this

Remember the **S-E-A-L** playbook—like watertight compartments inside a submarine:

- **S — Strip PII at the edge:** The global router only knows opaque IDs (`tenant_id -> cell_id`), never names or card data.
- **E — Enclose data in Regional Cells:** Every country's database, logs, and encryption keys stay strictly inside its own borders.
- **A — Always back up in-country:** Pair two regions *inside* the same legal zone (Frankfurt + Dublin, Mumbai + Hyderabad) so DR never breaks residency laws.
- **L — Lock rules in CI/CD:** Automate residency, KMS, and DR checks on every deploy so human mistakes get blocked before production.

---

## Hands-On Labs (Run Them Yourself!)

Both labs use only Python 3's built-in standard library. Save either script to a `.py` file and run `python3 <file>.py`.

### Lab 32A — Regional Cell Router, Country-Law Guard & Outage Isolation Simulator

This lab builds PayPulse's **Zero-PII Global Router**, enforces **country data residency**, runs **per-customer crypto-shredding**, and simulates a full primary-region outage in Europe to prove zero blast radius on US and India.

```python
from dataclasses import dataclass, field
import hashlib


@dataclass
class RegionalCell:
    cell_id: str
    jurisdiction: str
    primary_region: str
    backup_region: str
    primary_up: bool = True
    # Local KMS stores one encryption key per customer inside this country only
    local_kms: dict[str, str] = field(default_factory=dict)
    # Simulated encrypted rows stored in both live DB and immutable backups
    encrypted_backups: dict[str, str] = field(default_factory=dict)

    def active_region(self) -> str:
        return self.primary_region if self.primary_up else self.backup_region

    def write_customer_pii(self, customer_id: str, country_code: str, raw_pii: str) -> str:
        # Country-law guard: reject data that does not belong to this cell's border
        if country_code != self.jurisdiction:
            raise PermissionError(
                f"BLOCKED: Cannot store {country_code} PII inside {self.cell_id} ({self.jurisdiction})"
            )
        # Create a unique customer key inside this country's KMS
        key = hashlib.sha256(f"{self.cell_id}:{customer_id}:secret".encode()).hexdigest()[:16]
        self.local_kms[customer_id] = key
        # Store ciphertext (key + data hash) in live DB and read-only backups
        ciphertext = f"ENC[{key}:{raw_pii[::-1]}]"
        self.encrypted_backups[customer_id] = ciphertext
        return f"Stored in {self.active_region()} ({self.cell_id})"

    def read_customer_pii(self, customer_id: str) -> str:
        key = self.local_kms.get(customer_id)
        if not key:
            return "<UNREADABLE_CRYPTO_SHREDDED>"
        blob = self.encrypted_backups[customer_id]
        prefix = f"ENC[{key}:"
        if not blob.startswith(prefix):
            return "<UNREADABLE_KEY_MISMATCH>"
        return blob[len(prefix):-1][::-1]

    def crypto_shred(self, customer_id: str) -> None:
        # Destroy only the customer's key; old backups stay untouched but become noise
        self.local_kms.pop(customer_id, None)


class ZeroPIIGlobalRouter:
    def __init__(self, cells: dict[str, RegionalCell]) -> None:
        self.cells = cells
        # Only opaque IDs live globally -- zero names, emails, or card numbers!
        self.tenant_to_cell: dict[str, str] = {}

    def register_tenant(self, tenant_id: str, cell_id: str) -> None:
        self.tenant_to_cell[tenant_id] = cell_id

    def route(self, tenant_id: str) -> RegionalCell:
        return self.cells[self.tenant_to_cell[tenant_id]]


def main() -> None:
    cells = {
        "US-Cell": RegionalCell("US-Cell", "US", "us-east-1", "us-west-2"),
        "EU-Cell": RegionalCell("EU-Cell", "EU", "eu-central-1", "eu-west-1"),
        "IN-Cell": RegionalCell("IN-Cell", "IN", "ap-south-1", "ap-south-2"),
    }
    router = ZeroPIIGlobalRouter(cells)
    router.register_tenant("mer_us_01", "US-Cell")
    router.register_tenant("mer_eu_02", "EU-Cell")
    router.register_tenant("mer_in_03", "IN-Cell")

    # 1. Normal sovereign writes
    r_eu = router.route("mer_eu_02").write_customer_pii("cust_eu_9", "EU", "anna@berlin.de")
    r_in = router.route("mer_in_03").write_customer_pii("cust_in_7", "IN", "raj@mumbai.in")
    print("Sovereign writes:", r_eu, "|", r_in)

    # 2. Country-law guard blocks Indian data from landing in US-Cell
    blocked = False
    try:
        cells["US-Cell"].write_customer_pii("cust_in_8", "IN", "priya@delhi.in")
    except PermissionError as err:
        blocked = True
        print("Residency guard:", err)
    assert blocked is True

    # 3. GDPR right-to-erasure via crypto-shredding
    assert cells["EU-Cell"].read_customer_pii("cust_eu_9") == "anna@berlin.de"
    cells["EU-Cell"].crypto_shred("cust_eu_9")
    after_erasure = cells["EU-Cell"].read_customer_pii("cust_eu_9")
    print("EU backup read after crypto-shredding:", after_erasure)
    assert after_erasure == "<UNREADABLE_CRYPTO_SHREDDED>"

    # 4. Outage isolation: Frankfurt fails -> EU shifts to Dublin; US & IN untouched
    cells["EU-Cell"].primary_up = False
    print(
        "After EU-Primary outage -> Active regions:",
        f"US={cells['US-Cell'].active_region()},",
        f"EU={cells['EU-Cell'].active_region()},",
        f"IN={cells['IN-Cell'].active_region()}",
    )
    assert cells["EU-Cell"].active_region() == "eu-west-1"
    assert cells["US-Cell"].active_region() == "us-east-1"
    assert cells["IN-Cell"].active_region() == "ap-south-1"
    print("Lab 32A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Three tough regulatory and resilience rules work together cleanly in under 80 lines of code: cross-border writes fail immediately, deleting one KMS key shreds historical backups without rewriting tapes, and an EU primary outage fails over inside Europe while US and India run untouched.

---

### Lab 32B — Dual-Region Uptime, RTO/RPO & Compliance-Gate Checker

This lab models PayPulse's **CI/CD Compliance Fitness Function (Ch 24)**. Before any region deploys, it verifies dual-region uptime math (`>= 99.99%`), `RTO <= 15 min`, `RPO = 0`, in-country backup borders, local KMS keys, and zero cross-border PII egress.

```python
from dataclasses import dataclass

REGION_BORDER = {
    "us-east-1": "US",
    "us-west-2": "US",
    "eu-central-1": "EU",
    "eu-west-1": "EU",
    "ap-south-1": "IN",
    "ap-south-2": "IN",
    "ap-southeast-1": "SG",  # Singapore -- outside India!
}


@dataclass
class CellDeploySpec:
    name: str
    jurisdiction: str
    primary_region: str
    backup_region: str
    kms_region: str
    single_region_uptime: float
    rto_minutes: int
    rpo_minutes: int
    exports_raw_pii_globally: bool


def evaluate_compliance_gate(spec: CellDeploySpec) -> tuple[bool, list[str], float]:
    errors: list[str] = []
    # Parallel failover across two independent regions: 1 - (1 - a)^2
    combined_uptime = 1.0 - (1.0 - spec.single_region_uptime) ** 2

    if REGION_BORDER.get(spec.primary_region) != spec.jurisdiction:
        errors.append(f"Primary region {spec.primary_region} is outside {spec.jurisdiction}")
    if REGION_BORDER.get(spec.backup_region) != spec.jurisdiction:
        errors.append(f"Backup region {spec.backup_region} crosses {spec.jurisdiction} border!")
    if REGION_BORDER.get(spec.kms_region) != spec.jurisdiction:
        errors.append(f"KMS key region {spec.kms_region} is outside {spec.jurisdiction}")
    if combined_uptime < 0.9999:
        errors.append(f"Combined uptime {combined_uptime:.6f} below 0.9999 target")
    if spec.rto_minutes > 15:
        errors.append(f"RTO {spec.rto_minutes}m exceeds 15m Tier-0 limit")
    if spec.rpo_minutes > 0:
        errors.append(f"RPO {spec.rpo_minutes}m violates zero-data-loss ledger rule")
    if spec.exports_raw_pii_globally:
        errors.append("Raw PII telemetry export to global bucket is forbidden")

    return (len(errors) == 0), errors, combined_uptime


def main() -> None:
    specs = [
        CellDeploySpec("EU-Cell-Prod", "EU", "eu-central-1", "eu-west-1", "eu-central-1", 0.995, 10, 0, False),
        CellDeploySpec("IN-Cell-Prod", "IN", "ap-south-1", "ap-south-2", "ap-south-1", 0.995, 12, 0, False),
        # Misconfigured PR: backup points to Singapore (outside India!) + raw PII logging enabled
        CellDeploySpec("IN-Cell-BadPR", "IN", "ap-south-1", "ap-southeast-1", "ap-south-1", 0.995, 25, 5, True),
    ]

    results = {}
    for s in specs:
        passed, errs, uptime = evaluate_compliance_gate(s)
        results[s.name] = (passed, errs, uptime)
        status = "ALLOW DEPLOY" if passed else "BLOCK PR"
        print(f"- {s.name}: {status} (combined uptime={uptime * 100:.4f}%)")
        for e in errs:
            print(f"    x {e}")

    assert results["EU-Cell-Prod"][0] is True
    assert results["IN-Cell-Prod"][0] is True
    assert results["EU-Cell-Prod"][2] >= 0.9999
    assert results["IN-Cell-BadPR"][0] is False
    assert len(results["IN-Cell-BadPR"][1]) == 4
    print("Lab 32B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Pairing two `99.5%` in-country regions mathematically delivers `99.9975%` combined uptime (`> 99.99%`), and the automated CI gate catches all four violations in `IN-Cell-BadPR`—including the illegal Singapore backup—before a single server changes.

**3 Quick Practice Ideas:**
1. In Lab 32A, add a `UK-Cell` (`eu-west-2` London + in-country backup) and test that an EU tenant is blocked from writing into `UK-Cell`.
2. In Lab 32B, add a check requiring `primary_region != backup_region` so a copy-paste typo can never use the same region as its own backup.
3. Sketch what happens if a single multinational customer has offices in both the US and Germany—how would you split their tenant into two regional sub-accounts?

---

## 5 Realistic Panel & Executive Questions

**Q1 (General Counsel): "How do we prove to EU and Indian regulators that customer data never accidentally leaves the country during a disaster?"**  
**A:** Our backup regions live strictly inside the same legal boundary—Dublin backs up Frankfurt, and Hyderabad backs up Mumbai. On top of that, our CI/CD compliance gate blocks any infrastructure change that replicates storage or KMS keys across borders, giving auditors automated weekly proof.

**Q2 (CFO): "Running three separate regional cells sounds expensive. Why not keep one big US database and just turn on extra encryption?"**  
**A:** Encryption alone does not satisfy RBI payment localization or strict sovereign residency contracts—the physical bytes must stay in-country. The `~18%` extra baseline infrastructure cost unlocks `$95M` in EU and India pipeline while cutting our global outage blast radius by two-thirds.

**Q3 (VP of Product): "If data stays in three separate cells, how will executives see global revenue on Monday morning?"**  
**A:** Each cell runs a tiny local aggregator that sends only **anonymized totals**—such as total daily volume and transaction counts by country—to our global executive dashboard. Leadership gets real-time global numbers with zero personal data ever crossing a border.

**Q4 (CISO): "When an EU user asks to be deleted under GDPR, how do we delete them from immutable 90-day disaster backups?"**  
**A:** We use per-customer **crypto-shredding**. Every user's personal fields are encrypted with their own unique KMS key inside their home cell. Deleting that single key renders every old backup copy permanently unreadable in seconds.

**Q5 (VP of Engineering): "Our developers don't want to maintain three different codebases for US, EU, and India!"**  
**A:** They won't. All three cells run the **exact same application code and Terraform blueprint**, differing only in a small regional config file (region pair, KMS vault, and border policy). Write once, test in CI, and roll out cell-by-cell so any bug stops at the first cell.

---

## 30-second scenario cheat sheet

- **Zero-PII Global Router:** Keep global state tiny and anonymous (`tenant_id -> cell_id`); never route personal data through a foreign hub.
- **Sovereign Regional Cells:** Lock compute, payment ledgers, raw logs, and KMS keys inside each legal border (`US`, `EU`, `IN`).
- **In-Country Dual-Region DR:** Achieve `99.99%` uptime, `RTO <= 15m`, and `RPO = 0` by pairing two regions inside the *same* country/zone.
- **Per-Customer Crypto-Shredding:** Destroy one user's regional KMS key to honor right-to-erasure across live databases and immutable backups.
- **Compliance-as-Code (Ch 24):** Enforce border rules, KMS placement, and RTO/RPO checks automatically on every CI/CD pull request.

**Next chapter — Practice 5 (Level 5) — Building a Data Mesh and Safe Enterprise AI Platform.**

---

## References

- European Union General Data Protection Regulation (GDPR), Chapter V (*Transfers of Personal Data to Third Countries*) — https://gdpr-info.eu/
- Government of India: *The Digital Personal Data Protection Act, 2023 (DPDP Act)* & Reserve Bank of India (RBI) *Storage of Payment System Data Directive* — https://www.rbi.org.in/
- AWS Architecture Whitepaper: *Reducing Scope of Impact with Cell-Based Architecture* — https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/
- NIST Special Publication 800-207: *Zero Trust Architecture* — https://csrc.nist.gov/publications/detail/sp/800-207/final
- Neal Ford, Rebecca Parsons & Patrick Kua, *Building Evolutionary Architectures* (2nd ed., O'Reilly, 2022)
