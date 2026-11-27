---
title: Change Analysis CR-05
subtitle: "Corrections to baseline v1 — the split of the budget and the requirements list"
running_title: Change Analysis CR-05 — Windsor
author: General México Software Co.
date: 2026-11-26
lang: en
---

# The Change

**Correct two errors of baseline v1 before baseline v2 is published.**

1. **The split of the budget.** The $1,200,000 MXN budget is the price of the project with 16% IVA included, and it covers a 25% profit over the project cost and the whole operation of the project. Baseline v1 applied the 25% profit to the team fees only ($115,500 MXN), did not show the IVA, and left $612,532 MXN, half of the budget, without a breakdown.
2. **The requirements list (CI-REQ-01).** The list did not match baseline v1. It lacked RF-CLI-004, named RNF-PER-002 where the specification says RNF-PER-001, and said "Provider" where the specification says "Supplier". Several descriptions with commas were not quoted, so the list could not be read as a table.

The SCMP asks for every correction of a released item to go through a new change request (policy IC-08), so the two corrections are recorded here.

# Cost and Effort

The change has no cash cost. It takes about 8 h of the Project Manager to rewrite the budget table and to rebuild the requirements list from the specification.

# What Changes from v1 to v2

Table: Sections of the baseline changed by CR-05 {#tbl-changed}

| Section | v1 | v2 | Decisions |
|---|---|---|---|
| General Information | Budget $1,200,000 MXN. | Budget $1,200,000 MXN, IVA included. | D-28 |
| Project Team and Roles | 25% profit over the team fees: $115,500 MXN. Total with profit $577,500 MXN. | The budget split: IVA $165,517 MXN, profit $206,897 MXN (25% of the project cost), project cost $827,586 MXN, and the operation reserve left after team fees and third-party costs. | D-28 |
| Requirements list | 35 rows that do not match the specification. | One row for each requirement of the specification of baseline v2: 35 functional and 9 non-functional, with the IDs and names of the specification. | D-29 |

# Risk Measurement

The risk metrics matrix (CI-DOC-05) is applied as in the other change analyses.

Table: Risk measurement of CR-05 {#tbl-risk-cr05}

| Metric | Measurement | Result | Level |
|---|---|---|---|
| Effort | 8 h ÷ 4,000 h left from week 7 | 0.20% | **Low** |
| Budget | $0 MXN in cash | 0% | **No risk** |
| Time | 0 sprints added | 0% | **No risk** |
| Expertise | Every member can edit a table and the list | 5 members | **No risk** |
| Resource allocation | Nothing has to be acquired | All owned | **No risk** |
| Legal compliance | The change is legal | Yes | **No risk** |

Overall risk: **Low**, driven by Effort.

# Configuration Items

Table: Configuration items modified by CR-05 {#tbl-ci-changed}

| ID | Name | Version now | After the change | Owner | What changes |
|---|---|---|---|---|---|
| CI-DOC-12 | Baseline v2 | — | v1 | Project Manager | D-28 and D-29 |
| CI-REQ-01 | Requirements list | v2 | v3 | Project Manager | Rebuilt from the specification of baseline v2 |

CR-05 also creates this analysis, CI-DOC-16. The location, version, and date of each item are in the Configuration Item Register (CI-DOC-11).

# Change Request Form (F-01)

Table: Change request form of CR-05 {#tbl-f01}

| Section | Field | Value |
|---|---|---|
| Request | CR ID, title, date, requester | CR-05, "Corrections to baseline v1", 2026-11-26, Project Manager |
| Request | Original request and reason | Correct the split of the budget and the requirements list of baseline v1 before baseline v2 is published |
| Analysis | Affected CIs | @tbl-ci-changed |
| Analysis | Risk per metric and overall | Effort Low, Budget No risk, Time No risk, Expertise No risk, Resource allocation No risk, Legal No risk; overall **Low** |
| Decision | Approved, rejected, or deferred | Recorded in Configuration Control CR-01 to CR-05 (CI-DOC-15) |
| Implementation | Branch, PRs, D-nn | `cr-05/baseline-v1-corrections`; D-28 and D-29 |
| Verification | Date, verifier, result | 2026-11-26, Senior Developer: the requirements list matches the specification row by row |
| Release | New versions | Baseline v2; CI-REQ-01 v3 |
| Closure | Date and archive | Pending |

State: **Analyzed**. The CCB decision and the current state are recorded in Configuration Control CR-01 to CR-05 (CI-DOC-15).
