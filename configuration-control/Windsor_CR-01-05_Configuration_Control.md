---
title: Configuration Control CR-01 to CR-05
subtitle: "CCB decision on online booking, anti-money-laundering reporting, venues across the country, a virtual tour, and the corrections to baseline v1, measured as one set of changes"
running_title: Configuration Control CR-01 to CR-05 — Windsor
author: General México Software Co.
date: 2026-11-26
lang: en
---

[TOC]

# Purpose

The CCB decides on change requests as a set, not one by one (SCMP, *Coordinating Multiple Changes*). Every change takes part of the same money, person-hours, and sprints. This document measures what the project has left after each change, in implementation order, and records the decision on each one with its reasons:

1. CR-01, approved on 2026-10-01 and built in Sprints 3–4;
2. CR-03, CR-02, and CR-04, submitted on 2026-11-06 and decided on 2026-11-19;
3. CR-05, the corrections to baseline v1, submitted and decided on 2026-11-26.

CR-01 is already approved. It is included because its work is still pending and takes from the same resources as the other three. CR-05 costs no cash and about 8 h, so it does not change the measurement of the set and is not listed in it.

# Resources Before the Changes

The $1,200,000 MXN budget is the price of the project with 16% IVA included. It covers a 25% profit over the project cost and the whole operation of the project. @tbl-budget splits it; costs are shown before IVA, like the prices of the baseline.

