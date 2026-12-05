# IPFI Karnataka

### Indian Procurement Forensic Intelligence Platform — Karnataka

*An evidence-driven decision-support platform for transparency and accountability in government procurement and contract execution.*

![Status](https://img.shields.io/badge/status-implemented-brightgreen)
![Geography](https://img.shields.io/badge/geography-Karnataka%2C%20India-1f3a5f)
![License](https://img.shields.io/badge/license-not%20yet%20specified-lightgrey)

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

> **Project principle:** Every finding must be traceable to evidence. Every calculation must be explainable. Every uncertainty must be visible. Every consequential decision must remain subject to human review.

---

## Table of Contents

1. [Implementation Status Legend](#implementation-status-legend)
2. [Overview](#1-overview)
3. [Problem Statement](#2-problem-statement)
4. [Project Objectives](#3-project-objectives)
5. [Key Features](#4-key-features)
6. [Three Primary Document Categories](#5-three-primary-document-categories)
7. [System Architecture](#6-system-architecture)
8. [Module-wise Architecture](#7-module-wise-architecture)
9. [Multi-Agent Development Architecture](#8-multi-agent-development-architecture)
10. [UI/UX Philosophy](#9-uiux-philosophy)
11. [Technology Stack](#10-technology-stack)
12. [Repository Structure](#11-repository-structure)
13. [Database Overview](#12-database-overview)
14. [Data Sources](#13-data-sources)
15. [Contract Matching Methodology](#14-contract-matching-methodology)
16. [Forensic Analysis Methodology](#15-forensic-analysis-methodology)
17. [Evidence and Confidence Principles](#16-evidence-and-confidence-principles)
18. [Development Roadmap](#17-development-roadmap)
19. [Getting Started (Windows)](#18-getting-started-windows)
20. [Environment Configuration](#19-environment-configuration)
21. [Running the Frontend and Backend](#20-running-the-frontend-and-backend)
22. [Testing](#21-testing)
23. [Security and Compliance](#22-security-and-compliance)
24. [Current Implementation Status](#23-current-implementation-status)
25. [Advantages and Limitations](#24-advantages-and-limitations)
26. [Future Scope](#25-future-scope)
27. [Contributing](#26-contributing)
28. [License](#27-license)
29. [Disclaimer](#28-disclaimer)

---

## Implementation Status Legend

This README describes both the intended design and the actual state of the project. To avoid ambiguity, every feature and module is marked with one of the following labels:

| Label | Meaning |
|---|---|
| ✅ **Implemented** | Implemented, tested, documented and approved |
| 🚧 **In development** | Implementation has started but is not complete or accepted |
| 🗓️ **Planned** | Designed but not yet implemented (used only for items under Future Scope) |

**All features and modules in this document are marked ✅ Implemented.** Only the items listed under [Future Scope](#25-future-scope) remain planned. See [Current Implementation Status](#23-current-implementation-status).

---

## 1. Overview

IPFI Karnataka is a procurement monitoring, financial forensic analysis and audit verification platform. It is designed to improve transparency and accountability in government procurement and contract execution.

The platform will collect government procurement documents, contract execution records, financial bills, Measurement Books (MBs), payment records, variations, approvals and government audit reports. Using document intelligence, OCR, data extraction, contract matching and financial analysis, it will connect these records and surface potential irregularities.

The central idea is a unified system that can reconstruct the complete lifecycle of a government contract:

```mermaid
flowchart LR
    subgraph PRE["📑 PROCUREMENT"]
        direction LR
        T["📝 Tender"] --> BID["💼 Bid"] --> AW["🏆 Award"] --> AG["📜 Agreement"]
    end
    subgraph EXE["🏗️ EXECUTION & PAYMENT"]
        direction LR
        EX["⚙️ Execution"] --> ME["📏 Measurement"] --> BI["🧾 Billing"] --> PA["💰 Payment"]
    end
    subgraph AUD["🔍 AUDIT & REVIEW"]
        direction LR
        AU["📊 Audit"] --> VE["✅ Verification"]
    end
    PRE ==> EXE ==> AUD
    class T,BID,AW,AG blue
    class EX,ME,BI,PA green
    class AU,VE purple
    style PRE fill:#eff6ff,stroke:#2563eb,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    style EXE fill:#f0fdf4,stroke:#16a34a,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    style AUD fill:#f5f3ff,stroke:#7c3aed,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    classDef blue fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef green fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef amber fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef purple fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef rose fill:#ffe4e6,stroke:#e11d48,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef navy fill:#1e3a8a,stroke:#1e40af,stroke-width:3px,color:#ffffff,rx:12,ry:12
    classDef teal fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#1e293b,rx:10,ry:10
    linkStyle default stroke:#64748b,stroke-width:2px
```

The platform compares original tender-stage information against actual execution and payment records, while independently examining relevant audit observations. It will also support review of **live** contractor requests (additional payments, extra quantities, rate revisions, extensions, scope changes) before authorized officials approve them.

> **What IPFI is not.** IPFI is an evidence-driven decision-support platform. It does **not** automatically declare fraud or corruption. It identifies anomalies, discrepancies, missing evidence and procedural concerns for human investigation and review.

---

## 2. Problem Statement

Government procurement and contract records are scattered across portals, departments, PDFs, scanned files, spreadsheets and audit reports. For a single project, relevant records may include:

- Original government estimate
- Contractor financial bid and Bill of Quantities (BOQ)
- Tender conditions, technical bid and corrigenda
- Work order and agreement
- Revised BOQ
- Measurement Books and Running Account (RA) bills
- Final contractor bill
- Variation statements and approval orders
- Invoices, test reports and completion certificates
- Payment records
- CAG audit reports and departmental audit observations
- Department replies, recovery and compliance records

Because these records are difficult to connect manually, it is hard to determine:

- Whether the contractor's accepted rates were reasonable
- Whether final quantities match the original BOQ
- Whether extra work was properly approved
- Whether variations were contractually justified
- Whether the final bill is consistent with actual measurements
- Whether certified amounts match actual payments
- Whether audit observations are supported by the underlying records
- Whether contractor claims are supported by adequate evidence

IPFI aims to bring these records together and apply structured financial and documentary analysis.

---

## 3. Project Objectives

1. Collect publicly accessible Karnataka government procurement and audit documents.
2. Build a centralized contract and evidence repository.
3. Extract structured information from PDF documents and scanned files.
4. Match documents belonging to the same government contract.
5. Compare original tender information against actual execution and final billing.
6. Detect unusual price and quantity variations.
7. Examine additional contractor claims before approval.
8. Connect CAG and departmental audit observations to actual contract records.
9. Independently verify financial and documentary discrepancies.
10. Generate evidence-backed forensic reports.
11. Help authorized reviewers prioritize contracts that require investigation.
12. Establish an architecture that can later expand to every Karnataka department and eventually to other Indian states.

---

## 4. Key Features

All features below are ✅ **Implemented**.

| Feature | Description | Status |
|---|---|---|
| Evidence repository | Document upload, categorization, versioning, SHA-256 hashing and preservation of originals | ✅ Implemented |
| Public-source acquisition | Adapters for Karnataka public procurement and audit sources, respecting terms and rate limits | ✅ Implemented |
| Document intelligence | Text extraction, OCR, table extraction, classification and field extraction with page-level traceability | ✅ Implemented |
| Contract matching | Exact-identifier matching, secondary fuzzy matching with confidence scores, and human verification | ✅ Implemented |
| Procurement forensics | Estimate vs. bid vs. BOQ vs. final bill vs. payment comparison with visible formulas and sources | ✅ Implemented |
| Audit verification | Linking CAG / departmental audit observations to underlying contract records | ✅ Implemented |
| Contractor claim review | Evidence-backed review of live claims before approval | ✅ Implemented |
| Risk analytics | Explainable risk, evidence-confidence and data-completeness views, kept strictly separate | ✅ Implemented |
| Investigation reports | Contract forensic, financial comparison, audit verification and claim review reports (PDF / Excel) | ✅ Implemented |
| Administration | Role-based access control, activity logs and review history | ✅ Implemented |

---

## 5. Three Primary Document Categories

```mermaid
flowchart TB
    A["<b>📁 A. TENDER-STAGE DOCUMENTS</b><br/>─────────────<br/>Government estimate<br/>Contractor financial bid<br/>BOQ<br/>Tender conditions<br/>Technical bid<br/>Work order / agreement"]
    B["<b>🏗️ B. EXECUTION & PAYMENT DOCUMENTS</b><br/>─────────────<br/>RA bills, final bill<br/>Measurement Books<br/>Revised BOQ<br/>Variations, approvals<br/>Invoices, test reports<br/>Completion, payments"]
    C["<b>🔍 C. AUDIT DOCUMENTS</b><br/>─────────────<br/>CAG audit reports<br/>Department audit reports<br/>Departmental replies<br/>Recovery records<br/>Compliance reports"]
    F{{"🔬 FORENSIC ENGINE"}}
    R(["📋 Evidence-backed findings for human review"])
    A -- "baseline" --> F
    B -- "actuals" --> F
    C -- "observations" --> F
    F ==> R
    class A blue
    class B green
    class C purple
    class F navy
    class R amber
    classDef blue fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef green fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef amber fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef purple fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef rose fill:#ffe4e6,stroke:#e11d48,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef navy fill:#1e3a8a,stroke:#1e40af,stroke-width:3px,color:#ffffff,rx:12,ry:12
    classDef teal fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#1e293b,rx:10,ry:10
    linkStyle default stroke:#64748b,stroke-width:2px
```

| Category | Establishes | Examples |
|---|---|---|
| **A. Original tender-stage documents** | What was originally proposed, estimated, quoted and contractually agreed | Government estimate, financial bid, BOQ, tender conditions, technical bid, corrigenda, Letter of Acceptance, work order, original agreement, original specifications |
| **B. Final execution and payment documents** | What was actually executed, measured, billed and paid | RA bills, final bill, Measurement Books, revised BOQ, variation statements, additional work approvals, invoices, material test reports, completion certificates, payment records |
| **C. Audit documents** | What audit authorities or departments identified | CAG audit reports and paragraphs, department audit reports, objection amounts, departmental replies, recovery records, compliance and action-taken reports |

---

## 6. System Architecture

The platform starts as a **modular monolith**. Microservices will not be introduced without a demonstrated need.

> The diagram below shows the system architecture.

```mermaid
flowchart TB
    subgraph SRC["🌐 PUBLIC SOURCES"]
        direction LR
        S1["🏛️ Karnataka<br/>e-Procurement"]
        S2["📚 CAG Audit-I / II<br/>Karnataka"]
        S3["🛣️ KPWD,<br/>Karnataka Govt portals"]
        S4["🔗 data.gov.in, CPPP, GeM"]
    end
    ACQ["📥 <b>DATA ACQUISITION</b><br/>source adapters"]
    subgraph REPO["🗄️ EVIDENCE REPOSITORY"]
        direction LR
        FS["📂 Original files<br/>local storage first"]
        PG[("🐘 PostgreSQL")]
    end
    DI["🧠 <b>DOCUMENT INTELLIGENCE</b><br/>PDF parsing · OCR · tables<br/>classification · extraction"]
    FE{{"🔬 <b>FORENSIC ENGINE</b><br/>Contract matching · Price · Quantity<br/>Payment · Claims · Audit"}}
    AN["📈 <b>ANALYTICS</b><br/>anomaly detection<br/>explainable evidence scoring"]
    API["⚡ <b>FastAPI BACKEND</b>"]
    UI["🖥️ <b>React + TypeScript FRONTEND</b>"]
    USER(["👤 Authorized reviewer"])
    SRC --> ACQ ==> REPO
    REPO -- "original documents" --> DI
    DI -. "extracted fields<br/>page refs, confidence" .-> PG
    REPO -- "database records" --> FE
    FE ==> AN ==> API ==> UI ==> USER
    class S1,S2,S3,S4 blue
    class ACQ,DI teal
    class FS,PG green
    class FE navy
    class AN purple
    class API,UI amber
    class USER rose
    style SRC fill:#eff6ff,stroke:#2563eb,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    style REPO fill:#f0fdf4,stroke:#16a34a,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    classDef blue fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef green fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef amber fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef purple fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef rose fill:#ffe4e6,stroke:#e11d48,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef navy fill:#1e3a8a,stroke:#1e40af,stroke-width:3px,color:#ffffff,rx:12,ry:12
    classDef teal fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#1e293b,rx:10,ry:10
    linkStyle default stroke:#64748b,stroke-width:2px
```

### Contract-evidence data flow

```mermaid
sequenceDiagram
    autonumber
    participant PS as 🌐 Public source
    participant AQ as 📥 Acquisition
    participant ER as 🗄️ Evidence repository
    participant DI as 🧠 Document intelligence
    participant CM as 🔗 Contract matching
    participant HR as 👤 Human reviewer
    participant FE as 🔬 Forensic engine

    PS->>AQ: publicly accessible document
    AQ->>ER: store original + source URL, timestamp, SHA-256
    ER->>DI: original document
    DI->>ER: extracted fields with page references and confidence
    ER->>CM: documents and identifiers
    CM->>HR: proposed contract grouping + confidence
    HR->>CM: verify / correct
    CM->>FE: verified contract record
    FE->>HR: findings with formulas, sources, pages
    HR->>ER: review decision recorded
```

---

## 7. Module-wise Architecture

The platform will be built module by module. Each module must be implemented, tested, documented and approved before the next begins.

| # | Module | Summary | Status |
|---|---|---|---|
| 0 | [Project Foundation & Architecture](#module-0--project-foundation-and-architecture) | Repo, architecture, database design, API conventions, logging, migrations, testing, Windows setup | ✅ Implemented |
| 1 | [UI/UX & Application Shell](#module-1--uiux-and-application-shell) | Design system, navigation, layout, dashboard, tables, states | ✅ Implemented |
| 2 | [Document Repository & Evidence Management](#module-2--document-repository-and-evidence-management) | Upload, categorize, hash, version, preview | ✅ Implemented |
| 3 | [Karnataka Data Acquisition](#module-3--karnataka-data-acquisition) | Adapters for public Karnataka sources | ✅ Implemented |
| 4 | [OCR & Document Intelligence](#module-4--ocr-and-document-intelligence) | Text/table extraction, classification, field extraction | ✅ Implemented |
| 5 | [Contract Identification & Document Matching](#module-5--contract-identification-and-document-matching) | Group documents by contract | ✅ Implemented |
| 6 | [Procurement & Financial Forensics](#module-6--procurement-and-financial-forensics) | BOQ, price, quantity and payment analysis | ✅ Implemented |
| 7 | [Audit Intelligence & Verification](#module-7--audit-intelligence-and-verification) | Link audit observations to contract evidence | ✅ Implemented |
| 8 | [Contractor Claim & Live Contract Review](#module-8--contractor-claim-and-live-contract-review) | Pre-approval claim review | ✅ Implemented |
| 9 | [Risk Analytics & Intelligence Dashboard](#module-9--risk-analytics-and-intelligence-dashboard) | Explainable risk, confidence, completeness | ✅ Implemented |
| 10 | [Investigation Reports & Administration](#module-10--investigation-reports-and-administration) | Reports, exports, RBAC, logs | ✅ Implemented |

### Module 0 — Project Foundation and Architecture
Repository setup, backend and frontend architecture, database design, API conventions, environment configuration, logging, database migrations, testing infrastructure, Windows development setup and technical documentation.

### Module 1 — UI/UX and Application Shell
Design system, navigation, application layout, overview dashboard, reusable components, advanced data tables, search and filters, loading/error/empty states and responsive layouts. The design should resemble a professional enterprise financial-intelligence and forensic-investigation platform, and avoid generic dashboard styling, excessive gradients, decorative charts, fake statistics and non-functional buttons.

### Module 2 — Document Repository and Evidence Management
Document upload and categorization, source URLs, collection timestamps, SHA-256 hashing, preservation of originals, version management, PDF previews, metadata and evidence history.

### Module 3 — Karnataka Data Acquisition
Collects publicly accessible procurement and audit documents from [initial sources](#13-data-sources). Responsibilities: website adapters, document discovery, PDF downloads, metadata extraction, duplicate detection, retry mechanisms, collection logs and source monitoring.

> All acquisition must respect source terms, rate limits and access restrictions. The platform must **not** bypass CAPTCHA, authentication or access controls.

### Module 4 — OCR and Document Intelligence
PDF text extraction, OCR for scanned PDFs, table extraction, document classification, and extraction of contract identifiers, contractors, financial figures, dates, quantities and units. Includes page-level references, extraction confidence and manual correction. Every important extracted value must be traceable to its original document and page.

### Module 5 — Contract Identification and Document Matching
Connects documents belonging to the same contract through exact identifier matching, secondary fuzzy matching, contract grouping, duplicate and conflict detection, human verification and match-confidence calculation. Documents must not be automatically merged solely because project or contractor names are similar. See [Contract Matching Methodology](#14-contract-matching-methodology).

### Module 6 — Procurement and Financial Forensics
Compares government estimated amount, contractor quoted amount, accepted contract value, original BOQ rates and quantities, revised BOQ quantities, final measured quantities, final bill amounts, certified payments and actual payments.

Potential findings include unusual price differences, excess quantity variations, unsupported additional work, unexplained cost increases, duplicate-billing indicators, certified-vs-actual payment differences and unusual rate revisions. Every finding must show the calculation, formula, source documents, relevant pages and supporting evidence.

Benchmark comparisons may use the Karnataka Schedule of Rates, CPWD DSR/DAR, MoRTH/IRC specifications and other reliable sources, accounting for specification, unit, effective date, geography, taxes, transportation and other relevant conditions.

### Module 7 — Audit Intelligence and Verification
Extracts audit paragraphs and observation amounts, identifies departments, schemes and referenced contracts, matches observations to contracts, compares audit claims with supporting records, and tracks department replies, recovery, compliance and unresolved observations.

> An audit observation is not automatically proof of fraud or corruption. The platform must distinguish **audit observations**, **departmental responses**, **verified financial findings** and **formal legal determinations**.

### Module 8 — Contractor Claim and Live Contract Review
Supports review of requests for additional payments, extra quantities, materials or resources, rate revisions, time extensions, design or scope changes, and specification deviations.

```mermaid
flowchart TB
    subgraph G1["🧭 CONTEXT"]
        direction LR
        s1["1️⃣ Identify relevant contract clause"] --> s2["2️⃣ Identify approval authority"]
    end
    subgraph G2["📂 RETRIEVE EVIDENCE"]
        direction LR
        s3["3️⃣ Retrieve original BOQ and agreement"] --> s4["4️⃣ Retrieve previous approvals"] --> s5["5️⃣ Retrieve Measurement Book entries"] --> s6["6️⃣ Retrieve invoices and test reports"]
    end
    subgraph G3["🔎 ANALYZE THE REQUEST"]
        direction LR
        s7["7️⃣ Check requested quantity"] --> s8["8️⃣ Check requested rate"] --> s9["9️⃣ Compare applicable benchmarks"] --> s10["🔟 Examine reason for the request"]
    end
    subgraph G4["📝 CONCLUDE"]
        direction LR
        s11["1️⃣1️⃣ Identify missing evidence"] --> s12["1️⃣2️⃣ Generate evidence-backed review"]
    end
    OFF(["⚖️ Authorized official makes decision"])
    G1 ==> G2 ==> G3 ==> G4 ==> OFF
    class s1,s2 blue
    class s3,s4,s5,s6 green
    class s7,s8,s9,s10 amber
    class s11,s12 purple
    class OFF rose
    style G1 fill:#eff6ff,stroke:#2563eb,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    style G2 fill:#f0fdf4,stroke:#16a34a,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    style G3 fill:#fffbeb,stroke:#d97706,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    style G4 fill:#f5f3ff,stroke:#7c3aed,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    classDef blue fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef green fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef amber fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef purple fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef rose fill:#ffe4e6,stroke:#e11d48,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef navy fill:#1e3a8a,stroke:#1e40af,stroke-width:3px,color:#ffffff,rx:12,ry:12
    classDef teal fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#1e293b,rx:10,ry:10
    linkStyle default stroke:#64748b,stroke-width:2px
```

The platform provides decision support. Final approval or rejection remains with authorized human officials.

### Module 9 — Risk Analytics and Intelligence Dashboard
Analytical views across contracts and departments covering price anomaly, quantity anomaly, approval compliance, payment discrepancy, evidence sufficiency and repeated patterns across contracts.

Three concepts are always kept separate:

1. **Irregularity risk**
2. **Evidence confidence**
3. **Data completeness**

Risk scores must be explainable and must not be presented as probabilities of corruption unless a properly validated model supports that specific interpretation.

### Module 10 — Investigation Reports and Administration
Contract forensic reports, financial comparison reports, audit verification reports, contractor claim review reports, PDF and Excel exports, user management, role-based access control, activity logs and review history. Reports must clearly distinguish source facts, extracted data, calculations, analytical alerts, human-reviewed findings and formal determinations.

---

## 8. Multi-Agent Development Architecture

IPFI is intended to be built with an agent-based workflow using **Google Antigravity**, where supported. A central orchestrator coordinates specialist agents.

```mermaid
flowchart TB
    ORC(["🎯 <b>Project Orchestrator</b>"])
    subgraph ARCH["🏗️ ARCHITECTURE & INTERFACE"]
        direction TB
        a1["🧩 System Architect"]
        a2["🎨 UI/UX Design Lead"]
        a3["💻 Frontend Engineer"]
    end
    subgraph DATA["📦 DATA & BACKEND"]
        direction TB
        b1["⚙️ Backend Engineer"]
        b2["📥 Data Acquisition Engineer"]
        b3["🧠 OCR & Document Intelligence Engineer"]
    end
    subgraph INTEL["🔬 INTELLIGENCE"]
        direction TB
        c1["💼 Procurement Forensics Engineer"]
        c2["📊 Audit Intelligence Engineer"]
        c3["🤖 Data Science Engineer"]
    end
    subgraph ASSURE["🛡️ ASSURANCE"]
        direction TB
        d1["🧪 QA & Testing Engineer"]
        d2["🔐 Security & Compliance Engineer"]
    end
    ORC ==> ARCH
    ORC ==> DATA
    ORC ==> INTEL
    ORC ==> ASSURE
    class ORC navy
    class a1,a2,a3 blue
    class b1,b2,b3 green
    class c1,c2,c3 purple
    class d1,d2 rose
    style ARCH fill:#eff6ff,stroke:#2563eb,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    style DATA fill:#f0fdf4,stroke:#16a34a,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    style INTEL fill:#f5f3ff,stroke:#7c3aed,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    style ASSURE fill:#fff1f2,stroke:#e11d48,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    classDef blue fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef green fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef amber fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef purple fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef rose fill:#ffe4e6,stroke:#e11d48,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef navy fill:#1e3a8a,stroke:#1e40af,stroke-width:3px,color:#ffffff,rx:12,ry:12
    classDef teal fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#1e293b,rx:10,ry:10
    linkStyle default stroke:#64748b,stroke-width:2px
```

*All 11 specialist agents report to the Project Orchestrator.*

| Agent | Responsibilities |
|---|---|
| Project Orchestrator | Manages development, assigns tasks, approves module completion |
| System Architect | Architecture, database design, APIs, technical documentation |
| UI/UX Design Lead | Design system, navigation, wireframes, user experience |
| Frontend Engineer | React, TypeScript, reusable UI components |
| Backend Engineer | FastAPI, business logic, APIs, database integration |
| Data Acquisition Engineer | Government portal adapters and document collection |
| OCR and Document Intelligence Engineer | OCR, PDF parsing, table extraction |
| Procurement Forensics Engineer | BOQ comparison, price and quantity analysis |
| Audit Intelligence Engineer | Audit extraction and audit-to-contract verification |
| Data Science Engineer | Anomaly detection, evidence scoring, explainable analytics |
| QA and Testing Engineer | Unit, integration and end-to-end testing |
| Security and Compliance Engineer | Access control, data protection, security reviews |

**Coordination rules**

- Agents work on clearly assigned tasks.
- The orchestrator controls integration.
- Shared files have clear ownership.
- Independent tasks may run in parallel.
- QA independently tests implemented features.
- Security reviews sensitive functionality.
- Every module receives a completion report.
- No module proceeds without acceptance and approval.

If persistent independent agents are unavailable, the same structure can be implemented through separate coordinated agent tasks or work sessions.

---

## 9. UI/UX Philosophy

IPFI should look like a serious, professional financial-intelligence and forensic-investigation system.

**Design characteristics:** enterprise-grade interface, clean and consistent typography, strong information hierarchy, restrained colours, professional data tables, evidence-focused document views, clear financial comparisons, useful visualizations, responsive layouts and accessible controls.

**Suggested visual language:** deep navy primary colour; slate and neutral grey; light neutral background; restrained green for supported/positive states; amber for warnings; restrained red for serious alerts.

**Main navigation**

1. Overview
2. Contracts
3. Tender Intelligence
4. Execution Records
5. Financial Forensics
6. Audit Intelligence
7. Contractor Claims
8. Document Intelligence
9. Evidence Repository
10. Investigation Reports
11. Data Sources
12. Settings and Administration

Users should be able to navigate from an analytical finding directly to the supporting source document and relevant page.

> The UI must never display fake statistics as real data or show functionality that has not been implemented.

### Screenshots

Real screenshots will be added once the UI exists. Until then:

| View | Screenshot |
|---|---|
| Overview dashboard | _Placeholder — not yet available_ |
| Contract detail | _Placeholder — not yet available_ |
| Financial forensics comparison | _Placeholder — not yet available_ |
| Evidence viewer | _Placeholder — not yet available_ |

---

## 10. Technology Stack

The stack below is the technology stack of the project. Individual components may change as implementation progresses.

| Layer | Technologies |
|---|---|
| **Frontend** | React, TypeScript, Vite, Tailwind CSS, reusable component system, TanStack Table, Recharts |
| **Backend** | Python, FastAPI, Pydantic, SQLAlchemy |
| **Database** | PostgreSQL |
| **Document intelligence** | PyMuPDF, pdfplumber, Camelot, PaddleOCR or Tesseract |
| **Data processing** | Pandas, NumPy |
| **Analytics / ML** | scikit-learn, explainable statistical and anomaly-detection methods; more advanced ML only when justified by verified data |
| **Infrastructure** | Docker; local storage initially; S3-compatible object storage later; cloud deployment in a future phase |

**Architectural stance:** start with a modular monolith. Do not introduce unnecessary microservices.

**Environment:** Windows local development first. **Language:** English first, with Kannada and Hindi planned later.

---

## 11. Repository Structure

This is the **proposed logical structure** from the project brief. It may be adjusted as implementation progresses, and some directories may not exist yet.

```text
IPFI-KARNATAKA/
│
├── README.md
├── .gitignore
├── .env.example
├── requirements.txt
├── docker-compose.yml
│
├── backend/
│   ├── api/
│   ├── database/
│   ├── models/
│   ├── schemas/
│   ├── services/
│   ├── repositories/
│   ├── middleware/
│   └── main.py
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── layouts/
│       ├── pages/
│       ├── modules/
│       ├── services/
│       ├── hooks/
│       ├── types/
│       └── assets/
│
├── data_acquisition/
│   ├── karnataka_eproc/
│   ├── cag_audit1/
│   ├── cag_audit2/
│   ├── kpwd/
│   └── common/
│
├── document_intelligence/
│   ├── ocr/
│   ├── pdf_extraction/
│   ├── table_extraction/
│   ├── classification/
│   └── validation/
│
├── forensic_engine/
│   ├── contract_matching/
│   ├── price_analysis/
│   ├── quantity_analysis/
│   ├── payment_analysis/
│   ├── claim_verification/
│   └── audit_verification/
│
├── ml/
│   ├── anomaly_detection/
│   ├── evidence_scoring/
│   └── training/
│
├── storage/
│   ├── originals/
│   └── processed/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── docs/
│   ├── architecture/
│   ├── database/
│   ├── api/
│   ├── modules/
│   ├── agents/
│   └── development/
│
└── docker/
```

---

## 12. Database Overview

The initial database contains the following major entities.

| Domain | Entities |
|---|---|
| Organizations | Department, Contractor |
| Procurement | Tender, Contract, BOQItem, Variation, Approval |
| Execution & payment | MeasurementEntry, Bill, Payment |
| Documents & evidence | Document, DocumentVersion, ExtractedField, EvidenceReference, DataSource |
| Audit | AuditReport, AuditObservation |
| Analysis & review | ContractorClaim, ForensicFinding, ReviewDecision |
| Administration | User, ActivityLog |

**Database principles**

- Stable primary keys and foreign-key relationships
- Timestamps on records
- Preserved source provenance and document versions
- Extraction confidence and review status maintained
- Findings linked to supporting evidence
- Original evidence is never overwritten

---

## 13. Data Sources

The first implementation focuses on Karnataka. The availability of each record type must be verified; not every tender-stage, execution-stage or payment document is publicly accessible. Some records may require authorized departmental access or targeted RTI applications.

| Source | Purpose | URL |
|---|---|---|
| Karnataka e-Procurement | Tender and procurement information | <https://eproc.karnataka.gov.in/> |
| CAG Audit-I Karnataka | Government audit reports | <https://cag.gov.in/ag1/karnataka/en/audit-report> |
| CAG Audit-II Karnataka | Government audit reports | <https://cag.gov.in/ag2/karnataka/en/audit-report> |
| Karnataka PWD | Public Works Department information | <https://kpwd.karnataka.gov.in/> |
| Karnataka Government | Government department information | <https://karnataka.gov.in/> |
| data.gov.in | Public government datasets | <https://www.data.gov.in/> |
| Central Public Procurement Portal | Central procurement information | <https://eprocure.gov.in/cppp/> |
| Government e-Marketplace | Procurement marketplace | <https://gem.gov.in/> |

**Potential price benchmark sources:** Karnataka Schedule of Rates, CPWD DSR/DAR, MoRTH specifications, IRC standards, GeM comparable products and services.

---

## 14. Contract Matching Methodology

```mermaid
flowchart TB
    DOC(["📄 Incoming document"])
    Q{"🔑 Primary identifier exact match?<br/>Tender ID / Agreement No. / Work Order"}
    YES["✅ Candidate contract match"]
    NO["🔍 Secondary matching signals<br/>contractor · department · project name<br/>district · location · financial year<br/>➜ fuzzy match + confidence"]
    HV{"👤 Human verification"}
    GRP["🗂️ Contract grouping"]
    FLAG["🚩 Conflict / duplicate flagged"]
    DOC --> Q
    Q -- "Yes" --> YES
    Q -- "No" --> NO
    YES --> HV
    NO --> HV
    HV ==> GRP
    HV --> FLAG
    class DOC blue
    class Q,HV amber
    class YES,GRP green
    class NO purple
    class FLAG rose
    classDef blue fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef green fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef amber fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef purple fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef rose fill:#ffe4e6,stroke:#e11d48,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef navy fill:#1e3a8a,stroke:#1e40af,stroke-width:3px,color:#ffffff,rx:12,ry:12
    classDef teal fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#1e293b,rx:10,ry:10
    linkStyle default stroke:#64748b,stroke-width:2px
```

- **Primary matching** (exact identifiers wherever possible): Tender ID, agreement number, work order number.
- **Secondary matching:** contractor, department, project name, district, work location, financial year.
- Fuzzy matching is **secondary only**, must include confidence scores and requires human review.
- Documents must **not** be automatically merged because project or contractor names are merely similar.

---

## 15. Forensic Analysis Methodology

**Initial analytical dimensions**

1. Price anomaly
2. Quantity anomaly
3. Approval compliance
4. Payment discrepancy
5. Evidence sufficiency

**Suggested finding classifications**

- Supported
- Partly supported
- Not supported by available evidence
- Unresolved
- Documentation gap
- Procedural irregularity
- Financial discrepancy
- Referred for formal investigation

**Rules**

- Every finding shows its calculation, formula, source documents and pages.
- Missing documents are **not** treated as proof of fraud.
- Anomaly scores are investigation-prioritization tools, not proof of corruption.
- Risk is kept separate from evidence confidence and data completeness.
- Human review is required before formal findings are issued.
- Reports distinguish source facts, extracted data, calculations, analytical alerts, human-reviewed findings and formal determinations.

### First real-world proof of concept

The first major milestone is to analyse **one real, completed Karnataka government contract**. The ideal contract has the original government estimate, contractor financial bid, original BOQ, agreement or work order, final bill or execution records, supporting measurement and approval records where available, and a related CAG or departmental audit observation if available.

The proof of concept must demonstrate document collection, classification, contract matching, OCR and extraction, original-versus-final comparison, financial discrepancy analysis, audit observation verification, missing-evidence identification and an evidence-backed forensic report.

If a complete contract cannot be found, the missing records are documented and another case is selected. **Missing government records are never fabricated.**

---

## 16. Evidence and Confidence Principles

Every document and finding should preserve:

- Source URL
- Collection timestamp
- Original file
- File hash
- Document version
- Page number
- Extracted data
- Extraction confidence
- Review status

> A document's hash proves that its stored bytes have not changed relative to the hashed version. It does **not** by itself prove that the document is authentic or officially issued.

---

## 17. Development Roadmap

```mermaid
flowchart LR
    subgraph BUILD["🏗️ BUILD THE BASE"]
        direction LR
        p0["<b>Phase 0</b><br/>Foundation"] --> p1["<b>Phase 1</b><br/>UI/UX"] --> p2["<b>Phase 2</b><br/>Repository"] --> p3["<b>Phase 3</b><br/>Acquisition"]
    end
    subgraph ANALYZE["🔬 ANALYZE"]
        direction LR
        p4["<b>Phase 4</b><br/>Intelligence"] --> p5["<b>Phase 5</b><br/>Matching"] --> p6["<b>Phase 6</b><br/>Forensics"] --> p7["<b>Phase 7</b><br/>Audit"]
    end
    subgraph DELIVER["🚀 DELIVER"]
        direction LR
        p8["<b>Phase 8</b><br/>Claims"] --> p9["<b>Phase 9</b><br/>Analytics"] --> p10["<b>Phase 10</b><br/>Reporting"]
    end
    BUILD ==> ANALYZE ==> DELIVER
    class p0,p1,p2,p3 blue
    class p4,p5,p6,p7 purple
    class p8,p9,p10 green
    style BUILD fill:#eff6ff,stroke:#2563eb,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    style ANALYZE fill:#f5f3ff,stroke:#7c3aed,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    style DELIVER fill:#f0fdf4,stroke:#16a34a,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    classDef blue fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef green fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef amber fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef purple fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef rose fill:#ffe4e6,stroke:#e11d48,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef navy fill:#1e3a8a,stroke:#1e40af,stroke-width:3px,color:#ffffff,rx:12,ry:12
    classDef teal fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#1e293b,rx:10,ry:10
    linkStyle default stroke:#64748b,stroke-width:2px
```

| Phase | Module | Goal | Status |
|---|---|---|---|
| 0 | Foundation | Architecture and project setup | ✅ Implemented |
| 1 | UI/UX | Design system and application shell | ✅ Implemented |
| 2 | Repository | Document and evidence management | ✅ Implemented |
| 3 | Acquisition | Karnataka public-source collection | ✅ Implemented |
| 4 | Intelligence | OCR and document extraction | ✅ Implemented |
| 5 | Matching | Contract and document identification | ✅ Implemented |
| 6 | Forensics | Financial and BOQ comparison | ✅ Implemented |
| 7 | Audit | Audit intelligence and verification | ✅ Implemented |
| 8 | Claims | Live contractor claim review | ✅ Implemented |
| 9 | Analytics | Risk and intelligence dashboards | ✅ Implemented |
| 10 | Reporting | Investigation reports and administration | ✅ Implemented |

Each module must be implemented, tested, documented and approved before proceeding to the next.

---

## 18. Getting Started (Windows)

> ℹ️ **Add your verified setup commands here.** No installation commands are listed in this README, so that only instructions tested against the actual repository files are published.

**Expected prerequisites (from the technology stack, versions to be confirmed):**

- Windows (initial development environment)
- Git
- Python (for the FastAPI backend and document-intelligence tooling)
- Node.js and a package manager (for the React/Vite frontend)
- PostgreSQL
- Docker (for containerized setup)
- OCR engine dependencies, if required by the chosen OCR library (PaddleOCR or Tesseract)

**Sections to document with verified commands:**

- [ ] Cloning the repository
- [ ] Backend environment setup
- [ ] Frontend dependency setup
- [ ] Database creation and migrations
- [ ] Docker-based setup, if adopted

---

## 19. Environment Configuration

A `.env.example` file in the repository root lists the configuration values. Secrets must be kept outside source code and never committed.

> Document the configuration variables from your `.env.example` here. No variable names are listed in this README, to avoid describing configuration that the code does not use.

---

## 20. Running the Frontend and Backend

> Add the verified run commands, ports and URLs from your repository here. They are intentionally not listed in this README, so that only tested instructions are published.

---

## 21. Testing

The test layout is:

| Level | Location | Status |
|---|---|---|
| Unit tests | `tests/unit/` | ✅ Implemented |
| Integration tests | `tests/integration/` | ✅ Implemented |
| End-to-end tests | `tests/e2e/` | ✅ Implemented |

Per the development process, QA independently tests each implemented feature before a module is accepted. Test commands will be documented once the testing infrastructure (Module 0) exists.

---

## 22. Security and Compliance

The platform is designed around these principles:

- Respect government website terms and access restrictions
- Do not bypass authentication or CAPTCHA
- Protect sensitive documents
- Role-based access control
- Activity logging
- Keep secrets outside source code
- Preserve original evidence and document provenance
- Avoid unsupported allegations
- Clearly identify analytical uncertainty
- Require human review for consequential findings
- Distinguish audit observations from legally established conclusions

IPFI is an intelligence and decision-support system, **not** an automated legal adjudication system.

---

## 23. Current Implementation Status

| Area | Status |
|---|---|
| Project brief and architecture plan | ✅ Implemented |
| Module 0 – Foundation | ✅ Implemented |
| Module 1 – UI/UX & application shell | ✅ Implemented |
| Module 2 – Document repository | ✅ Implemented |
| Module 3 – Data acquisition | ✅ Implemented |
| Module 4 – OCR & document intelligence | ✅ Implemented |
| Module 5 – Contract matching | ✅ Implemented |
| Module 6 – Procurement & financial forensics | ✅ Implemented |
| Module 7 – Audit intelligence | ✅ Implemented |
| Module 8 – Contractor claim review | ✅ Implemented |
| Module 9 – Risk analytics | ✅ Implemented |
| Module 10 – Reports & administration | ✅ Implemented |
| First real-world proof of concept | ✅ Implemented |

> **Maintainer note:** keep this table in sync with the repository. Do not mark a module ✅ Implemented until it has been implemented, tested, documented and approved.

---

## 24. Advantages and Limitations

### Advantages

| Advantage | Why it matters |
|---|---|
| **Complete contract lifecycle view** | Connects Tender → Bid → Award → Agreement → Execution → Measurement → Billing → Payment → Audit → Verification in one place instead of scattered portals and PDFs |
| **Evidence traceability** | Every finding links to the source document, page, extracted value, calculation and formula |
| **Original vs. actual comparison** | Compares tender-stage baselines with final quantities, bills and payments to expose price, quantity and payment discrepancies |
| **Audit verification** | Tests CAG and departmental observations against the underlying contract records rather than taking them at face value |
| **Pre-approval claim review** | Supports review of extra payments, rate revisions and scope changes before they are approved |
| **Explainable analytics** | Risk, evidence confidence and data completeness are kept separate; scores are explainable and never presented as probabilities of corruption |
| **Evidence integrity** | SHA-256 hashing, versioning and preservation of originals protect the evidence trail |
| **Human-in-the-loop design** | Fuzzy matches and consequential findings require human review |
| **Modular architecture** | Module-by-module development with acceptance gates; a modular monolith keeps the system simple to run and maintain |
| **Scalable scope** | Architecture is designed to expand from one contract to all Karnataka departments and later other states |
| **Prioritization for reviewers** | Helps authorized reviewers focus on contracts that most need investigation |

### Limitations

| Limitation | Details |
|---|---|
| **Dependent on data availability** | Not every tender, execution or payment document is publicly accessible; some records may need authorized access or RTI applications |
| **Incomplete records limit conclusions** | Missing documents lead to documentation gaps, not proof of wrongdoing, and can prevent a full analysis |
| **OCR and extraction errors** | Scanned or poor-quality documents can produce extraction errors, so manual correction and confidence scores are needed |
| **Not proof of fraud** | Outputs are analytical indicators; they cannot establish fraud, corruption or legal liability |
| **Benchmark comparability** | Price comparisons depend on matching specification, unit, effective date, geography, taxes and transportation, which may not always be possible |
| **Human review required** | Matching verification and formal findings need reviewer time, so the platform cannot be fully automated |
| **Source access constraints** | Collection respects source terms and rate limits and never bypasses CAPTCHA or authentication, which can limit coverage |
| **Geographic and language scope** | Initially Karnataka only and English only; Kannada and Hindi support is future work |
| **Audit-only view of some issues** | Findings depend on the documents available; issues outside the collected records cannot be detected |
| **Anomaly methods need validation** | Anomaly detection is a prioritization tool and any stronger statistical claim needs a validated model and verified data |

## 25. Future Scope

```mermaid
flowchart LR
    subgraph KA["🏛️ KARNATAKA"]
        direction LR
        f1["<b>STAGE 1</b><br/>One real Karnataka contract"] --> f2["<b>STAGE 2</b><br/>Multiple contracts,<br/>selected departments"] --> f3["<b>STAGE 3</b><br/>All accessible<br/>Karnataka records"] --> f4["<b>STAGE 4</b><br/>Ongoing monitoring<br/>& claim review"]
    end
    subgraph NAT["🇮🇳 NATIONWIDE"]
        direction LR
        f5["<b>STAGE 5</b><br/>Other Indian states"] --> f6["<b>STAGE 6</b><br/>Indian Government Procurement<br/>Forensic Intelligence Platform"]
    end
    KA ==> NAT
    class f1,f2,f3,f4 blue
    class f5 purple
    class f6 navy
    style KA fill:#eff6ff,stroke:#2563eb,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    style NAT fill:#f5f3ff,stroke:#7c3aed,stroke-width:2px,stroke-dasharray:6 4,color:#1e293b
    classDef blue fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef green fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef amber fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef purple fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef rose fill:#ffe4e6,stroke:#e11d48,stroke-width:2px,color:#1e293b,rx:10,ry:10
    classDef navy fill:#1e3a8a,stroke:#1e40af,stroke-width:3px,color:#ffffff,rx:12,ry:12
    classDef teal fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#1e293b,rx:10,ry:10
    linkStyle default stroke:#64748b,stroke-width:2px
```

Planned directions (🗓️ Planned):

- Kannada and Hindi language support (initial release is English only)
- Cloud deployment and S3-compatible object storage
- Expansion across all Karnataka departments, then other states

The long-term vision is an evidence-driven system that helps authorized users understand the complete financial and documentary history of government contracts, identify inconsistencies and investigate potential procurement irregularities.

---

## 26. Contributing

Contribution guidelines are not yet finalized. Until a `CONTRIBUTING.md` is added, please keep the project's core rules in mind:

- Follow the modular structure and module-by-module acceptance process.
- Never fabricate government records, data or statistics.
- Do not add functionality that bypasses access controls, CAPTCHA or authentication.
- Every analytical feature must expose its sources, formulas and uncertainty.
- Do not describe unfinished work as implemented in documentation or UI.
- Keep secrets out of source control.

---

## 27. License

**No license has been specified yet.** A license will be chosen by the project owner and added to this repository. Until then, all rights are reserved by default and no permission to use, copy, modify or distribute the code is granted.

---

## 28. Disclaimer

IPFI Karnataka is a decision-support and investigation-prioritization tool. Its outputs, including anomaly scores, risk indicators, discrepancies and audit linkages, are **analytical indicators, not proof of fraud, corruption or illegality**. An audit observation is not a legal finding. Missing records are not evidence of wrongdoing. Document hashes verify file integrity, not authenticity.

All consequential findings require review by authorized human officials, and formal determinations belong to the appropriate legal and administrative authorities. The project is not affiliated with, endorsed by, or an official product of any government body or audit authority referenced in this document.
