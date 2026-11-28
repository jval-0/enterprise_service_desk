# Enterprise Service Desk — Open Items

This register contains unresolved decisions, organizational dependencies, provisional planning assumptions, and a brief history of items resolved by approval. Approved requirements are in [requirements-register.md](requirements-register.md); the discovery log and question history are in [requirements-discovery.md](requirements-discovery.md); question tracking and counts are in [discovery-progress.md](discovery-progress.md).

## Unresolved decisions and dependencies

| ID | Status | Open item / decision needed | Responsible owner (known or proposed) | Dependency / impact |
|---|---|---|---|---|
| OI-01 | UNRESOLVED | Confirm exact retention periods separately for (a) general application audit logs, (b) authentication/security events, (c) ticket/approval histories, (d) attachments/supporting evidence, and (e) exported audit reports. The responsibility model is approved: Compliance/Records identifies policy and periods; IT Management approves operational implementation; System Administrators configure but do not set durations. | Compliance/Records Management owner; IT Management reviews/approves | Needed to finalize retention and evidence obligations; do not invent durations. |
| OI-04 | UNRESOLVED | Populate the Critical Service Register with actual service entries and classifications. The six-month formal review and immediate event-triggered review rule are approved. | IT Management with Service Owners | Criticality affects 24/7 SLA coverage, on-call escalation, and incident classification. |
| OI-05 | UNRESOLVED | Set actual service-specific financial thresholds, restricted-resource list, policy-mandated approval rules, and configured approver assignments. | Finance Manager/authorized Finance role for financial thresholds; IT Manager/Service Owner for service rules | Needed to apply the approved conditional Service Request approval framework. |
| OI-07 | UNRESOLVED | Identify designated on-call manager role/roster and who maintains it. | IT Management / operational on-call owner (proposed) | Required for the approved one-hour and recurring post-breach escalation recipients. |
| OI-08 | UNRESOLVED | Confirm Agent and Supervisor headcounts by team, number of Supervisors per team, and total support personnel at launch. | Company IT leadership / support organization owner (not named) | Exact counts are expressly outstanding; do not estimate them as decisions. |
| OI-09 | UNRESOLVED | Populate actual department names, Department Managers, service names, Service Owners, and responsible support teams. | Department Managers maintain department data; IT Management approves service ownership; System Administrators enter approved data | Required for approvals, visibility/sharing, routing, accountability, and reporting. |
| OI-10 | UNRESOLVED | Validate actual service/category/subcategory catalog entries and ticket event notification matrix, recipients, and preferences. | Relevant support management/service owners (proposed); IT Management for service catalog oversight | Catalog values are configurable and not hardcoded; detailed event notifications are not fully specified. |
| OI-11 | UNRESOLVED | Set permitted attachment file types, size limits, retention requirements, and accountable configuration owner. | Security/Records and support policy owners (proposed; not confirmed) | Configurable controls, malware scan, parent-ticket authorization, metadata, and upload/download auditing are approved; exact values are not. |
| OI-12 | UNRESOLVED | Identify approved alternative external channel and decision owner for major outage notices when both platform and email are unavailable. | IT Managers oversee major outage communications; channel owner not identified | An alternative channel is required where necessary but no channel has been selected. |
| OI-14 | UNRESOLVED | Clarify whether resubmitted Emergency Change Requests must obtain Department Manager and IT Manager approvals in every case, or whether the previously approved emergency procedure exception can apply. | IT Manager/designated Change Manager with Project Owner | New resubmission rule specifies both approvals for Change Requests; existing Emergency Change rule allows an approved emergency procedure exception. Preserve both until applicability is decided. |

## Items resolved by approved decisions

| ID | Status | Resolved decision | Approval source/date | Requirement references |
|---|---|---|---|---|
| OI-02 | APPROVED | After the P1-specific 15-minute reminders stop due to a manager's recorded handling decision, general two-hour notifications continue until a terminal ticket state; authorized manager may reactivate P1 escalation with a reason. | Project Owner / 2026-11-28 (Africa/Lagos) | DEC-P1-HANDLING; SLA-09 |
| OI-03 | APPROVED | Requesters provide initial impact/urgency; system calculates priority; Agents validate or determine missing values; Supervisors resolve disagreements/approve within-team changes; IT Managers may override across teams; changes are fully recorded. | Project Owner / 2026-11-28 (Africa/Lagos) | DEC-IMPACT-OWNERSHIP; PRI-05 |
| OI-06 | APPROVED | Rejected requests can be revised/resubmitted where company policy permits; the revision references the original, leaves original history unchanged, and starts a new approval cycle without carrying approvals forward. | Project Owner / 2026-11-28 (Africa/Lagos) | DEC-REJECT-RESUBMIT; TYPE-06; LIFE-06 |
| OI-13 | APPROVED | Resubmission approval roles are Department Manager plus applicable IT/Security for Access; Department Manager plus IT Manager for Change; configured applicable approvers for Service Requests. Rejection reasons, requester email/in-app notices, and audit details are required; rejected Access Requests are not provisioned. | Project Owner / 2026-11-28 (Africa/Lagos) | DEC-REJECT-RESUBMIT; APR-07; LIFE-07 |

## Provisional planning assumptions

| ID | Status | Assumption | Validation owner / trigger |
|---|---|---|---|
| PA-01 | PROVISIONAL | Approximately 1,000 registered users total across Employees, Agents, Supervisors, IT Managers, and System Administrators. Role breakdown is unknown. | Company project owner/IT leadership to validate during capacity planning. |
| PA-02 | PROVISIONAL | Expected average 30–50 tickets per day and peak 100–150 tickets per day. | Service Desk leadership to validate against observed or forecast demand. |
| PA-03 | PROVISIONAL | Initial five-team structure: IT Service Desk / First-Level Support; Application Support; Infrastructure and Network Support; Database Support; Information Security. Subject to validation against actual IT organization. | Company IT leadership. |
| PA-04 | PROVISIONAL | Initial success measures proposed: 100% support-request recording, 100% ticket ownership, ≥90% SLA compliance, 100% important-activity audit coverage, ≥85% employee satisfaction, 30% overdue-ticket reduction within six months. | Project owner and business stakeholders to approve definitions, measurement baseline and periods. Satisfaction survey is deferred, so its measurement method is unresolved. |

## Deferred scope

| ID | Status | Item | Revisit condition |
|---|---|---|---|
| DF-01 | DEFERRED | Full Knowledge Base. | Reconsider after useful troubleshooting guides, recurring resolutions, and internal documentation have accumulated, or on separate project-owner approval. |
| DF-02 | DEFERRED | Requester satisfaction surveys and advanced predictive analytics. | Later release or separate project-owner approval. |

## Notes

- Application availability target (99.5% monthly, 24/7), standard ticket SLA calendar, support coverage, and critical-service 24/7 ticket SLA are distinct approved requirements; none substitutes for another.
- Backup/recovery targets (daily database backups, maximum 15-minute RPO, four-hour RTO, encrypted restricted-access backups, at least 30-day retention subject to company policy, and periodic restore tests) are approved business requirements. The hosting/recovery capability must be tested before target achievement is claimed. This technical feasibility dependency does not alter the approved targets.
- No owner is invented where the project owner has not named one; roles above are only assigned where the approved decisions identify them or are marked proposed.