Table: Split of the budget {#tbl-budget}

| Concept | How it is obtained | Amount | Share |
|---|---|---|---|
| Budget, IVA included | Baseline v1, *General Information* | $1,200,000 MXN | 100% |
| IVA (16%) | $1,200,000 MXN − $1,200,000 MXN ÷ 1.16 | $165,517 MXN | 13.79% |
| Profit (25% of the project cost) | $1,034,483 MXN − $1,034,483 MXN ÷ 1.25 | $206,897 MXN | 17.24% |
| **Project cost** | $1,034,483 MXN ÷ 1.25 | **$827,586 MXN** | **68.97%** |
| Team fees, 6 months | Baseline v1, *Project Team and Roles* | $462,000 MXN | 38.50% |
| Operation services of v0 | Facturama $1,650 MXN and SendGrid $4,377 MXN; baseline v1, *Third-Party Software* | $6,027 MXN | 0.50% |
| **Operation reserve before the changes** | Project cost − team fees − operation services | **$359,559 MXN** | **29.96%** |

Baseline v1 applies the 25% profit to the team fees only ($115,500 MXN) and does not split IVA. @tbl-budget applies it to the whole project cost, as the budget was set to cover the whole project; baseline v2 has to record this split as a decision.

Table: Resources the project has before the changes {#tbl-resources}

| Resource | Amount | How it is obtained | Source |
|---|---|---|---|
| Operation reserve | $359,559 MXN | @tbl-budget | Baseline v1, *General Information*, *Project Team and Roles*, and *Third-Party Software* |
| Person-hours | 4,000 h | 5 members × 40 h × 20 weeks left (weeks 7–26) | Baseline v1, *Project Team and Roles* and *Agile Approach and Schedule* |
| Sprints | 10 | Sprints 3–12; the MVP at week 14 and the final release at week 26 | Baseline v1, *Agile Approach and Schedule* |
| Hardening | 4 sprints, 1,600 h | Sprints 9–12 (weeks 19–26): 5 members × 40 h × 8 weeks | Baseline v1, *Agile Approach and Schedule* |

The measurement rests on three assumptions:

- **The CCB met at the start of Sprint 3 (week 7).** Sprints 0–2 are complete, so 1,200 of the 5,200 planned person-hours are spent. The consolidated change analysis places the start of the work of CR-03 in Sprint 3.
- **The planned work fills Sprints 3–8.** The changes add no sprint, so the hours they need come out of hardening (Sprints 9–12), the only reserve of time in the schedule. One sprint of the whole team is 400 h.
- **Budget counts the cash each change adds.** The team fees are already taken from the project cost, so the work of the current team costs no new money; it is measured as person-hours (risk metrics matrix, CI-DOC-05). A new hire or a longer schedule is new money and is counted (*Mitigations and Their Cost*).

# What Each Change Takes

@tbl-ledger lists the changes in implementation order. Each row shows what is left after that change and every change above it.

Table: Resources left after each change, requested set {#tbl-ledger}

| Order | CR | Cash | Reserve left | Person-hours | Person-hours left | Hardening left |
|---|---|---|---|---|---|---|
| — | Before the changes | — | $359,559 MXN | — | 4,000 h | 4.0 sprints |
| 1 | CR-01 Online booking | $3,941 MXN | $355,618 MXN | 80 h | 3,920 h | 3.8 sprints |
| 2 | CR-03 Anti-money-laundering reporting | $63,948 MXN | $291,670 MXN | 160 h | 3,760 h | 3.4 sprints |
| 3 | CR-02 Venues across the country | $11,408 MXN | $280,262 MXN | 320 h | 3,440 h | 2.6 sprints |
| 4 | CR-04 Redesign and virtual tour | $11,644 MXN | $268,618 MXN | 120 h | 3,320 h | 2.3 sprints |

One by one, every change looks small. Together, the four changes take a quarter of the operation reserve (25.29%) and 1.7 of the 4 hardening sprints (42.5%). CR-02 alone takes 0.8 sprint, almost as much as the other three together (0.9).

@fig-resources shows the same figures as progress bars for three cases: the requested set, the set the CCB approved (without CR-02), and the approved set with a second Senior Developer (*Mitigations and Their Cost*). The budget bar starts from the whole $1,200,000 MXN, so it also shows what IVA, profit, team fees, and operation take.

![Three groups of horizontal progress bars. Budget, out of the whole budget: IVA, profit, team fees, and operation services take about 70 percent; the operation reserve left is 22.4 percent of the budget for the requested set, 23.3 percent for the approved set, and 15.4 percent for the approved set with a second Senior Developer. Person-hours from week 7, out of 4,000 h: the requested set leaves 3,320 h, the approved set 3,640 h, and the approved set with a second Senior Developer 4,360 of 4,720 h. Hardening, out of 4 sprints: the requested set leaves 2.3 sprints, the approved set 3.1 sprints, and the approved set with a second Senior Developer all 4 sprints. Each bar is split by what takes the resource: IVA, profit, team fees, operation, CR-01, CR-03, CR-04, CR-02 (rejected), and the second Senior Developer](../images/cc-resources-left.svg "Resources left after each set of changes"){#fig-resources}

# Risk of the Set

Each change is measured with the risk metrics matrix (CI-DOC-05) together with the changes before it. Effort and Budget are therefore cumulative: the level of CR-04 is the level of the four changes together. Expertise, Resource allocation, and Legal compliance come from each change analysis, because they do not add up.

Table: Risk of each change measured as part of the set {#tbl-risk}

| CR | Effort (cumulative) | Budget (cumulative) | Time | Expertise | Resource allocation | Legal compliance | Overall | Average |
|---|---|---|---|---|---|---|---|---|
| CR-01 | 80 h ÷ 4,000 h = 2.00%: Low (1) | $3,941 ÷ $359,559 = 1.10%: Low (1) | No risk (0) | Very high (4) | Low (1) | No risk (0) | **Very high** | 1.17 |
| CR-03 | 240 h = 6.00%: Medium (2) | $67,889 = 18.88%: Medium (2) | No risk (0) | Very high (4) | Medium (2) | No risk (0) | **Very high** | 1.67 |
| CR-02 | 560 h = 14.00%: Medium (2) | $79,297 = 22.05%: High (3) | No risk (0) | Very high (4) | Medium (2) | No risk (0) | **Very high** | 1.83 |
| CR-04 | 680 h = 17.00%: High (3) | $90,941 = 25.29%: High (3) | No risk (0) | High (3) | Medium (2) | No risk (0) | **High** | 1.83 |

Time is No risk for all four because no sprint is added and no milestone moves. What they cost in time is the hardening they consume (@tbl-ledger).

Measured alone, CR-04 has Low effort (2.31%) and Low budget (4.15%). Measured as the last change of the set, both reach High. This is what the separate change analyses could not show.

Table: Ranking from most to least risky {#tbl-ranking}

| Rank | CR | Overall | Average | Effort | Note |
|---|---|---|---|---|---|
| 1 | CR-02 | Very high | 1.83 | 320 h | Pushes Budget to High |
| 2 | CR-03 | Very high | 1.67 | 160 h | — |
| 3 | CR-01 | Very high | 1.17 | 80 h | Already approved; its decision stands |
| 4 | CR-04 | High | 1.83 | 120 h | — |

The ranking follows the matrix: first the overall risk, then the average of the six values, then the effort. Expertise is Very high in three of the four changes and decides their overall risk, so it is where mitigation pays off.

# Mitigations and Their Cost

CR-01, CR-03, and CR-02 need skills that no member lists: network and VPN security, digital signing with mutual TLS, and data sync between sites. Their infrastructure work rests on the Senior Developer, with no backup. The CCB measured three ways of lowering that risk on the approved set (CR-01, CR-03, CR-04).

- **Training and pairing.** The Senior Developer uses the vendor onboarding of the AML module (CR-03) and the free documentation of Nginx and WireGuard, with no extra cash. The Mid-level Developer pairs on the work: 40 h on the proxy and tunnel (CR-01), 80 h on the signing and the authority API (CR-03), and 20 h reviewing the designs of CR-04, 140 h in all.
- **A second Senior Developer** with infrastructure and security experience (VPN, TLS, digital signing), at the fee of the current Senior Developer, $23,000 MXN per month. Hired in two weeks, the hire works weeks 9–26 (18 weeks): $95,612 MXN and 720 more person-hours.
- **Two more sprints.** The final release moves from week 26 to week 30. The team fees of 4 more weeks cost $71,132 MXN and add 800 person-hours.

Table: Approved set (CR-01, CR-03, CR-04) under each mitigation {#tbl-mitigations}

| Metric | Current team | Training and pairing | Second Senior Developer | Two more sprints |
|---|---|---|---|---|
| Effort | 360 h ÷ 4,000 h = 9.00%: Medium | 500 h ÷ 4,000 h = 12.50%: Medium | 360 h ÷ 4,720 h = 7.63%: Medium | 360 h ÷ 4,800 h = 7.50%: Medium |
| Budget | $79,533 ÷ $359,559 = 22.12%: High | 22.12%: High | $175,145 = 48.71%: **Prohibitive** | $150,665 = 41.90%: **Prohibitive** |
| Time | No risk; 0.9 hardening sprint used | No risk; 1.25 hardening sprints used | No risk; no hardening used | **Prohibitive**: the final release moves |
| Expertise | Very high | Medium: 2 members can do each skill | High: only the new hire has the skills | Very high |
| Resource allocation | Medium | Medium | Medium: the hire has to arrive by week 9 | Medium |
| Legal compliance | No risk | No risk | No risk | No risk |
| **Overall** | **Very high** | **High** | **Prohibitive** | **Prohibitive** |

Training and pairing lower Expertise to Medium at no cost, and the set ends at High, the level its Budget already has because of the AML license. A second Senior Developer would take more than a quarter of the operation reserve (26.59%) and push Budget to Prohibitive. Two more sprints are cheaper, but they also push Budget to Prohibitive, break the 6-month timeline agreed with the client, and add no skill.

The CCB chooses training and pairing. The operation reserve has to cover the rest of the project and the sensitivity of each change (IVA and the exchange rate), so it is not spent on capacity. A second Senior Developer is hired only if the Senior Developer is moved to other work during Sprints 3–10, the key-person risk.

With CR-02 in the set, no mitigation is affordable: with a second Senior Developer, Budget reaches $186,553 MXN, 51.88% of the reserve (Prohibitive). And the skill CR-02 needs most, data sync between sites, is outside the hire's profile, so Expertise stays Very high.

# Decision

Table: CCB decision on each change request {#tbl-decision}

| CR | Decision | Conditions |
|---|---|---|
| CR-01 | **Approved** on 2026-10-01; confirmed | Training and pairing on the proxy and tunnel in Sprints 3–4 |
| CR-03 | **Approved** | The AML module is contracted and the company registers with the authority at the start of Sprint 3. Pairing on the signing and the API. The manual reporting procedure stays ready as a contingency |
| CR-04 | **Approved with conditions** | Analyzed again without CR-02 before Sprint 7: done on 2026-11-26 (CR-04, *Reanalysis Without CR-02*); its overall risk stays High. The Mid-level Developer reviews the designs with the Project Manager |
| CR-02 | **Rejected** | Offered to the client as a phase 2 after the final release (*What Is Offered to the Client*) |
| CR-05 | **Approved** on 2026-11-26 | None. Overall risk Low: no cash and about 8 h |

Signed on 2026-11-19 by the General Director (CCB chair) and the Senior Developer. The measurement of the set and the arguments for the client were added on 2026-11-26; the decision did not change. CR-05 was approved on 2026-11-26 by the same members.

The consolidated change analysis recommended approving CR-02 together with CR-04. The CCB departs from that recommendation because the consolidated analysis did not count the hardening the set consumes. Measured as a set, CR-02 pushes the Budget of the set to High, takes 0.8 of the 4 hardening sprints, and keeps its Expertise Very high with any mitigation the reserve can pay.

CR-02 is rejected, not deferred. A deferred change waits in this project's register for a later sprint, and no sprint of this project has room for CR-02. If the client wants it, it is submitted again for phase 2.

# Why Each Change Is Approved or Rejected

## CR-01: Approved

- Without it, Clients cannot book online. It is the change that lets the venue sell over the internet.
- It is the cheapest change of the set: 1.10% of the operation reserve and 80 h.
- Its only Very high metric, Expertise, drops to Medium with training and pairing, at no cash cost.

## CR-03: Approved

- It is mandatory. The LFPIORPI is in force and treats the rental of real estate as a vulnerable activity. Without the report, every booking of the MVP is illegal, and the minimum fine of about $1.17 million MXN is close to the whole project budget.
- The project can pay for it: after CR-01 and CR-03, 81.1% of the operation reserve is left.
- It has to be live at the MVP, so deferring it is not an option either.

## CR-04: Approved with Conditions

- It has the lowest risk of the set (High), and its cash is a single camera.
- Without CR-02 it is simpler: the tour opens from the hall view of the monolith (CI-CODE-01), and the redesign covers only the public screens that exist.
- Its analysis assumed the Client Service of CR-02, which will not exist. The SCMP asks for a change to be analyzed again when another change it depends on is decided (*Coordinating Multiple Changes*), so CR-04 is analyzed again before Sprint 7.

## CR-02: Rejected

Table: Reasons for rejecting CR-02 {#tbl-reasons}

| # | Reason | What it breaks |
|---|---|---|
| 1 | **It lowers an approved security requirement.** RNF-SEG-002 asks for a physically independent database server. CR-02 lets the database of the new venues run in a container on the same host (D-17). | The security level the client approved in baseline v1. |
| 2 | **The team cannot verify it.** The team has no tester, and sync failures between sites are hard to reproduce. | The Definition of Done (SCMP, policy IC-04). |
| 3 | **Nobody on the team has the skill, and hiring does not solve it.** Expertise is Very high, and a second Senior Developer with the profile the project needs most leaves it Very high while Budget reaches 51.88% of the operation reserve (Prohibitive). | The delivery of the project if the Senior Developer is moved during Sprints 7–10. |
| 4 | **It takes time from hardening.** CR-02 takes 0.8 of the 4 hardening sprints, and the set with it takes 1.7 (42.5%), right before the final release. | The quality of release 2.0.0. |
| 5 | **It depends on things the project does not control.** Each venue needs hardware the client buys and installs, and nobody at the new venues is named to look after it. | The schedule: a late or undersized server delays a venue. |
| 6 | **It is not urgent.** The new venues open after the MVP, and the number of venues (5 to 10) is still an assumption. | Nothing: moving it to a phase 2 costs the client no booking today. |

# What Is Offered to the Client

The Project Manager presents each decision to the client at the Sprint Review, with an argument and a proposal.

## CR-03: Accepted, Not Negotiable

**Argument.** The law leaves no choice, and the project absorbs the change without moving the MVP or the price.

**What the client has to do:**

- register the company with the authority as a vulnerable activity at the start of Sprint 3;
- name the venue staff who capture the identification data of Clients who book at the desk;
- plan for the operating cost from the second year: the AML module and its storage cost $63,948 MXN per year (CR-03, *Recurring Cost*).

## CR-04: Accepted, Negotiated Scope

**Argument.** The tour arrives in release 2.0.0 with no change to price or dates, if the client agrees to a narrower scope.

**What the client agrees to:**

- a 360° tour of the six Monterrey halls, opened from the hall view, not from a map;
- a redesign of the Client's public screens only; staff and administration screens keep their design;
- halls captured empty; other setups, such as banquet or auditorium, are a later change request;
- approving the designs at the Sprint Review of Sprint 8.

## CR-02: Rejected, with a Counter-Offer

**Argument.** Building the network of venues now would put the final release at risk and lower the security level the client approved, for venues that open after the MVP and whose number is not fixed yet. Doing it as a second phase lets it be done properly.

**Counter-offer:**

1. **Phase 2 after the final release (week 26)**, with its own budget and schedule. It includes what this project cannot pay for: a specialist in data sync and multi-site networking, and a tester.
2. **The approved security level is kept.** In phase 2, each new venue gets a physically independent database server (RNF-SEG-002), specified by the team and bought by the client.
3. **A person in charge at each venue.** Before a venue opens, the client names who looks after its server and its internet link.
4. **Firm numbers.** The client confirms how many venues open and when, which today is an assumption.
5. **Nothing is lost meanwhile.** Release 2.0.0 keeps a single repository and the Object Storage of CR-03, which phase 2 can build on.
6. **An interim option.** If the client needs to show the new venues before phase 2, a page that lists them with their location and contact details, without availability or booking, can be requested as a new change request. It does not change the architecture.

# State of the Change Requests

Baseline v2 was published on 2026-11-26 with the decisions of CR-03 (D-21 to D-24), CR-04 (D-25 to D-27), and CR-05 (D-28 and D-29). The CCB took the document changes of the three requests as verified, so they move to Released (SCMP, *Delivering a New Baseline*).

Table: State of each change request after baseline v2 {#tbl-state}

| CR | State | Next step | Release |
|---|---|---|---|
| CR-01 | In implementation | Verification at the Sprint Review of Sprint 4 | Baseline v1; 1.0.0 (MVP) |
| CR-03 | Released in baseline v2 | Branch `cr-03/aml-reporting` opens in Sprint 3; code in Sprints 3–6 | Baseline v2; 1.0.0 (MVP) |
| CR-04 | Released in baseline v2 | Code in Sprints 7–10 | Baseline v2; 2.0.0 |
| CR-05 | Released in baseline v2 | Closed after this record is archived | Baseline v2 |
| CR-02 | Rejected | Archived with this document; the client may submit it again for phase 2 | — |
