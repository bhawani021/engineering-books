# Enterprise Architecture: From Zero to Expert

**Bhawani Shanker**

A plain-English, step-by-step guide to Enterprise Architecture—written so someone starting with zero background can understand every concept on the first read, remember it easily with everyday analogies and 30-second cheat sheets, and apply everything in progressive real-world practice scenarios.

## How This Book Flows (Easy Memory Map)

1. **Part 1 (Ch 1–4) — Start Here:** What Enterprise Architecture is, its core building words, and exact boundaries across architect and non-architect teams.
2. **Parts 2–5 (Ch 5–20) — The Four Pillars in Exact `B-D-A-T` Order** (*"Business Drives Apps & Tech"*):
   - **Part 2 (B) — Business:** Strategy, operating models, capabilities, value streams, and teams.
   - **Part 3 (D) — Data:** Data modeling, one source of truth (MDM), analytics/Data Mesh, privacy, and country rules.
   - **Part 4 (A) — Application:** Portfolio management (TIME), clean domains, app styles, and enterprise integration.
   - **Part 5 (T) — Technology:** Cloud landing zones, uptime & DR, Zero Trust security, and developer platforms.
3. **Part 6 (Ch 21–24) — The Architect’s Toolkit:** Frameworks (TOGAF, Zachman, FEAF), clear diagrams (ArchiMate, C4), decision records (ADRs), and automated CI checks.
4. **Part 7 (Ch 25–28) — Running EA in the Real World:** Fast guardrail governance, money/FinOps, fixing legacy systems, enterprise AI, and executive leadership.
5. **Part 8 (Ch 29–34) — Step-by-Step Practice Scenarios (Level 1 → Level 6 Master Capstone):** Six hands-on case studies ramping smoothly from one focused problem to a full 3-year Chief Architect roadmap.

---

## Table of Contents

### Part 1 — Foundations and Boundaries of Enterprise Architecture

| Chapter | Title | What you will remember |
|---:|---|---|
| 1 | [What Is Enterprise Architecture?](part-01-foundations-and-boundaries/chapter-01-what-is-enterprise-architecture.md) | City plan vs. house blueprint; **B-D-A-T** (*Business Drives Apps & Tech*) |
| 2 | [Core EA Concepts, Principles, and Stakeholders](part-01-foundations-and-boundaries/chapter-02-core-concepts-principles-stakeholders.md) | As-Is → Transition → To-Be maps; ABB vs. SBB; 4-part rules; stakeholder views |
| 3 | [The Boundaries of Architecture Roles](part-01-foundations-and-boundaries/chapter-03-boundaries-of-architecture-roles.md) | Exact lines between Enterprise, Domain, Solution, Software, Cloud, Data, and Security Architects |
| 4 | [Boundaries with Non-Architecture Teams](part-01-foundations-and-boundaries/chapter-04-boundaries-with-adjacent-disciplines.md) | Where EA stops and Strategy, Product, PMO, Ops/SRE, Eng Mgmt, and Procurement start |

### Part 2 — Pillar 1 (B): Business Architecture

| Chapter | Title | What you will remember |
|---:|---|---|
| 5 | [Business Strategy, Goals, and Operating Models](part-02-business-architecture/chapter-05-strategy-motivation-operating-models.md) | Turning CEO goals into tech plans (**E-M-F-R**); 4 Operating Models (**D-C-R-U**) |
| 6 | [Business Capability Modeling](part-02-business-architecture/chapter-06-business-capability-modeling.md) | Stable *WHAT* vs. volatile *WHO/HOW*; L0–L2 maps; Red/Yellow/Green heatmaps |
| 7 | [Value Streams, Processes, and Customer Journeys](part-02-business-architecture/chapter-07-value-streams-processes-journeys.md) | **V-P-J** difference; plugging capabilities into value steps; Flow Efficiency |
| 8 | [Team Structure and Conway’s Law](part-02-business-architecture/chapter-08-organization-design-and-conways-law.md) | Org chart = software shape; Inverse Conway Move; 4 Team Topologies (**S-P-E-C**) |

