---
title: Baseline Content Report v2
subtitle: "Versions of the “Windsor” Integrated Management System baseline: what each version contains, which change requests produced it, and the configuration items it includes"
running_title: Baseline Content Report v2 — Windsor
author: General México Software Co.
date: 2026-11-26
lang: en
---

[TOC]

# Purpose

The SCMP asks for a Baseline Content Report at each new baseline (*Configuration Status Accounting*, *Reports and Frequency*). This report records baseline v2: its identification, the history of every baseline version, the change requests it includes, and the version of each configuration item (CI) that forms it. The Configuration Manager (Project Manager) prepares it, and it goes to the CCB and the client.

# Identification of Baseline v2

Table: Identification of baseline v2 {#tbl-id}

| Field | Value |
|---|---|
| Baseline | v2 |
| Document | `BaseLine_Windsor_v2.pdf` (CI-DOC-12 v1) |
| Git tag | `BL-v2` |
| Date | 2026-11-26 |
| Approved by | General Director (CCB chair) and Senior Developer |
| Replaces | Baseline v1 (CI-DOC-02), now Superseded |
| Decisions | D-21 to D-29 |
| Change requests included | CR-03, CR-04, and CR-05 |

# Version History

Table: Versions of the baseline {#tbl-history}

| Version | Date | Git tag | Change requests | Decisions | What the version is |
|---|---|---|---|---|---|
| v0 | 2026-09-14 | `BL-v0` | — | — | Initial baseline: the project proposal and the SRS merged into one document |
| v1 | 2026-10-02 | `BL-v1` | CR-01 | D-01 to D-13 | Online booking for Clients through a public proxy on Vultr and a VPN tunnel; costs of the third-party services; communication diagrams and schedule timeline |
| v2 | 2026-11-26 | `BL-v2` | CR-03, CR-04, CR-05 | D-21 to D-29 | Anti-money-laundering reporting; virtual tour and design system; split of the budget; requirements list aligned with the specification |

D-14 to D-20 were proposed for CR-02, which the CCB rejected on 2026-11-19. Those numbers are not used, so the history goes from D-13 to D-21.

# Change Requests

Table: State of every change request at baseline v2 {#tbl-crs}

| CR | Title | Decision | Date | State | Baseline |
|---|---|---|---|---|---|
| CR-01 | Online hall booking for Clients | Approved | 2026-10-01 | In implementation (code in Sprints 3–4) | v1 |
| CR-02 | Venues across the country and location map | Rejected; offered as a phase 2 | 2026-11-19 | Rejected | — |
| CR-03 | Anti-money-laundering reporting | Approved | 2026-11-19 | Released in baseline v2 | v2 |
| CR-04 | Screen redesign and virtual tour | Approved with conditions; analyzed again without CR-02 | 2026-11-19 | Released in baseline v2 | v2 |
| CR-05 | Corrections to baseline v1 | Approved | 2026-11-26 | Released in baseline v2 | v2 |

The reasons for each decision, the measurement of the changes as a set, and the proposal made to the client are in Configuration Control CR-01 to CR-05 (CI-DOC-15).

# What Changed from v1 to v2

Table: Sections of the baseline changed in v2 {#tbl-changes}

| Section | Change | Decisions | CR |
|---|---|---|---|
| General Information | Budget stated with IVA included; approval recorded | D-28 | CR-05 |
| Project Scope | Modules describe identification data, the anti-money-laundering report, guest consent, and the virtual tour; new subsection *Legal Compliance*; third-party costs add the AML module, Object Storage, and the 360° camera ($85,560 MXN in the first year) | D-21, D-22, D-24, D-25, D-27 | CR-03, CR-04 |
| Project Team and Roles | Profit over the team fees replaced by the budget split: IVA $165,517 MXN, profit $206,897 MXN, project cost $827,586 MXN, operation reserve $280,026 MXN | D-28 | CR-05 |
| Proposed Technologies | Object Storage, the AML module, and the open-source 360° viewer | D-22, D-27 | CR-03, CR-04 |
| Deliverables | Design system for the Client's public screens | D-26 | CR-04 |
| Agile Approach and Schedule | Anti-money-laundering work in Sprints 3–6; supplier rating moved to Sprints 7–8; design system in Sprints 7–8; 360° capture and viewer in Sprints 9–10; new timeline figure. Milestones unchanged | D-23, D-26 | CR-03, CR-04 |
| Identified Risks | Adds regulatory non-compliance, exposure of identification data, authority entry point, tour weight on weak connections, and outdated tours; extends the third-party dependency | D-24, D-27 | CR-03, CR-04 |
| Software Requirements Specification | From 30 to 35 functional and from 6 to 9 non-functional requirements; RF-SAL-004 also stores 360° images; the architecture layers add the AML module, the authority API, Object Storage, and the 360° viewer; new reporting flow figure | D-21, D-22, D-25 | CR-03, CR-04 |
| Requirements list | Rebuilt from the specification: 44 requirements, the same IDs and names | D-29 | CR-05 |

# Configuration Items of Baseline v2

The baseline is formed by the document, the requirements list, and the figures it shows. The versions follow the rule of the CI Register (CI-DOC-11): the number of commits that changed the item.

Table: Configuration items that form baseline v2 {#tbl-cis}

| ID | Name | Location | Version | Date |
|---|---|---|---|---|
| CI-DOC-12 | Baseline v2 | `BaseLine_Windsor_v2.pdf` | v1 | 2026-11-26 |
| CI-REQ-01 | Requirements list | `artifacts/Windsor_Requirements_EN.csv` | v3 | 2026-11-26 |
| CI-IMG-19 | Sprint schedule (Figure 1) | `images/windsor-schedule-v2.svg` | v1 | 2026-11-26 |
| CI-IMG-01 | Architecture (Figure 2) | `images/windsor-architecture.svg` | v1 | 2026-10-02 |
| CI-IMG-03 | Deployment communication (Figure 3) | `images/windsor-deployment-communication.svg` | v1 | 2026-10-02 |
| CI-IMG-04 | Module communication (Figure 4) | `images/windsor-module-communication.svg` | v1 | 2026-10-02 |
| CI-IMG-20 | Anti-money-laundering reporting flow (Figure 5) | `images/windsor-reporting-flow.svg` | v1 | 2026-11-26 |

Table: Configuration management documents in force at baseline v2 {#tbl-scm}

| ID | Name | Location | Version | Date |
|---|---|---|---|---|
| CI-DOC-05 | Risk metrics matrix | `artifacts/Windsor_Risk_Metrics_Matrix.pdf` | v2 | 2026-11-26 |
| CI-DOC-06 | SCMP: change and status accounting | `scmp/Windsor_SCMP_Change_and_Status_Accounting.pdf` | v2 | 2026-11-26 |
| CI-DOC-11 | Configuration Item Register | `scmp/Windsor_CI_Register.pdf` | v3 | 2026-11-26 |
| CI-DOC-15 | Configuration control CR-01 to CR-05 | `configuration-control/Windsor_CR-01-05_Configuration_Control.pdf` | v2 | 2026-11-26 |
| CI-DOC-17 | Baseline Content Report v2 (this document) | `scmp/Windsor_Baseline_Content_Report_v2.pdf` | v1 | 2026-11-26 |

The change analyses of each request (CI-DOC-07 to CI-DOC-10, CI-DOC-14, and CI-DOC-16) and every other item are listed in the CI Register.

# Open Items

Table: Open items at baseline v2 {#tbl-open}

| Item | Detail | Next step |
|---|---|---|
| Architecture figure | Figure 2 keeps the layers of v1. The AML module, the authority API, and Object Storage are described in the table of layers and shown in Figure 5 | Redraw Figure 2 with a change request when the architecture figure is next revised |
| Code of CR-01, CR-03, and CR-04 | The baseline records the decisions; the code is built in Sprints 3–10 | Verification at each Sprint Review; releases 1.0.0 (week 14) and 2.0.0 (week 26) |
| Operation reserve | The $280,026 MXN reserve has no breakdown of the operation costs it covers | Break it down when those costs are known |

No deviation (DEV-nn) is recorded against baseline v2.
