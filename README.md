# OPTIVUS | Hospital Inventory Intelligence

**A healthcare operations technology initiative by TECHLURA.**

*Know what you have. Know what is at risk. Make better inventory decisions before stock is wasted.*

**Project stage:** Published prototype / MVP development · Hospital pilot validation pending

[Explore the OPTIVUS prototype](https://optivus-techlura-2026.divinecoral5.chatgpt.site)

[![OPTIVUS hospital inventory and procurement homepage](https://github.com/user-attachments/assets/bff3a417-9bb8-4400-aa2f-e1e758d79c36)](https://optivus-techlura-2026.divinecoral5.chatgpt.site)

## Table of contents

1. [Introduction](#1-introduction)
2. [How the idea started](#2-how-the-idea-started)
3. [The problem we want to solve](#3-the-problem-we-want-to-solve)
4. [Our vision and mission](#4-our-vision-and-mission)
5. [Who OPTIVUS is for](#5-who-optivus-is-for)
6. [What we are building](#6-what-we-are-building)
7. [Product scope and versions](#7-product-scope-and-versions)
8. [Users and responsibilities](#8-users-and-responsibilities)
9. [End-to-end hospital workflow](#9-end-to-end-hospital-workflow)
10. [Application modules](#10-application-modules)
11. [Inventory and procurement intelligence](#11-inventory-and-procurement-intelligence)
12. [An illustrative scenario](#12-an-illustrative-scenario)
13. [How we developed OPTIVUS](#13-how-we-developed-optivus)
14. [Current implementation status](#14-current-implementation-status)
15. [System architecture](#15-system-architecture)
16. [Data model and inventory rules](#16-data-model-and-inventory-rules)
17. [Security and reliability](#17-security-and-reliability)
18. [Repository structure](#18-repository-structure)
19. [Local setup and deployment](#19-local-setup-and-deployment)
20. [Testing strategy](#20-testing-strategy)
21. [Hospital validation and pilot plan](#21-hospital-validation-and-pilot-plan)
22. [Success metrics](#22-success-metrics)
23. [Business model](#23-business-model)
24. [Development roadmap](#24-development-roadmap)
25. [Team and collaboration](#25-team-and-collaboration)
26. [Limitations and responsible use](#26-limitations-and-responsible-use)
27. [Contributing and licensing](#27-contributing-and-licensing)

---

## 1. Introduction

OPTIVUS is a hospital inventory and procurement intelligence project developed under TECHLURA to help healthcare organizations understand, manage and improve the flow of medical supplies across their departments.

Our initial operational focus is consumables and disposables in small and mid-sized hospitals, particularly hospitals with approximately 20–100 beds. Examples include gloves, syringes, masks, dressings, IV sets, suction catheters and other routinely used medical supplies.

The broader product direction is to move beyond recording stock quantities and toward identifying avoidable expiry, excessive inventory, duplicate procurement, discrepancies and opportunities for safe redistribution.

We want hospital staff to spend less time reconciling fragmented records and more time making timely, accountable decisions. The goal is not simply another inventory dashboard. The goal is to provide a usable operational foundation and an evidence-backed decision-support layer that can demonstrate measurable value once validated in real hospitals.

OPTIVUS is currently a development-stage project. The published application is a prototype and the repository contains its source snapshot. The prototype is not evidence of a live hospital deployment, proven financial savings or a production-ready clinical system.

## 2. How the idea started

The project began with a question: **How can a hospital understand where its medical supplies are going, what is being wasted, and what it actually needs to purchase?**

We explored hospital inventory from the perspective of the central store, individual departments and hospital leadership. We identified a product opportunity around connecting stock receipt, stock issue, department consumption, returns, verification and reporting in a single workflow.

Our early concept considered a broader intelligence platform with multiple AI agents. During product refinement, we narrowed the immediate objective to practical workflows and explainable decisions. A hospital should be able to understand why a particular item is flagged, what action is recommended and what evidence supports that recommendation.

The resulting product direction combines two layers:

- **Inventory operations:** recording and reconciling stock movements across a hospital.
- **Inventory intelligence:** identifying risks and recommending actions before avoidable losses occur.

The current prototype concentrates on the operational foundation. The intelligence layer, including expiry-loss projections and purchase-order conflict checks, is a defined development and validation priority rather than a blanket claim of completed functionality.

## 3. The problem we want to solve

The following are problem hypotheses that we intend to validate with hospital staff, rather than claims that every hospital experiences them.

| Problem | Operational consequence | Proposed OPTIVUS response |
|---|---|---|
| Fragmented stock records | Staff may have inconsistent information | Centralized inventory records and department views |
| Unclear stock ownership | Confusion about who records arrivals and usage | Role-specific workflows and assigned responsibilities |
| Stock shortages | Urgent requests or emergency purchasing | Low-stock monitoring and replenishment visibility |
| Excess inventory | Working capital tied up in unused supplies | Demand-based stock analysis |
| Expiring stock | Potential write-offs and unusable inventory | Batch-level expiry exposure and action recommendations |
| Unnecessary procurement | Purchasing despite usable existing stock | Purchase-order conflict checks |
| Uneven stock distribution | One department may have excess while another needs stock | Approved internal redistribution |
| Unrecorded consumption | Inaccurate balances and limited accountability | Simple daily consumption entry |
| Physical stock discrepancies | Book stock differs from actual stock | Verification and approved adjustment workflow |
| Poor returns visibility | Returned, damaged or expired stock may be confused | Condition-based return and quarantine records |
| Delayed reporting | Leadership lacks a timely operational view | Daily and periodic management reports |
| Limited auditability | Difficult to establish who changed a record and why | Traceable transaction and approval history |

## 4. Our vision and mission

**Vision:** Build an explainable inventory intelligence platform that helps hospitals make informed supply-chain decisions, reduce avoidable waste and maintain reliable access to usable medical supplies.

**Mission:** Make inventory management simple for frontline staff, transparent for hospital leadership and measurable for procurement and finance teams.

Our design principles are:

1. Start with the real operational problem, not a technology looking for a use case.
2. Minimize repetitive data entry and unnecessary clicks.
3. Maintain accurate, traceable stock movements.
4. Show the reason behind every risk flag and recommendation.
5. Keep hospital staff in control of consequential inventory decisions.
6. Demonstrate value using verified hospital data before making performance claims.
7. Integrate with existing systems where feasible instead of forcing an unnecessary replacement.

## 5. Who OPTIVUS is for

The initial target segment is small and mid-sized hospitals, including institutions operating with a central medical store and multiple clinical departments. The 20–100-bed range is a starting customer hypothesis, not a proven market boundary.

Potential users and stakeholders include hospital heads, medical superintendents, administrators, central-store managers, department staff, pharmacists (for future pharmacy scope), procurement teams, finance teams and hospital IT administrators.

The daily user needs a fast, simple workflow. Hospital leadership needs visibility into stock availability and operational losses. Procurement and finance need reliable evidence to support purchasing decisions. IT teams need controlled access, secure deployment and a manageable integration process.

## 6. What we are building

OPTIVUS is designed to connect the following operational activities:

```mermaid
flowchart TD
    A[Supplier and procurement] --> B[Central store receives stock]
    B --> C[Inventory records]
    D[Department requests supplies] --> E[Store reviews request]
    C --> E
    E --> F[Stock issued to department]
    F --> G[Daily consumption]
    F --> H[Returns and stock verification]
    G --> I[Reports and activity history]
    H --> I
    I --> J[Inventory intelligence - planned]
    J --> K[Human review and approved action]
    K --> A
```

The intended workflow gives each role a clear responsibility and produces records that can support later analytics. Recommendations will not replace the authority of hospital procurement, pharmacy or clinical staff.

## 7. Product scope and versions

| Version | Scope | Status |
|---|---|---|
| V1 | Consumables and disposables; central-store and department inventory; requests, consumption, returns, verification and reports; initial risk analysis | Operational prototype available; production controls and intelligence features require further development and validation |
| V2 | Batch-aware expansion to medicines, IV fluids, reagents and relevant high-value stock; enhanced expiry monitoring and procurement intelligence | Planned, subject to hospital requirements and appropriate pharmacy controls |
| V3 | Advanced forecasting, integrations, barcode workflows, multi-hospital operations and deeper supply-chain analytics | Future scope |

Medicines and pharmacy stock are a potentially valuable extension of our expiry-risk concept. We are not claiming that the current consumables-focused prototype is ready to manage regulated pharmaceutical inventory. Expansion will require separate validation, permissions, category-specific controls and qualified hospital oversight.

## 8. Users and responsibilities

The prototype was designed around distinct role-based experiences. The table describes intended responsibilities; server-side authorization and isolation must be verified before real use.

| Role | Primary responsibility | Intended visibility |
|---|---|---|
| Hospital Head / Superintendent | Review hospital-wide operations, reports and exceptions | Hospital-wide summary and authorized detail |
| Hospital Admin | Manage departments, users, designations and item mappings | Administrative settings and authorized hospital data |
| Store Manager | Receive stock, review requests, issue supplies, process returns and reconcile central-store inventory | Central store and relevant department stock information |
| Department Staff | Request supplies, record consumption, submit returns and verify stock | Assigned department |
| Employee / Technician | Perform assigned operational tasks within authorized permissions | Restricted to permitted work |
| Procurement / Finance | Review purchasing conflicts, financial exposure and savings evidence | Planned authorized procurement and financial views |
| Pharmacist | Oversee medicine-specific stock handling and expiry actions | Planned pharmacy scope |

A key product decision is to avoid unrestricted role switching. Users should sign out before signing into another authorized account. A role selector or separate login screen alone is not a security boundary: the backend must enforce identity, permissions and department scope on every protected operation.

Departments must be dynamically configurable by hospital administrators rather than hard-coded. Examples include ICU, Emergency, Operating Theatre, wards and laboratories.

## 9. End-to-end hospital workflow

The following describes the intended operating model. Some steps are represented in the prototype; production enforcement and the intelligence extensions remain work in progress.

### 9.1 Hospital onboarding

1. Create the hospital workspace and assign its authorized administrator.
2. Configure departments, store locations and relevant designations.
3. Create authorized staff accounts and map them to roles and departments.
4. Import or register the item master, units of measure and stock thresholds.
5. Establish opening balances using a verified physical count or approved source records.
6. Configure approval rules, expiry thresholds and reporting periods where applicable.

### 9.2 Stock receipt (Stock In)

7. The central store receives a delivery from a supplier.
8. The store manager records item, quantity, unit, date and reference information; batch, expiry and cost are required when relevant.
9. Staff verify the delivery and document discrepancies or damaged items.
10. Accepted quantities are added to available stock; rejected or quarantined quantities are kept separate.
11. The stock receipt is recorded with the responsible user and transaction reference.

### 9.3 Department request and stock issue

12. A department reviews its available supplies and identifies a need.
13. Authorized department staff submit a stock request with the item and required quantity.
14. The store manager reviews availability and the requested quantity.
15. The request is approved, partially approved or rejected with a reason.
16. Approved quantities are issued from the central store and transferred to the department's stock record.
17. The receiving department confirms receipt where required.
18. The request status and movement history are updated.

### 9.4 Daily consumption (Stock Out)

19. Department staff enter the quantities actually consumed during the day.
20. The system validates the item, quantity, unit, available balance and authorization.
21. Accepted consumption reduces the department's available stock, not the central store's stock a second time.
22. Corrections use an authorized reversal or adjustment rather than silently overwriting history.
23. Daily consumption totals become available in department and hospital reports.

### 9.5 Returns

24. Department staff submit unused, damaged or expired stock for return.
25. The store manager verifies the quantity and condition.
26. Eligible unused stock may be returned to available inventory after approval.
27. Damaged, expired or questionable stock is segregated and must not be counted as usable inventory.
28. The system records the movement, reason, responsible staff and final disposition when approved.

### 9.6 Stock verification

29. Authorized staff physically count inventory at the relevant location.
30. Physical quantities are compared with recorded balances.
31. Discrepancies are documented and reviewed.
32. An approved adjustment reconciles the record while preserving an audit trail.

### 9.7 Reporting and intelligence

33. Daily reports aggregate receipts, issues, consumption, returns and adjustments.
34. Management reviews low-stock items, pending requests, stock differences and department usage.
35. Planned intelligence modules evaluate excess stock, expiry exposure and potential purchasing conflicts.
36. Authorized staff review recommendations and approve, reject or complete actions.
37. Financial outcomes are recorded only when supported by verified evidence.

## 10. Application modules

The published prototype was designed with the following modules. Their presence in a demonstration does not imply that every underlying workflow is production-complete.

| Module | Purpose |
|---|---|
| Hospital Portal | Introduce the product and provide access to authorized workspaces |
| Workspace / Control access | Separate operational and administrative experiences |
| Inventory Pulse / Overview | Present high-level inventory, department, low-stock and request indicators |
| Departments | Display department details, mapped items and team information |
| Inventory | View item information and stock availability |
| Daily Consumption | Provide a simple interface for recording department usage |
| Stock Requests | Submit, review and track supply requests |
| Returns | Record stock sent back for review |
| Stock Verification | Compare recorded and physical quantities |
| Daily Reports | Review daily and periodic stock activity and consumption |
| Activity History | Provide visibility into recorded operations |
| Admin Department Management | Support adding departments dynamically |

The interface uses hospital and inventory imagery, role-specific navigation, department and item detail views, and reporting visualizations. Sample staff profiles, images, hospital names and figures are illustrative unless independently verified. They do not establish a partnership or endorsement.

## 11. Inventory and procurement intelligence

The next product priority is an explainable decision-support layer. The following capabilities describe planned behavior; their implementation status must be verified against the code and tests before release.

### 11.1 Expiry risk analysis

For batch-tracked stock, estimate whether the remaining usable quantity can reasonably be consumed before expiry. Prioritize by time remaining, quantity at risk, unit cost and confidence in the available consumption data.

### 11.2 Excess stock detection

Compare available inventory with expected demand, minimum stock levels, outstanding orders and procurement lead times. Identify possible overstock without compromising necessary safety stock.

### 11.3 Procurement conflict detection

Before a new purchase is approved, compare demand against usable inventory, reserved stock, existing purchase orders and relevant delivery dates. Flag potential duplicate or unnecessary orders for human review.

### 11.4 Safe stock redistribution

Identify possible transfers from locations with excess usable stock to locations with verified demand. A transfer recommendation must consider item compatibility, remaining shelf life, storage requirements and authorized approval.

### 11.5 FEFO and expiry control

Support First Expired, First Out (FEFO), using the earliest eligible expiry date first when permitted. Expired, recalled, damaged or quarantined stock must be excluded from available inventory. Hospital-approved handling rules take precedence over generic recommendations.

### 11.6 Explainable recommendations

Every proposed action should include the affected item and batch, current location, quantity, underlying evidence, estimated financial exposure, relevant assumptions and the reason for the recommendation. Staff should be able to accept, reject or defer it, with a recorded explanation.

### 11.7 Reporting and follow-up

Planned weekly risk reports and monthly management summaries will distinguish estimated exposure, actions taken, actual write-offs and independently verified savings. Email or messaging alerts are potential delivery channels. A Gmail API submission handler in the existing backend is not proof that automated risk alerts are already implemented.

### 11.8 AI and machine learning strategy

We intend to begin with transparent rules and arithmetic. Once sufficiently reliable historical data is available, forecasting, anomaly detection and recommendation ranking can be evaluated against simple baselines. No trained production ML model, autonomous AI agent or accuracy benchmark is claimed in this README.

## 12. An illustrative scenario

Assume a hospital store has a batch of 1,000 sterile dressings. Each unit costs ₹20. The batch expires in 30 days, and the observed average usage is 20 units per day.

| Input / calculation | Illustrative value |
|---|---:|
| Available usable stock | 1,000 units |
| Days until expiry | 30 |
| Estimated usage before expiry | 600 units |
| Potential unused quantity | 400 units |
| Estimated financial exposure | ₹8,000 |

A simplified first-pass calculation is:

```text
Expected consumption = Average daily usage × Days until expiry
Projected excess = max(0, Usable batch stock − Expected consumption)
Estimated value at risk = Projected excess × Unit cost
```

The proposed intelligence engine could flag this batch and recommend reviewing consumption priorities, a safe transfer to another department, an eligible supplier return or deferring a duplicate purchase. Staff would review the evidence before taking action.

A production calculation must allocate demand across eligible batches in FEFO order and account for reservations, data quality, varying demand, safety stock and operational constraints. The simplified example does not do that.

**All numbers in this example are hypothetical. ₹8,000 is estimated exposure, not proven savings.** Actual savings require documented actions and a defensible comparison against a baseline.

## 13. How we developed OPTIVUS

Our development process has followed an iterative product-design approach:

1. Defined hospital supply-chain visibility as the problem area.
2. Explored inventory management from the perspectives of store staff, departments and leadership.
3. Narrowed the initial operational scope to consumables and disposables.
4. Selected small and mid-sized hospitals as the first target segment.
5. Defined central-store and department responsibilities.
6. Separated stock arrival, stock issue and consumption workflows to reduce duplicate entry.
7. Designed distinct operational and administrative login experiences.
8. Designed dynamic department management and item mappings.
9. Created the Inventory Pulse dashboard concept and operational navigation.
10. Designed the inventory, requests, consumption, returns and verification modules.
11. Added reporting and activity-history experiences to the product design.
12. Refined the interface with visual assets, department detail views and reporting charts.
13. Published a web application prototype and prepared a source snapshot containing application and backend files.
14. Refined the product strategy around financial exposure, expiry risk and procurement decisions.
15. Defined the remaining work required for reliable intelligence, security, hospital onboarding and real-world validation.

These are design and development milestones, not a claim that each workflow has passed production acceptance testing.

## 14. Current implementation status

This status is based on the published prototype description and the supplied source-snapshot README. It is not an independent code audit or test execution report.

| Component | Current status |
|---|---|
| Published web application | Prototype published |
| Role-oriented login and workspace designs | Represented in prototype |
| Inventory Pulse, department and item views | Represented in prototype |
| Consumption, requests, returns, verification and reports | Modules represented in prototype; end-to-end correctness not independently verified |
| Department administration | Dynamic department creation is part of the prototype design |
| Cloudflare Worker backend | Source included in archive |
| Gmail API submission handling | Described in existing source documentation |
| Database migrations | Included in archive |
| Build script | Included in archive |
| Smoke test script | Included in archive; results not independently verified |
| Tracked images and styles | Included in archive |
| Expiry projection and procurement conflict engine | Planned / completion unverified |
| Verified financial savings and real hospital case studies | Not established |
| Production authentication, authorization, backups and disaster recovery | Require implementation review and acceptance testing |
| Live hospital deployment, paying customers and regulatory certification | Not claimed |

## 15. System architecture

The supplied source snapshot uses a browser-based web application, static assets, a Cloudflare Worker backend and a database binding. This high-level diagram represents the documented components, not a verified map of every API endpoint.

```mermaid
flowchart LR
    U[Hospital user] --> F[Browser application and static assets]
    F --> W[Cloudflare Worker]
    W --> DB[(Database binding: DB)]
    W --> G[Gmail API submission]
    M[Database migrations] -. configure schema .-> DB
    B[Build script] --> D[dist deployment output]
    T[Smoke checks] -. verification .-> W
```

| Layer | Documented technology / responsibility |
|---|---|
| Frontend | Browser application, website files, styles and image assets under `public/` |
| Backend | Cloudflare Worker in `worker/index.mjs` |
| Database | Hosting-configured database binding named `DB` |
| Schema management | Database migrations under `drizzle/` |
| Email integration | Server-side Gmail API submission |
| Build | Node.js script in `scripts/build.mjs` |
| Tests | Smoke checks in `tests/smoke.cjs` |
| Deployment metadata | `.openai/hosting.json` |

The planned intelligence layer can be introduced as validated backend services for inventory-risk rules, procurement checks, recommendations and reporting. The precise schema, endpoints and deployment dependencies should be documented after inspecting the actual codebase.

## 16. Data model and inventory rules

The following is a proposed logical data model, not a guarantee that all named entities already exist in the migrations.

| Entity | Purpose |
|---|---|
| Hospital | Organization and workspace boundary |
| Department / location | Configurable inventory location |
| User and role | Identity, permissions and assignment |
| Item | Master catalog, unit and category |
| Batch / lot | Quantity, expiry, acquisition cost and traceability |
| Inventory balance | Available, reserved and non-usable quantities |
| Stock movement | Receipts, issues, transfers, usage, returns and adjustments |
| Stock request | Requested quantities, status and approvals |
| Verification | Physical count and reconciliation records |
| Purchase order | Planned and outstanding procurement |
| Recommendation | Risk evidence, proposed action and decision history |
| Audit event | Actor, timestamp, reference, change and reason |

Core integrity rules for a production version:

- A transfer moves stock between two locations; it must not create or destroy hospital-wide inventory.
- Actual consumption reduces inventory once, at the location where consumption occurs.
- Duplicate submissions must not create duplicate stock movements.
- Quantities and units must be validated, and unauthorized negative balances must be prevented.
- Corrections must preserve transaction history and require appropriate approval.
- Changes affecting more than one location must be atomic or safely recoverable.
- Concurrent stock requests must not issue the same available quantity twice.
- Available stock must exclude expired, damaged, quarantined and otherwise restricted stock.

## 17. Security and reliability

The following are requirements for a production-ready hospital deployment, not security certifications or guarantees about the current prototype.

- Strong authentication and server-side role-based access control.
- Hospital and department isolation for all protected records and endpoints.
- Secure session handling and explicit sign-out.
- Input validation, rate limiting and least-privilege access.
- Encryption in transit and appropriate encryption at rest.
- Protected audit records, backups and tested restoration procedures.
- Transaction integrity, idempotency and concurrency controls.
- Database indexing, pagination and efficient queries for high-volume records.
- Monitoring, error handling and a defined incident response process.
- Secret management through the hosting environment; no real credentials in the repository.
- Data minimization: the intended initial inventory scope does not require patient-identifiable medical records.

Actual deployment must be assessed against the hospital's requirements and applicable obligations. A demo login, frontend role filter or displayed activity history alone does not establish production security.

## 18. Repository structure

This is the project layout documented in the supplied source snapshot. It is intentionally not an exhaustive file listing.

```text
OPTIVUS/
├── public/               # Website, browser code, styles and images
├── worker/
│   └── index.mjs          # Server-side Worker and Gmail API submission
├── drizzle/              # Database migrations
├── scripts/
│   └── build.mjs          # Build script
├── tests/
│   └── smoke.cjs          # Existing smoke checks
├── .openai/
│   └── hosting.json       # Sites hosting and database-binding metadata
├── .env.example           # Environment-variable names only
└── README.md              # Project documentation
```

The build generates a `dist/` directory containing the deployable Worker and bundled website assets. The archive contains tracked source assets, but does not include live secret values or a portable copy of the hosted database.

## 19. Local setup and deployment

### 19.1 Prerequisites

- Node.js installed in the development environment.
- The complete OPTIVUS source archive or repository checkout.
- A compatible Cloudflare Worker runtime for backend execution.
- A database configured with the included migrations and exposed through the `DB` binding.
- Valid server-side credentials if using the Gmail API submission feature.

### 19.2 Build the application

Open a terminal in the project root and run the documented build command:

```bash
node scripts/build.mjs
```

Expected output location:

```text
dist/
```

The build alone does not provision a database, restore production data, configure runtime secrets or start a full local server. The exact local runtime and migration commands must be determined from the actual repository and hosting configuration; they are not assumed here.

### 19.3 Configure environment secrets

The published Site stores the following server-side secrets in its hosting environment:

| Variable | Purpose |
|---|---|
| `GMAIL_SENDER_EMAIL` | Configured sender email address |
| `GOOGLE_CLIENT_ID` | Google OAuth client identifier |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret |
| `GMAIL_REFRESH_TOKEN` | Refresh token used for authorized Gmail access |

The archive includes `.env.example` with variable names only. Set real values using the hosting provider's server-side secret or environment-variable settings. For local development, use the compatible runtime's secure local secret mechanism.

Never add real credentials to frontend JavaScript, screenshots, documentation, Git commits or public issue reports. Rotate and revoke credentials if exposure is suspected.

### 19.4 Configure the database

The deployed Site requires a database binding named `DB`. Provision a compatible database, inspect and apply the migrations from `drizzle/`, and configure the binding in the target Worker environment. Do not use real hospital data for local development without explicit authorization and appropriate safeguards.

The provider-specific database and runtime bindings are not portable as local files. They must be recreated or configured on the chosen hosting platform.

### 19.5 Deployment checklist

- Confirm the required runtime and database configuration.
- Apply and verify migrations in a non-production environment first.
- Configure server-side credentials and the `DB` binding.
- Build the application and deploy the documented output.
- Verify static assets, backend requests and database access.
- Run the repository's smoke checks using the configuration they require.
- Review permissions, secret handling and operational workflows before any real hospital onboarding.

## 20. Testing strategy

The repository includes `tests/smoke.cjs`. The available source documentation does not establish its required command, coverage or passing results. Inspect the test file and project configuration before executing it.

The planned acceptance-testing strategy covers authentication and unauthorized access, role isolation, dynamic department creation, stock receipts, partial approvals, stock transfers, daily consumption, duplicate requests, simultaneous issues, returns by condition, expired-stock exclusion, physical verification, approved adjustments, report reconciliation, email failures, database recovery and invalid inputs.

Intelligence tests should additionally cover missing expiry dates, zero or unreliable consumption history, multiple batches, reserved quantities, delivery lead times, cost accuracy and verified financial outcomes. Synthetic data should be labeled as such.

## 21. Hospital validation and pilot plan

The next major milestone is learning from hospital staff and testing the product with authorized operational data.

1. Conduct approximately 10–15 discovery conversations with store managers, administrators, procurement teams and relevant pharmacy staff.
2. Understand existing stock records, receiving and issue workflows, expiry handling and purchasing approval processes.
3. Identify the highest-value inventory problem that can be measured with available data.
4. Offer a limited inventory or expiry audit using authorized historical stock data, ideally covering 6–12 months when available.
5. Validate item identifiers, units, quantities, expiry dates, costs and transaction histories.
6. Produce a baseline of actual write-offs and potential exposure, clearly separating the two.
7. Review the results and proposed actions with qualified hospital staff.
8. If appropriate, agree on a limited 2–3-month paid pilot with explicit scope, data protection and success criteria.
9. Record actual actions and measure outcomes against the agreed baseline.
10. Obtain permission before publishing any hospital name, testimonial, savings figure or case study.

These are proposed targets and activities. No completed hospital pilot, paid customer, formal partnership or independently validated result is asserted.

## 22. Success metrics

The following metrics will be evaluated during validation; baseline values and improvement targets must be established with participating hospitals.

| Metric | What we intend to measure |
|---|---|
| Stock accuracy | Agreement between recorded and physical balances |
| Stockout rate | Frequency of unavailable required supplies |
| Expiry write-off value | Verified financial value of expired stock written off |
| Inventory at risk | Estimated financial exposure from potentially unusable excess stock |
| Recovered value | Documented value recovered through eligible completed actions |
| Procurement conflicts | Flagged purchase requests reviewed and confirmed as avoidable |
| Request fulfillment time | Time from request creation to completion |
| Consumption reporting completeness | Share of required department reports submitted accurately |
| Staff adoption | Use of required workflows and staff feedback |
| System reliability | Availability, error rates and successful reconciliation of transactions |

We will avoid presenting the same recovered stock or avoided purchase as multiple savings events. Estimated exposure, realized savings and cost avoidance will be reported separately.

## 23. Business model

OPTIVUS is being explored as a business-to-business healthcare operations software product. Potential commercial models include a fixed-fee pilot, a monthly or annual hospital subscription, onboarding and integration fees, and an optional share of independently verified recovered value where appropriate.

Pricing will depend on hospital size, scope, deployment requirements, support costs and the value demonstrated during validation. There is no claim of established pricing, revenue or existing paying customers in this repository.

Our commercial principle is that the product should justify its cost through measurable operational or financial value rather than through a large feature count.

## 24. Development roadmap

The following stages describe the intended sequence, not committed release dates or completed milestones.

| Stage | Focus | Exit criteria |
|---|---|---|
| 1. Prototype and discovery | Operational demo, risk scenarios, hospital interviews | Clear workflow requirements and prioritized problem hypotheses |
| 2. Data and intelligence MVP | Spreadsheet import, expiry-risk rules, procurement conflict checks, recommendation review | Reconciled outputs on labeled test data and authorized hospital data |
| 3. Controlled validation | Inventory or expiry audit and limited hospital pilot | Agreed baseline, measured outcomes and staff acceptance |
| 4. Production hardening | Authorization, database integrity, auditability, backup, monitoring and support | Security and operational acceptance before production use |
| 5. Product expansion | Pharmacy scope, forecasting, barcode scanning, existing-system integration | Category-specific validation and demonstrated customer need |
| 6. Multi-hospital scale | Organization isolation, multi-site reporting and approved redistribution | Load, security and cross-location workflow validation |

Production-relevant security and privacy controls must be in place before any pilot involving real hospital data; Stage 4 represents further hardening, not permission to defer essential safeguards.

Potential later work includes supplier performance analytics, purchase planning, anomaly detection, product recall support and more advanced forecasting. Each will be prioritized according to verified hospital needs rather than added solely for breadth.

## 25. Team and collaboration

OPTIVUS is a product and engineering initiative under **TECHLURA**.

The team is developing the product across problem definition, hospital workflow design, software architecture, frontend development, backend development, data modeling, inventory intelligence, testing and deployment.

| Responsibility | Attribution / status |
|---|---|
| Product initiative | TECHLURA |
| Technical direction and engineering leadership | CTO, TECHLURA |
| Product strategy and hospital workflow design | Project team |
| Application development and prototyping | Project team |
| Hospital discovery, domain review and pilot validation | Planned / requires confirmed participants |

Individual contributor names and precise ownership of contributions should be added to this section after confirmation by the project team. The table describes project responsibilities; it does not assert that each responsibility has a separate assigned team member.

We welcome collaboration with authorized hospital administrators, central-store staff, procurement professionals, pharmacists, software engineers and inventory-data specialists as the project progresses. Participation, endorsements and partnerships will only be identified publicly when confirmed and authorized.

## 26. Limitations and responsible use

- The current published application is a prototype, not a certified production hospital system.
- Demonstration records, charts, account details and numerical examples may be synthetic.
- No actual hospital partnership, proven savings, customer count, certification or compliance status is claimed.
- The full source archive was not independently audited for this README revision; feature completeness, security, build success and test results remain to be verified.
- Live database contents, production bindings and secret values are not included in the documented archive.
- Inventory recommendations require authorized human review. OPTIVUS does not provide medical advice, determine treatment or authorize the use of expired or unsuitable supplies.
- Pharmacy expansion, automated intelligence and integrations remain subject to engineering and domain validation.

## 27. Contributing and licensing

Before proposing a change, understand the affected hospital workflow, stock movement rules, role permissions and data-handling implications. Changes should include appropriate validation and tests, and should not expose private hospital data or credentials.

Use issue reports to describe reproducible bugs, proposed improvements and supporting evidence. Security-sensitive findings should be reported through an authorized private channel rather than disclosed with exploitable details in a public issue.

Refer to the repository's license, if present, for applicable usage and redistribution terms. This README does not grant a license or establish ownership of third-party assets. No open-source license is assumed.

---

## Closing statement

OPTIVUS is our attempt to make hospital inventory more visible, accountable and actionable. We are beginning with the practical flow of consumables and disposables and building toward evidence-based expiry and procurement intelligence.

Our measure of success will be the reliability of the workflows, the usefulness of the recommendations to hospital staff and the outcomes we can verify with real operational data.

**OPTIVUS — Hospital Inventory Intelligence**  
**An initiative by TECHLURA.**