### Part 3 — Pillar 2 (D): Data Architecture

| Chapter | Title | What you will remember |
|---:|---|---|
| 9 | [Enterprise Data Basics and Data Modeling](part-03-data-architecture/chapter-09-enterprise-data-fundamentals.md) | Conceptual/Logical/Physical zoom; Cash Register (OLTP) vs. Accountant (OLAP) |
| 10 | [Master Data Management and One Source of Truth](part-03-data-architecture/chapter-10-master-data-management.md) | Fixing duplicate Customer/Product records with Golden Records & Survivorship Rules |
| 11 | [Analytics Platforms: Warehouses, Lakes, Lakehouses, and Data Mesh](part-03-data-architecture/chapter-11-analytical-platforms-and-data-mesh.md) | Warehouse vs. Lake vs. Lakehouse (Bronze→Silver→Gold) vs. Data Mesh & Data Contracts |
| 12 | [Data Governance, Privacy, and Country Rules](part-03-data-architecture/chapter-12-data-governance-privacy-sovereignty.md) | Owner/Steward/Custodian; 4 data stickers; crypto-shredding; EU GDPR & India DPDP |

### Part 4 — Pillar 3 (A): Application and Integration Architecture

| Chapter | Title | What you will remember |
|---:|---|---|
| 13 | [Managing the Application Portfolio](part-04-application-and-integration-architecture/chapter-13-application-portfolio-management.md) | App inventory; 3 pace speeds; **T-I-M-E** grid; Buy vs. Build vs. SaaS |
| 14 | [Splitting the Business into Clean Domains](part-04-application-and-integration-architecture/chapter-14-enterprise-domain-decomposition.md) | Core vs. Supporting vs. Generic work; Bounded Contexts; Anti-Corruption Layers |
| 15 | [Choosing Application Styles: Monoliths to Microservices](part-04-application-and-integration-architecture/chapter-15-application-styles-and-modularity.md) | Modular Monolith vs. Microservices vs. Serverless vs. ERP; Distributed Monolith trap |
| 16 | [Connecting Applications Cleanly (Enterprise Integration)](part-04-application-and-integration-architecture/chapter-16-enterprise-integration-architecture.md) | Stopping `N*(N-1)/2` spaghetti; API Gateways, Event Buses, Sync vs. Async, B2B bridges |

### Part 5 — Pillar 4 (T): Technology, Cloud, Security, and Platform Architecture

| Chapter | Title | What you will remember |
|---:|---|---|
| 17 | [Cloud Strategy and Landing Zones](part-05-technology-cloud-security-and-platform/chapter-17-cloud-strategy-and-foundations.md) | Public/Hybrid/Multi-cloud without traps; pre-wired Landing Zones; 4-ring Tech Radar |
| 18 | [Reliability, Uptime, and Disaster Recovery](part-05-technology-cloud-security-and-platform/chapter-18-resilience-availability-disaster-recovery.md) | Uptime math; **RTO** (speed back) vs. **RPO** (data loss); watertight Cell architecture |
| 19 | [Enterprise Security, Identity, and Zero Trust](part-05-technology-cloud-security-and-platform/chapter-19-security-identity-zero-trust.md) | SSO/SCIM; airport-style Zero Trust; Envelope Encryption; Compliance-as-Code |
| 20 | [Platform Engineering and Observability](part-05-technology-cloud-security-and-platform/chapter-20-platform-engineering-and-observability.md) | Golden Paths / Paved Roads; Diary (Logs), Gauges (Metrics), Tracking # (Traces) & SLOs |

### Part 6 — The Architect’s Toolkit: Frameworks, Diagrams, Decisions, and Automated Checks

