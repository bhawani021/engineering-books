# Chapter 22 — Drawing Clear Architecture Diagrams: ArchiMate and C4

*Enterprise Architecture: From Zero to Expert · Part 6 — The Architect’s Toolkit: Frameworks, Diagrams, Decisions, and Automated Checks*  
**Bhawani Shanker**

> **Where we are:** Step 22 of 34 · Part 6 (The Architect’s Toolkit) · Previously: EA Frameworks Made Simple (Ch 21) · Now: Drawing Clear Architecture Diagrams: ArchiMate and C4 · Next: Recording Decisions (ADRs) and Reference Blueprints (Ch 23)  
> **One-sentence big idea:** Stop drawing confusing whiteboard box-and-arrow soup — use **ArchiMate** to map how Business, Apps, and Tech connect across the whole company, **C4** to zoom into software like Google Maps, and **Diagrams-as-Code** in Git so pictures never go stale.

---

## Why Random Whiteboard Boxes Confuse Everyone

Walk into almost any software office and look at an architecture slide. You will see ten blue rectangles connected by mystery arrows.

One rectangle is a human team. The next rectangle is a database. The third is a whole mobile app, and the fourth is a tiny Python helper function. And what do the arrows mean? Does an arrow mean *"sends HTTP requests"*, *"owns"*, *"copies data nightly"*, or *"depends on"*? Nobody knows!

Engineers call this **boxes-and-arrows soup**. It wastes hours in meetings because every person reads a different story into the exact same drawing.

Think of it like **building a house without standard blueprint symbols**. If an electrician draws a square for a light switch and the plumber draws the exact same square for a water valve, someone is going to get a nasty surprise.

Modern Enterprise Architecture solves this with **two clean, complementary visual languages**: **ArchiMate** for the whole enterprise and **C4** for software zoom-ins.

---

## ArchiMate in Plain English: The Whole-Company Utility Map

**ArchiMate** (created by The Open Group, the same folks behind TOGAF) is a **standard visual language for showing how an entire company connects from top to bottom**.

Think of ArchiMate like a **city’s layered utility map**. One transparent sheet shows the **buildings and shops** (Business), the sheet below shows the **water pipes and subway lines** (Applications), and the bottom sheet shows the **power grid and underground tunnels** (Technology).

Because every layer uses a consistent color and clear relationship arrows, you can put your finger on **one server at the bottom** and trace straight up to see **which customer process stops working** if that server crashes!

| ArchiMate Layer | Classic Color | Plain-English Meaning | Everyday Example |
|---|---|---|---|
| **Motivation / Strategy** | Purple | *Why* we are building it | "Cut checkout failures by 50%" |
| **Business Layer** | Yellow | *People, capabilities, and processes* | Customer -> Place Order Process |
| **Application Layer** | Blue | *Software apps, APIs, and data stores* | Checkout Service, Payment API |
| **Technology Layer** | Green | *Cloud servers, networks, databases* | Kubernetes Cluster, Primary Postgres DB |

```mermaid
flowchart TB
    subgraph Biz["Business Layer (Yellow - What the Business Does)"]
        Cust["Customer"] --> Proc["Process: Complete Checkout"]
    end
    subgraph App["Application Layer (Blue - Software Systems)"]
        Web["Web Storefront App"]
        Pay["Payment Service API"]
    end
    subgraph Tech["Technology Layer (Green - Cloud & Servers)"]
        K8s["EU Kubernetes Cluster"]
        DB["Primary Payments Database"]
    end

    Proc -- "Served by" --> Web
    Proc -- "Served by" --> Pay
    Web -- "Calls" --> Pay
    Pay -- "Hosted on" --> K8s
    Pay -- "Stores data in" --> DB
```

Notice the superpower here: if an architect asks, *"What happens to our customers if `Primary Payments Database` goes offline?"*, ArchiMate lets you trace upward in two seconds: `Primary Payments Database -> Payment Service API -> Complete Checkout -> Customer`.

---

## The C4 Model in Plain English: Google Maps for Software

While ArchiMate shines across the whole company, software developers often find ArchiMate too broad when designing a single app. That is why Simon Brown created the **C4 Model** (*Context, Containers, Components, Code*).

Think of the C4 Model like **Google Maps zoom levels for software**. You never show street signs on a world map, and you never show continents on a floor plan. You pick the **exact zoom level** your audience needs:

1. **Level 1 — System Context (World Map):** Put your software system as **one big box** in the middle, surrounded by the **users** and **other external systems** it talks to. *Best for: Executives, product managers, and new hires.*
2. **Level 2 — Containers (City Blocks):** Zoom inside your system to show every **separately deployable thing** — web app, mobile app, API service, worker, database, message queue — and what protocol connects them (HTTPS, gRPC, SQL). *(Note: here "Container" means any runnable unit, not just Docker!)* *Best for: Architects and engineers.*
3. **Level 3 — Components (Room Layout):** Zoom inside **one single container** (like `Payment Service`) to show its main internal building blocks (Validator, Stripe Client, Ledger Writer). *Best for: Developers working inside that service.*
4. **Level 4 — Code (Furniture):** Zoom inside one component to show actual classes or interfaces. *Best for: Almost nobody to draw by hand — let your IDE generate it only when truly needed!*

```mermaid
flowchart LR
    L1["Level 1: Context<br/>(World Map: Users + Whole System)"] --> L2["Level 2: Containers<br/>(City Blocks: Apps, APIs, DBs)"]
    L2 --> L3["Level 3: Components<br/>(Room Layout: Modules Inside 1 App)"]
    L3 -. "Rarely Drawn by Hand" .-> L4["Level 4: Code<br/>(Furniture: Classes & Functions)"]
```

> **Pro tip:** Ninety percent of the time, **Level 1 (Context) and Level 2 (Containers)** give teams almost all the clarity they need with very little upkeep!

---

## The Exact Rule: When to Use ArchiMate vs. C4

People often argue *"Should our company use ArchiMate or C4?"* That is like arguing whether a carpenter should own a **tape measure or a hammer**. They do different jobs and fit together like puzzle pieces!

| Question you are answering | Best tool | Why |
|---|---|---|
| *"How do our business capabilities, apps, and cloud regions depend on each other?"* | **ArchiMate** | Connects Business, App, and Tech layers in one enterprise map |
| *"Which customer processes break if this shared ERP or cloud server fails?"* | **ArchiMate** | Built for cross-layer enterprise impact tracing |
| *"How does our new Payments system work, and what microservices & DBs are inside it?"* | **C4 (Levels 1 & 2)** | Clean Google Maps zoom for software engineers and product teams |
| *"How should developers structure modules inside the Payment API?"* | **C4 (Level 3)** | Clear room-by-room internal software layout |

**How they connect:** An **Application Component** box in your company’s ArchiMate map becomes the **Level 1 System** box when you zoom into C4!

```mermaid
flowchart TD
    Q{"What are you explaining?"}
    Q -- "Whole-Company Links<br/>(Business + Apps + Tech)" --> AM["Use ArchiMate<br/>(Enterprise Map & Impact Trace)"]
    Q -- "Inside One Software System<br/>(Users -> Apps -> DBs -> Modules)" --> C4["Use C4 Model<br/>(Zoom Levels 1-3)"]
    AM -. "Click one App to zoom in" .-> C4
```

---

## Diagrams-as-Code: Stop Diagrams from Going Stale

Even the cleanest ArchiMate or C4 diagram fails if it is drawn once in a drag-and-drop slide tool and forgotten on a dusty wiki. Six months later, the code has changed ten times and the diagram lies to every new hire.

The modern fix is **Diagrams-as-Code** — writing diagrams as simple plain-text files (using **Mermaid**, **Structurizr DSL**, or **PlantUML**) stored **inside the exact same Git repository as the code**.

Why teams love Diagrams-as-Code:
- **Updated in the same Pull Request:** Add a new Redis cache in code? Add one line to `architecture.mmd` in the same PR.
- **Real diffs and code reviews:** Reviewers see the exact text change (`+ CheckoutAPI --> RedisCache`) instead of guessing what moved in a PNG image.
- **Zero alignment fiddling:** The tool lays out boxes cleanly automatically so engineers focus on truth, not pixel-nudging.

---

## Easy way to remember this

Use **"City Map + Google Maps + Git" (A-C-G)**:

- **A — ArchiMate = City Utility Map:** Connects **Business (Yellow) -> Apps (Blue) -> Tech (Green)** across the whole enterprise.
- **C — C4 = Google Maps Zoom:** **Context** (World) -> **Containers** (City Blocks) -> **Components** (Rooms) -> **Code** (Furniture — skip drawing by hand!).
- **G — Git (Diagrams-as-Code):** Store text diagrams next to your code so diagrams evolve in every Pull Request.

---

## Hands-On Python Labs

Both labs use Python 3’s standard library only. Run them to trace a real cross-layer outage using an ArchiMate-style graph and to validate & auto-generate C4 Diagrams-as-Code.

### Lab A — ArchiMate Cross-Layer Impact Tracer

