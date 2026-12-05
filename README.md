![RetailNova — Stakeholder Requirements and Process Improvement](07_Portfolio_Assets/RetailNova_Project_Banner.png)

# RetailNova | Stakeholder Requirement Analysis & Process Improvement

**Business Analyst portfolio case study · YUVA Internship – Week 2**  
**Prepared by:** Adarsh Yadav | **Role:** Junior Business Analyst (simulation)

An end-to-end business analysis case study for a fictional e-commerce returns and refund management process. The project translates simulated stakeholder needs into a structured requirements catalogue, process redesign, prioritized release scope, traceability matrix, acceptance criteria and a KPI measurement framework.

> **Simulation disclosure:** RetailNova is fictional. Interviews, workshop decisions, requirements, financial thresholds and proposed targets are simulated. No production system was implemented, no actual UAT was executed and no business performance improvements were measured.

## Project at a glance

![Project documentation achievements: 6 stakeholders, 39 requirements, 15 gaps, 4 conflicts, 39 acceptance criteria, 100% RTM mapping, 10 KPIs and zero missing lookup references](07_Portfolio_Assets/Project_Achievements.png)

**Start here:** [Final Business Requirements Document (BRD)](06_Final_Deliverables/RetailNova_Final_BRD.docx) · [Excel analysis workbook](04_Requirement_Analysis/RetailNova_Requirements_Analysis.xlsx) · [Strategic recommendations](01_Project_Documentation/RetailNova_Strategic_Recommendations.docx)

## Business problem

The simulated current-state process relies on fragmented spreadsheets, manual eligibility checks, interdepartmental handoffs and manual financial verification. These conditions create potential delays, duplicated effort, limited customer visibility, refund errors and incomplete management reporting.

The objective is to design a centralized, transparent and financially controlled returns and refund workflow while balancing stakeholder needs, technology constraints and implementation feasibility.

## Business analysis approach

| Stage | Technique | Output |
|---|---|---|
| Discover | Stakeholder register and power–interest matrix | Six stakeholder groups and engagement strategies |
| Elicit | Simulated interviews and cross-functional workshop | 40 interview questions, 30 simulated responses, 8 workshop decisions |
| Analyze | Requirement classification and gap analysis | 39 requirements and 15 process gaps |
| Design | AS-IS and TO-BE process mapping | Current and proposed workflows |
| Prioritize | MoSCoW and conflict resolution | Proposed release priorities and 4 simulated conflict resolutions |
| Trace | Excel XLOOKUP and coverage checks | RTM with 100% mapping coverage and zero missing lookups in the verified summary |
| Validate | Acceptance criteria and proposed validation methods | 39 criteria; actual testing remains pending |
| Measure | KPI definitions, owners and targets | 10 proposed KPIs and a benefits measurement framework |
| Recommend | BRD consolidation, feasibility considerations and reflection | 21-page final BRD and strategic recommendations |

## Key analytical findings

### 1. Requirement classification

| Category | Count | Share |
|---|---:|---:|
| Business | 6 | 15.38% |
| Functional | 18 | 46.15% |
| Non-functional | 6 | 15.38% |
| Business rules | 5 | 12.82% |
| Constraints | 4 | 10.26% |
| **Total** | **39** | **100.00%** |

![Requirement category distribution](07_Portfolio_Assets/Requirement_Distribution.png)

Functional requirements form the largest category, reflecting the need for improved system capabilities, integration and workflow automation. Individual percentages may differ slightly from 100% due to rounding.

### 2. Process redesign

| AS-IS challenges | Proposed TO-BE improvements |
|---|---|
| Fragmented return records | Centralized return requests with unique IDs |
| Manual eligibility verification | Configured eligibility rules and selective automation |
| Limited customer visibility | Self-service status tracking and email notifications |
| Manual refund processing and potential errors | Risk-based authorization and duplicate refund prevention |
| Limited audit and performance visibility | Protected audit records and management KPI reporting |

**Process maps:** [AS-IS diagram (PNG)](05_Process_Diagrams/RetailNova_AS_IS_Process.png) · [TO-BE diagram (PNG)](05_Process_Diagrams/RetailNova_TO_BE_Process.png) · [Editable Draw.io sources](05_Process_Diagrams/)

The proposed workflow retains human review for physical inspection, disputed returns and high-risk refunds. Eligible refunds of INR 5,000 or less without suspicious flags may undergo automated validation; higher-value or suspicious refunds require manual financial authorization.

### 3. MoSCoW prioritization