| Chapter | Title | What you will remember |
|---:|---|---|
| 21 | [EA Frameworks Made Simple: TOGAF, Zachman, FEAF, and Pragmatic EA](part-06-frameworks-modeling-and-documentation/chapter-21-ea-frameworks-compared.md) | Frameworks as a recipe toolbox; TOGAF ADM loop; Zachman’s 6 questions; what to skip |
| 22 | [Drawing Clear Architecture Diagrams: ArchiMate and C4](part-06-frameworks-modeling-and-documentation/chapter-22-visual-modeling-archimate-c4.md) | ArchiMate (whole-company map) vs. C4 (Google Maps zoom for code); diagrams in Git |
| 23 | [Recording Decisions (ADRs) and Reference Blueprints](part-06-frameworks-modeling-and-documentation/chapter-23-adrs-and-reference-architectures.md) | Chesterton’s Fence; 1-page ADRs for One-Way Doors; reusable Reference Blueprints |
| 24 | [Automated Architecture Checks (Fitness Functions)](part-06-frameworks-modeling-and-documentation/chapter-24-evolutionary-architecture-fitness-functions.md) | Turning architecture rules into automatic CI/CD lane-keep checks linked to ADRs |

### Part 7 — Running Enterprise Architecture in the Real World

| Chapter | Title | What you will remember |
|---:|---|---|
| 25 | [Lightweight Governance: Guardrails Over Gates](part-07-governance-economics-and-modern-frontiers/chapter-25-architecture-governance-guardrails.md) | Highway guardrails vs. slow ARB tollbooths; 3-Tier fast governance & expiring waivers |
| 26 | [Money, TCO, and Cloud FinOps](part-07-governance-economics-and-modern-frontiers/chapter-26-finops-tco-architecture-economics.md) | Car-ownership TCO; FinOps (*See → Trim → Keep Lean*); Unit Economics & CFO Payback/NPV |
| 27 | [Fixing Legacy Systems and Technical Debt](part-07-governance-economics-and-modern-frontiers/chapter-27-technical-debt-legacy-modernization.md) | Tech debt as credit-card interest; 7 Rs; Strangler Fig; actually shutting old apps off |
| 28 | [Enterprise AI Architecture and Executive Leadership](part-07-governance-economics-and-modern-frontiers/chapter-28-enterprise-ai-and-executive-leadership.md) | AI Gateways, permission-safe RAG, token caps; Now/Next/Later executive roadmaps |

### Part 8 — Step-by-Step Practice Scenarios (Level 1 → Level 6 Capstone)

| Chapter | Practice scenario | Skills practiced |
|---:|---|---|
| 29 | [Practice 1 (Level 1) — Fixing a Slow Architecture Review Board](part-08-applied-practice-scenarios/chapter-29-scenario-federated-platform-governance.md) | Ch 3, 20, 23, 24, 25 — 3-Tier federated governance, golden paths, CI guardrails |
| 30 | [Practice 2 (Level 2) — Modernizing a 20-Year Monolith Without Stopping Work](part-08-applied-practice-scenarios/chapter-30-scenario-monolith-modernization.md) | Ch 6, 14, 15, 16, 27 — Domain seams, Strangler Fig, shadow parity, safe retirement |
| 31 | [Practice 3 (Level 3) — Merging Three Acquired Companies into One View](part-08-applied-practice-scenarios/chapter-31-scenario-post-ma-consolidation.md) | Ch 5, 6, 10, 13, 26 — TIME portfolio, Day-90 MDM hub, self-funding phased waves |
| 32 | [Practice 4 (Level 4) — Expanding Globally Under Strict Country Data Laws](part-08-applied-practice-scenarios/chapter-32-scenario-multi-region-regulated-expansion.md) | Ch 12, 17, 18, 19, 24 — Sovereign regional cells, Zero Trust, dual-region DR, CI rules |
| 33 | [Practice 5 (Level 5) — Building a Data Mesh and Safe Enterprise AI Platform](part-08-applied-practice-scenarios/chapter-33-scenario-data-mesh-and-enterprise-ai.md) | Ch 10, 11, 12, 19, 26, 28 — Data products/contracts, AI Gateway, ACL-safe RAG, token caps |
| 34 | [Practice 6 (Master Capstone) — Chief Architect 3-Year Transformation Roadmap](part-08-applied-practice-scenarios/chapter-34-scenario-chief-architect-capstone.md) | **All Chapters 1–33** — Full B-D-A-T roadmap, reorg-proof finances & full-book recap |