This script models an enterprise across **Technology -> Application -> Business** layers. When one database server goes down, it walks upward automatically to report every impacted application and customer business process.

```python
"""Lab 22A: ArchiMate Cross-Layer Impact Tracer (Tech -> App -> Business)."""
from collections import defaultdict, deque


def trace_outage_impact(
    nodes: dict[str, str],
    serves_edges: list[tuple[str, str]],
    failed_node: str,
) -> dict[str, list[str]]:
    """Walk upward along 'serves' links from a failed node to find all affected layers."""
    graph: dict[str, list[str]] = defaultdict(list)
    for source, target in serves_edges:
        graph[source].append(target)

    visited: set[str] = {failed_node}
    queue = deque([failed_node])
    impacted_by_layer: dict[str, list[str]] = defaultdict(list)

    while queue:
        current = queue.popleft()
        for nxt in graph[current]:
            if nxt not in visited:
                visited.add(nxt)
                layer = nodes[nxt]
                impacted_by_layer[layer].append(nxt)
                queue.append(nxt)

    return {layer: sorted(items) for layer, items in impacted_by_layer.items()}


def main() -> None:
    # Each element belongs to a clear ArchiMate layer
    elements = {
        "eu-postgres-primary": "Technology",
        "eu-k8s-cluster": "Technology",
        "payment-api": "Application",
        "refund-api": "Application",
        "catalog-api": "Application",
        "complete-checkout": "Business",
        "process-refund": "Business",
        "browse-products": "Business",
    }

    # Lower layers serve higher layers (source serves target)
    serves = [
        ("eu-postgres-primary", "payment-api"),
        ("eu-postgres-primary", "refund-api"),
        ("eu-k8s-cluster", "catalog-api"),
        ("payment-api", "complete-checkout"),
        ("refund-api", "process-refund"),
        ("catalog-api", "browse-products"),
    ]

    blast = trace_outage_impact(elements, serves, failed_node="eu-postgres-primary")
    print("Failure of eu-postgres-primary impacts:")
    for layer in ("Application", "Business"):
        print(f"  {layer} layer: {blast.get(layer, [])}")

    assert blast["Application"] == ["payment-api", "refund-api"]
    assert blast["Business"] == ["complete-checkout", "process-refund"]
    assert "browse-products" not in blast["Business"]
    print("Lab 22A: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Because ArchiMate connects Technology, Application, and Business with explicit links, an architect immediately proves that losing `eu-postgres-primary` breaks **Checkout** and **Refunds**, while **Browsing Products** stays completely online.

### Lab B — C4 Zoom-Level Linter & Diagrams-as-Code Generator

This script enforces C4 zoom discipline (catching diagrams that accidentally mix Code classes into a high-level Context view!) and generates ready-to-commit Mermaid text straight from structured data.

```python
"""Lab 22B: C4 Zoom-Level Validator & Mermaid Diagrams-as-Code Generator."""
from dataclasses import dataclass

# Allowed element kinds at each C4 zoom level
ALLOWED_BY_LEVEL: dict[int, set[str]] = {
    1: {"person", "system"},
    2: {"person", "container", "database", "external_system"},
    3: {"component", "database"},
}


@dataclass(frozen=True)
class C4Node:
    node_id: str
    label: str
    kind: str


def validate_c4_diagram(level: int, nodes: list[C4Node]) -> list[str]:
    """Catch zoom-level mixing (the #1 cause of messy diagrams)."""
    allowed = ALLOWED_BY_LEVEL[level]
    errors = []
    for n in nodes:
        if n.kind not in allowed:
            errors.append(
                f"Zoom mismatch at C4 Level {level}: '{n.label}' has kind '{n.kind}' (allowed: {sorted(allowed)})"
            )
    return errors


def generate_mermaid(nodes: list[C4Node], edges: list[tuple[str, str, str]]) -> str:
    """Turn structured model data into clean Mermaid Diagrams-as-Code."""
    lines = ["flowchart LR"]
    for n in nodes:
        lines.append(f'    {n.node_id}["{n.label} ({n.kind})"]')
    for src, dst, protocol in edges:
        lines.append(f'    {src} -- "{protocol}" --> {dst}')
    return "\n".join(lines)