![MoSCoW priority distribution: 32 Must, 5 Should, 1 Could, 1 Won't](07_Portfolio_Assets/MoSCoW_Priority_Distribution.png)

32 of 39 catalogue items are classified as Must Have. This includes mandatory business rules, objectives and project constraints; it does not mean 82.05% of development effort is mandatory. Scope, effort and release feasibility require further assessment. SMS notifications are deferred from the proposed initial release.

### 4. Stakeholder conflict resolution

| Conflict | Proposed resolution |
|---|---|
| Refund speed vs. financial control | Risk-based refund authorization |
| Automation vs. human intervention | Selective automation with human exception review |
| Information access vs. data security | Role-based access control and least privilege |
| Feature expectations vs. budget and timeline | Phased implementation and scope prioritization |

All four conflicts were addressed in the simulated workshop. These are proposed resolutions, not actual stakeholder approvals.

### 5. Requirement traceability and validation planning

![RTM coverage: 39 mapped requirements and zero missing lookup references](07_Portfolio_Assets/RTM_Coverage_Summary.png)

The RTM connects requirement IDs to stakeholder sources, interview references, workshop decisions, priorities, proposed releases, acceptance criteria and validation methods. Mapping coverage measures populated documentation links, not semantic correctness, implementation or test success.

![Validation status distribution: 34 Not Tested, 4 Not Assessed, 1 Deferred](07_Portfolio_Assets/Validation_Status_Distribution.png)

All 39 requirements have documented acceptance criteria. No tests were executed: 34 items are Not Tested, four are Not Assessed and one is Deferred. Proposed methods include functional testing, UAT, boundary-value testing, access control testing, integration testing and feasibility reviews.

### 6. KPI and benefits framework

| KPI | Proposed target |
|---|---|
| Manual processing workload reduction | ≥50% from agreed baseline |
| Refund initiation time | ≤48 hours from final approval |
| Customer satisfaction score | ≥90% |
| Refund error rate | <2% |
| Return rate | To be agreed after baseline analysis |
| Cost per return | To be agreed after baseline analysis |
| Refund audit completeness | 100% of reviewed records |
| System availability | ≥99.5% monthly |
| Standard page load time | ≤3 seconds under agreed conditions |
| High-risk refund approval compliance | 100% |

![KPI measurement readiness: 80% targets defined, 20% pending, all data sources, owners and requirement references identified, no baseline or actual measurements](07_Portfolio_Assets/KPI_Measurement_Readiness.png)

Eight of the ten KPIs have proposed quantitative targets. All ten have documented data sources, owners and requirement references; none have established baselines or measured actual performance. The refund initiation target excludes subsequent external payment-provider settlement time.

## Strategic recommendations

- Establish a centralized returns management platform and a single source of request information.
- Automate routine workflow activities while retaining necessary human oversight.
- Introduce risk-based refund authorization, duplicate prevention and audit controls.
- Improve customer self-service, status visibility and proactive notifications.
- Implement role-based access control, secure authentication and data protection.
- Establish management reporting and an accountable KPI measurement framework.
- Use phased delivery, validate integration feasibility and collect pre-implementation baseline data.

The proposed initial implementation boundary is **INR 15 lakh and 12 weeks**, subject to effort estimation, resource availability, technical feasibility and formal approval. These are simulation planning constraints, not validated project estimates.

## Repository structure

```text
RetailNova-Stakeholder-Requirement-Analysis/
├── 01_Project_Documentation/    # BRD drafts, recommendations, reflection
├── 02_Stakeholder_Interviews/    # Questionnaire and simulated responses
├── 03_Meeting_Notes/            # Simulated stakeholder workshop MoM
├── 04_Requirement_Analysis/     # Stakeholder and requirement analysis workbooks
├── 05_Process_Diagrams/         # AS-IS and TO-BE PNG / Draw.io files
├── 06_Final_Deliverables/       # Final consolidated BRD
├── 07_Portfolio_Assets/         # Banner, charts and visual summaries
└── README.md
```

## Deliverables

| Deliverable | Location |
|---|---|
| Final Business Requirements Document | [RetailNova_Final_BRD.docx](06_Final_Deliverables/RetailNova_Final_BRD.docx) |
| Requirements analysis workbook | [RetailNova_Requirements_Analysis.xlsx](04_Requirement_Analysis/RetailNova_Requirements_Analysis.xlsx) |
| Stakeholder analysis and supporting documentation | [Project documentation](01_Project_Documentation/) and [Requirement analysis](04_Requirement_Analysis/) |
| Stakeholder interview materials | [Interview documents](02_Stakeholder_Interviews/) |
| Workshop minutes | [Meeting notes](03_Meeting_Notes/) |
| Process diagrams | [Process diagrams](05_Process_Diagrams/) |
| Strategic recommendations | [RetailNova_Strategic_Recommendations.docx](01_Project_Documentation/RetailNova_Strategic_Recommendations.docx) |
| Project reflection | [RetailNova_Project_Reflection.docx](01_Project_Documentation/RetailNova_Project_Reflection.docx) |

## Tools and skills demonstrated

| Tools | Business analysis competencies |
|---|---|
| Microsoft Excel (XLOOKUP, COUNTIF/COUNTIFS, tables, conditional formatting, charts) | Requirements elicitation, classification, traceability, KPI design and documentation quality checks |
| Draw.io / diagrams.net | AS-IS / TO-BE process mapping, gap analysis and workflow redesign |
| Microsoft Word | BRD writing, meeting documentation, strategic recommendations and reflection |
| GitHub | Portfolio organization and project documentation |

## Limitations and next steps

A real implementation would require stakeholder sign-off, baseline data collection, detailed cost and schedule estimates, API and integration assessment, risk-control validation, UAT execution and post-implementation performance monitoring. This portfolio demonstrates the business analysis lifecycle and proposed solution design, not realized business benefits.

*Portfolio visual assets are recreated from the documented project figures for readability; the original Excel workbook and Draw.io diagrams are the supporting work products.*

---

**Adarsh Yadav** — Business Analyst portfolio | YUVA Internship case study
