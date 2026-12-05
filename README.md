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

![Contract Lifecycle](contract-lifecycle.png)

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

![Three Primary Document Categories](document-categories.png)

| Category | Establishes | Examples |
|---|---|---|
| **A. Original tender-stage documents** | What was originally proposed, estimated, quoted and contractually agreed | Government estimate, financial bid, BOQ, tender conditions, technical bid, corrigenda, Letter of Acceptance, work order, original agreement, original specifications |
| **B. Final execution and payment documents** | What was actually executed, measured, billed and paid | RA bills, final bill, Measurement Books, revised BOQ, variation statements, additional work approvals, invoices, material test reports, completion certificates, payment records |
| **C. Audit documents** | What audit authorities or departments identified | CAG audit reports and paragraphs, department audit reports, objection amounts, departmental replies, recovery records, compliance and action-taken reports |

---

## 6. System Architecture

The platform starts as a **modular monolith**. Microservices will not be introduced without a demonstrated need.

> The diagram below shows the system architecture.

![System Architecture](system-architecture.png)

### Contract-evidence data flow

![Contract-Evidence Data Flow](data-flow.png)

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

![Contractor Claim Review Workflow](claim-review-workflow.png)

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

```text
                         +----------------------+
                         |  Project Orchestrator |
                         +-----------+----------+
                                     |
      +------------------------------+------------------------------+
      |                              |                              |
+-----+------------+      +----------+-----------+      +-----------+----------+
| System Architect |      | UI/UX Design Lead    |      | Frontend Engineer    |
+------------------+      +----------------------+      +----------------------+
| Backend Engineer |      | Data Acquisition Eng.|      | OCR & Doc. Intell.   |
|                  |      |                      |      | Engineer             |
+------------------+      +----------------------+      +----------------------+
| Procurement      |      | Audit Intelligence   |      | Data Science         |
| Forensics Eng.   |      | Engineer             |      | Engineer             |
+------------------+      +----------------------+      +----------------------+
| QA & Testing Eng.|      | Security & Compliance|
|                  |      | Engineer             |
+------------------+      +----------------------+

All 11 specialist agents report to the Project Orchestrator.