def main() -> None:
    # Bad Level 1 diagram: mixes a low-level Code class into a Context view!
    messy_l1 = [
        C4Node("shopper", "Online Shopper", "person"),
        C4Node("store", "E-Commerce System", "system"),
        C4Node("helper", "TaxCalculator.py", "code_class"),
    ]
    bad_errors = validate_c4_diagram(level=1, nodes=messy_l1)
    print("Messy L1 check:", bad_errors)

    # Clean Level 2 (Container) diagram
    clean_l2 = [
        C4Node("shopper", "Online Shopper", "person"),
        C4Node("web", "Web Storefront", "container"),
        C4Node("pay_api", "Payment API", "container"),
        C4Node("pay_db", "Payments Postgres", "database"),
    ]
    edges_l2 = [
        ("shopper", "web", "HTTPS"),
        ("web", "pay_api", "JSON / HTTPS"),
        ("pay_api", "pay_db", "SQL / TLS"),
    ]
    good_errors = validate_c4_diagram(level=2, nodes=clean_l2)
    mermaid_src = generate_mermaid(clean_l2, edges_l2)
    print("\nGenerated C4 Level 2 Mermaid:\n" + mermaid_src)

    assert len(bad_errors) == 1 and "TaxCalculator.py" in bad_errors[0]
    assert good_errors == []
    assert 'pay_api -- "SQL / TLS" --> pay_db' in mermaid_src
    print("\nLab 22B: PASS")


if __name__ == "__main__":
    main()
```

**What this lab shows:** Automated C4 validation stops engineers from stuffing code-level details into executive Context diagrams, and generating Mermaid text from a single source of truth keeps diagrams accurate in Git forever.

**3 Quick Practice Ideas:**
1. In Lab A, add a fourth layer (`Motivation`) linking `complete-checkout` to a business goal like `"Q4 Revenue Target"` and trace all the way up to the CEO’s KPI.
2. In Lab B, add a check that fails if any arrow has an empty `protocol` label (no mystery unlabeled arrows!).
3. Pick one system at your job and write a 10-line Mermaid C4 Level 1 (Context) diagram for it in under 5 minutes.

---

## Review & Interview Q&A

**Q1: Why are informal whiteboard diagrams risky at enterprise scale?**  
**A:** Without shared shapes, zoom levels, or labeled arrows, different people read completely different meanings into the same diagram. That leads to missed dependencies, broken integrations, and slow onboarding.

**Q2: What does the word "Container" mean in C4 Level 2 — does it mean Docker?**  
**A:** No! In C4, a **Container** simply means any separately runnable or deployable unit — such as a web app, mobile app, microservice, background worker, serverless function, or database. It existed before Docker became famous.

**Q3: When should you draw C4 Level 4 (Code) diagrams by hand?**  
**A:** Almost never. Code changes every hour, so hand-drawn Level 4 diagrams go stale immediately. Invest your energy in **Level 1 (Context)** and **Level 2 (Containers)**, and use Level 3 (Components) only for tricky core services.

**Q4: How do ArchiMate and C4 work together in a large enterprise?**  
**A:** Use **ArchiMate** at the enterprise level to connect Business capabilities, Applications, and Technology infrastructure across the whole company. When a delivery team needs to design or build one specific Application from that map, zoom into it using **C4 Levels 1–3**.

**Q5: Why store diagrams as text in Git instead of slide decks?**  
**A:** Diagrams-as-Code (like Mermaid or Structurizr DSL) live right beside the source code, get updated in the same Pull Requests, show clean line-by-line diffs, and never rot in a forgotten PowerPoint deck.

---

## 30-second chapter cheat sheet

- **Ban boxes-and-arrows soup:** Every box needs a clear type, every arrow needs a clear verb/protocol, and every diagram needs one consistent zoom level.
- **ArchiMate** is the **whole-company utility map** connecting **Business -> Applications -> Technology** so you can trace cross-layer impact fast.
- **C4** is **Google Maps for software**: **L1 Context** (World), **L2 Containers** (City Blocks), **L3 Components** (Rooms), **L4 Code** (skip drawing by hand).
- **Use both together:** ArchiMate across the enterprise; C4 when zooming inside a software system.
- **Adopt Diagrams-as-Code (Mermaid / Structurizr in Git)** so diagrams stay fresh with every Pull Request.

**Next chapter — Recording Decisions (ADRs) and Reference Blueprints.**

---

## References

- Simon Brown, *The C4 Model for Visualising Software Architecture* — https://c4model.com/
- The Open Group, *ArchiMate 3.2 Specification* — https://www.opengroup.org/archimate-forum
- Mermaid Documentation, *Diagrams-as-Code in Markdown & Git* — https://mermaid.js.org/
- Structurizr DSL, *C4 Models as Code* — https://structurizr.com/
- Gregor Hohpe, *The Software Architect Elevator* (Communicating Architecture Clearly, O’Reilly, 2020)
