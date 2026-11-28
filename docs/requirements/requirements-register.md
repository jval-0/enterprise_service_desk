# Enterprise Service Desk — Requirements Register

**Purpose:** Consolidated business requirements recoverable from the discovery conversation. This is a requirements register, not a PRD, SRS, architecture, database, API, or implementation specification.

**Status key:** `APPROVED` = explicitly approved or confirmed by the project owner; `PROVISIONAL` = planning proposal/estimate awaiting validation; `UNRESOLVED` = decision or detail remains open; `DEFERRED` = explicitly excluded from MVP and reserved for a later release.

Related records: [Requirements discovery](requirements-discovery.md) and [Open items](open-items.md).

## 1. Project scope and objectives

| ID | Status | Requirement |
|---|---|---|
| SCOPE-01 | APPROVED | The MVP includes Incident, Service Request, Access Request, Change Request, and Problem ticket types, together with their approved workflows and supporting capabilities. Additional features require separate project-owner approval. |
| SCOPE-02 | APPROVED | The platform is an internal service desk for one company. It is not a multi-tenant SaaS product. |
| SCOPE-03 | APPROVED | MVP priorities include ticket management, approvals, automatic routing and assignment, SLA management and escalation, notifications, audit trails, reporting and dashboards, and secure attachments. |
| SCOPE-04 | DEFERRED | A full Knowledge Base is out of MVP scope and may be considered after support teams accumulate useful guidance and documentation. |
| OBJ-01 | PROVISIONAL | The stated business problems are unstructured support requests across email, phone and informal channels; weak progress/ownership visibility; inefficient assignment/escalation; delayed response/resolution; insufficient accountability/audit history; and limited performance reporting. These are discovery context, not quantified acceptance criteria. |
| MET-01 | PROVISIONAL | Initial targets proposed: 100% of support requests recorded; 100% of tickets with assigned ownership; at least 90% SLA compliance; 100% audit coverage for important ticket activities; at least 85% employee satisfaction; and 30% fewer overdue tickets within six months. Measurement definitions and owner approval remain open. Satisfaction surveys are deferred, so the satisfaction target's measurement method is unresolved. |

## 2. Users, roles, and permissions

| ID | Status | Requirement |
|---|---|---|
| USER-01 | APPROVED | User groups include Employees/Requesters, Support Agents, Supervisors, IT Managers, System Administrators, and Approvers. Auditor access is also approved with the restrictions in AUD-02. “Support Team Leader” is removed; Supervisor is the official role. |
| USER-02 | PROVISIONAL | Initial planning estimate is 1,000 total platform users across all roles. Role-by-role counts are unknown. |
| AUTHZ-01 | APPROVED | Authorization is enforced by the backend, not only by frontend visibility controls. |
| AUTHZ-02 | APPROVED | Employees may see their own tickets and tickets explicitly shared with their department. Departmental tickets are not generally visible absent explicit sharing. |
| AUTHZ-03 | APPROVED | Support Agents may see tickets assigned to them and tickets belonging to their support team. |
| AUTHZ-04 | APPROVED | Supervisors may see tickets belonging to their support team. They may assign/reassign within the team, resolve team routing conflicts, reopen resolved tickets with a reason, monitor workload and SLA performance, and escalate tickets to IT Managers. |
| AUTHZ-05 | APPROVED | IT Managers may see tickets across all support teams and override routing and priority decisions across teams. |
| AUTHZ-06 | APPROVED | System Administrators have system-wide access, subject to audit logging and the approved read-only restriction on audit logs. |
| AUTHZ-07 | APPROVED | Supervisors oversee agents, monitor team workload and performance/SLA compliance, manage escalations, and resolve team-level assignment issues. Every support team must have at least one Supervisor; larger teams may have multiple. |
| AUTHZ-08 | APPROVED | Department Manager, IT Manager, Service Owner, Finance, Security, and other configured approver responsibilities apply as defined under Approval processes. |
| AUTHZ-09 | APPROVED | Auditor is read-only for authorized audit history and may export approved evidence in CSV/PDF. Auditor cannot modify tickets, approve requests, change configurations, or delete audit records. IT Management and the relevant Compliance/Records owner authorize Auditor assignment; System Administrators assign only after authorization. |
| AUTHZ-10 | APPROVED | System Administrators may view audit logs but may not modify or delete audit records. Ordinary users and Support Agents cannot access audit logs unless separately authorized. |

## 3. Ticket types and workflows

| ID | Status | Requirement |
|---|---|---|
| TYPE-01 | APPROVED | Support Incident, Service Request, Access Request, Change Request, and Problem. Each type has appropriate completion evidence/criteria as recorded in section 5. |
| TYPE-02 | APPROVED | Every ticket has a unique reference number, identifiable requester, and identifiable owner. Assignment, reassignment, comments, status changes, approvals, and resolution activity are auditable. |
| TYPE-03 | APPROVED | Ticket lifecycle includes NEW → SUBMITTED → ASSIGNED → IN_PROGRESS; waiting states PENDING_USER, PENDING_APPROVAL, and PENDING_THIRD_PARTY; and completion states RESOLVED, CLOSED, and CANCELLED. RESOLVED and CLOSED are distinct. Rejected approval-based requests move to REJECTED as specified in LIFE-06. |
| TYPE-04 | APPROVED | Ticket reopening is supported according to the approved policies in section 5. |
| TYPE-05 | UNRESOLVED | Actual company service names and the initial catalog/category/subcategory values are to be identified and validated with support teams during configuration. The payroll classification example is illustrative, not a confirmed catalog entry. |
| TYPE-06 | APPROVED | Requests rejected by an approver move to REJECTED. Requesters may revise and resubmit where company policy permits; the revised submission references the original rejected request, starts a new approval cycle, and does not alter original request or approval history. |

## 4. Approval processes

| ID | Status | Requirement |
|---|---|---|
| APR-01 | APPROVED | Incidents require no formal approval; teams respond immediately. |
| APR-02 | APPROVED | Service Requests require approval when financial thresholds are exceeded, resources are restricted, systems/data are sensitive, or company policy mandates approval. IT Manager or designated Service Owner defines service approval rules; Finance Manager/authorized Finance role sets financial thresholds; configured approvers decide individual requests. System Administrators maintain configuration subject to authorized business approval. |
| APR-03 | APPROVED | Access Requests require Department Manager approval first, then IT/Security approval where applicable, before provisioning. IT/Security approval applies to privileged/admin access, sensitive/confidential data, core banking/financial/production/critical business systems, security-sensitive roles/permissions, and systems designated by IT/Security. A required rejection prevents provisioning; rejection reason and approver are recorded. Revised submissions may be permitted under the business process. |
| APR-04 | APPROVED | Normal Changes require Department Manager and IT Manager approval. Standard Changes are low-risk, repeatable, pre-approved changes following an approved procedure. Emergency Changes use expedited approval for urgent service restoration or critical security risks, followed by documented review. IT Manager or designated Change Manager determines category and risk. Significant Problem corrective changes follow the Change Request approval process. Required approvals precede implementation except under an approved emergency procedure. Emergency changes are documented and reviewed after implementation. |
| APR-05 | APPROVED | Problems may be investigated without approval. Significant corrective changes may require management approval and follow the Change Request process. |
| APR-06 | UNRESOLVED | Exact financial thresholds, restricted-resource list, service-specific approval rules, and approver delegation/substitution have not been supplied. |
| APR-07 | APPROVED | Approvers must provide rejection reasons. Requesters receive email and in-app rejection notifications. Rejection decision, approver, reason, and timestamp are audited. Resubmissions require a new approval cycle with no automatic carryover: Access Request requires Department Manager and applicable IT/Security approvers; Change Request requires Department Manager and IT Manager; Service Request requires applicable approvers under configured service rules. Rejected Access Requests cannot be provisioned. |
| APR-08 | UNRESOLVED | Confirm how the approved full-approval rule for resubmitted Change Requests interacts with the previously approved Emergency Change procedure, which permits an approved emergency exception to normal pre-implementation approvals. |

## 5. Ticket lifecycle, resolution, and closure

| ID | Status | Requirement |
|---|---|---|
| LIFE-01 | APPROVED | The lifecycle and waiting/completion states are defined in TYPE-03. Response SLA keeps running in waiting states; resolution SLA pauses in PENDING_USER, PENDING_APPROVAL, and PENDING_THIRD_PARTY. SLA clocks stop in RESOLVED, CLOSED, or CANCELLED. |
| LIFE-02 | APPROVED | Assigned Agent marks a ticket Resolved and supplies resolution notes. Requester is notified, may confirm or reopen within 7 calendar days; no response for 7 calendar days triggers automatic closure. Closed tickets cannot be directly reopened; requester creates a new ticket linked to the original closed ticket. Original history is preserved. |
| LIFE-03 | APPROVED | Requesters may reopen resolved tickets within 7 calendar days. Agents and Supervisors may reopen resolved tickets with a recorded reason. Administrators may override reopening/closure restrictions with audit records. |
| LIFE-04 | APPROVED | Incident resolution evidence: service restored or workaround provided, with notes. Service Request: service/resource delivered, with completion details. Access Request: approvals completed and access provisioned, or formally rejected. Change Request: approved change implemented and verified, or formally cancelled with reason. Problem: root cause documented and corrective action or known error recorded. |
| LIFE-05 | APPROVED | Rejected Access Requests retain rejection outcome and approval history; they must not be represented as successfully provisioned. |
| LIFE-06 | APPROVED | Rejected requests move to REJECTED. Where company policy permits resubmission, the revised submission references the original, leaves its content and approval history unchanged, and begins a new approval cycle; prior approvals do not automatically carry over. Required approval roles by request type are in APR-07. |
| LIFE-07 | APPROVED | Rejection reasons are mandatory. Requesters receive email and in-app notifications. Rejection decision, approver, reason, and timestamp are audited. A rejected Access Request must never result in access provisioning. |

## 6. SLA and business calendars

| ID | Status | Requirement |
|---|---|---|
| SLA-01 | APPROVED | Standard business calendar: Monday–Friday, 08:00–17:00, Africa/Lagos (WAT, UTC+1), Nigerian public holidays. One company-wide calendar initially; future team-specific calendars are not MVP scope unless separately approved. |
| SLA-02 | APPROVED | Standard services use business-hours SLAs. Critical services may be configured for 24/7 SLA coverage. Support coverage and application uptime remain distinct from ticket SLA rules. |
| SLA-03 | APPROVED | Response SLA starts immediately when an employee submits a ticket and stops when an Agent sends the first meaningful requester-facing response. Qualifying responses: acknowledgement, request for information, troubleshooting instructions, or next steps. Automatic notifications, assignment, internal notes, and status-only changes do not count. Response SLA never pauses merely because the ticket is waiting. |
| SLA-04 | APPROVED | Resolution SLA runs in NEW, SUBMITTED, ASSIGNED, IN_PROGRESS; pauses in PENDING_USER, PENDING_APPROVAL, PENDING_THIRD_PARTY; stops in RESOLVED, CLOSED, CANCELLED. |
| SLA-05 | APPROVED | Configurable response/resolution targets: P1 15 minutes/4 hours; P2 30 minutes/8 hours; P3 4 business hours/2 business days; P4 8 business hours/5 business days. |
| SLA-06 | APPROVED | Configurable escalation thresholds: at 75% consumed notify Agent; 90% notify Agent and Supervisor; 100%/breach notify Agent, Supervisor, IT Manager. Use in-app, email, and real-time browser notification channels. Record escalation/breach events. Do not automatically alter assignment or priority unless an explicit rule is configured. |
| SLA-07 | APPROVED | Post-breach cadence: at breach notify Agent, Supervisor, IT Manager; 30 minutes after breach notify Supervisor and IT Manager again; 1 hour after breach notify IT Manager and designated on-call manager; every 2 hours thereafter notify IT Manager and designated on-call manager until Resolved, Closed, or Cancelled. P1 Critical: every 15 minutes after breach until resolved or authorized manager records an escalation-handling decision. Intervals are configurable by priority; all events are audited. |
| SLA-08 | UNRESOLVED | Identity/roster and responsibility for the designated on-call manager remain to be established. |
| SLA-09 | APPROVED | When an authorized manager records an escalation-handling decision for breached P1, stop P1-specific 15-minute reminders but continue general two-hour post-breach notifications until Resolved, Closed, or Cancelled. Record the manager decision, reason, actor, and timestamp. An authorized manager may reactivate P1 escalation if the situation worsens, recording a reason. |

## 7. Priority, impact, and urgency

| ID | Status | Requirement |
|---|---|---|
| PRI-01 | APPROVED | Priority levels: P1 Critical, P2 High, P3 Medium, P4 Low. Initial priority is calculated from impact and urgency using the approved matrix. |
| PRI-02 | APPROVED | Matrix (rows impact; columns urgency): Low impact → P4/P4/P3; Medium → P4/P3/P2; High → P3/P2/P1 for Low/Medium/High urgency respectively. |
| PRI-03 | APPROVED | High impact: multiple departments, critical business services, or significant number of employees affected. Medium: a department, team, or several employees. Low: one employee or non-critical function. High urgency: immediate action needed to prevent serious disruption, security risk, or significant service impact. Medium: timely action, workaround or limited delay acceptable. Low: normal scheduling sufficient. |
| PRI-04 | APPROVED | Agents may recommend priority changes; Supervisors approve within their teams; IT Managers may override across teams. Record previous/new impact, urgency, and priority values, reason, actor, and timestamp for changes. |
| PRI-05 | APPROVED | Requesters supply initial impact and urgency at submission; the system calculates initial priority using the approved matrix. Assigned Agents validate values during triage and may determine them when requesters cannot. Supervisors resolve disagreements and approve team priority changes; IT Managers may override across teams. P1 priority and Critical incident/service designation remain distinct. |

## 8. Routing and assignment

| ID | Status | Requirement |
|---|---|---|
| ROUTE-01 | APPROVED | Automatic routing considers ticket type, affected service/application, category/subcategory, department responsible for the service, impact/urgency, and support-team skills/availability. System selects the appropriate team. |
| ROUTE-02 | APPROVED | Select the highest-priority matching team under configurable routing rules. Equal matches go to designated primary team for service/category. Unmatched tickets or no available team go to Service Desk for Supervisor review. |
| ROUTE-03 | APPROVED | Supervisors can assign tickets to individual Agents and resolve team routing conflicts. Authorized Supervisors and IT Managers may manually reassign. IT Managers may override routing across teams. Assignment/reassignment/routing decisions and overrides are audited. |
| ROUTE-04 | APPROVED | Centralized configurable service catalog: services have service-dependent categories/subcategories; mappings support team routing, reporting, and service ownership. Authorized support management approves changes; System Administrators maintain approved configurations; changes audited; historical ticket classification preserved where appropriate. Catalog is not hardcoded. |

## 9. Critical services and incident management

| ID | Status | Requirement |
|---|---|---|
| CRIT-01 | APPROVED | Critical-service criteria: essential operations/processes; significant cross-department/employee impact; core banking, financial processing, production or critical infrastructure; serious security, regulatory, financial or data-integrity risk; or formal company designation. IT Management approves and maintains the critical-service register. |
| CRIT-02 | APPROVED | Critical incident/outage criteria: critical service unavailable/severely degraded; major business operation disrupted; serious security incident threatening systems/sensitive data; or production failure with significant financial, operational, or data-integrity consequences. |
| CRIT-03 | APPROVED | IT Manager, Supervisor, or authorized on-call personnel may declare an incident Critical. Agents may recommend Critical and immediately escalate suspected critical incidents. Potentially critical incidents are treated as Critical until assessed. Critical classification/priority changes require reason and audit record; IT Management may review/downgrade with justification and audit logging. |
| CRIT-04 | UNRESOLVED | Actual services and their criticality classifications are not yet entered in the register. Potential services are assessed against approved criteria; examples/candidates are not automatically critical. Critical designation does not itself imply P1; priority is determined under PRI-02 unless changed through authorized controls. |
| CRIT-05 | APPROVED | IT Management works with Service Owners to assess and maintain the Critical Service Register. Each entry records service name/description, business purpose, Service Owner, responsible team, criticality classification, impact if unavailable, SLA coverage, on-call requirements, and last review date. Review every six months and immediately after major business, security, service, or infrastructure changes affecting criticality. IT Management approves additions, removals, and classification changes; audit all changes. |

## 10. Notifications and authentication

| ID | Status | Requirement |
|---|---|---|
| NOT-01 | APPROVED | MVP supports in-app, email, and real-time browser notifications. SLA threshold/escalation notifications and requester resolution notifications are required. |
| NOT-02 | APPROVED | Planned maintenance: notify affected users at least 48 hours ahead by email and in-app, and show platform announcement including maintenance date, expected duration, affected services. System Administrators coordinate notices. |
| NOT-03 | APPROVED | Confirmed unexpected outages: notify by email as soon as confirmed; use alternative external channel if platform/email unavailable; provide updates during significant outages and a recovery notice. IT Managers oversee major outage communications. Affected services/status must be identified. Audit communication type, responsible personnel, timestamp, affected services, and notification details. |
| AUTH-01 | APPROVED | Employee authentication uses company email/password followed by OTP delivered to registered email. Email/password must validate before OTP is generated/sent; OTP is required to complete authentication. No SMS or additional MFA methods are required. |
| AUTH-02 | APPROVED | Google Gmail/Google Workspace is used for OTP and application email notifications. No external corporate identity provider is required for initial release. Specific integration method/credentials are for technical design. |
| NOT-04 | UNRESOLVED | Detailed ticket-event notification matrix, recipient preferences, notification content, and alternative external outage channel have not been specified. |

## 11. Audit logging and access

| ID | Status | Requirement |
|---|---|---|
| AUD-01 | APPROVED | Record ticket changes, assignment/reassignment, comments, status changes, approvals, resolution activities, SLA/escalation events, security events, administrative changes, permission/role changes, attachment uploads/downloads, maintenance/outage communications, audit access, and audit exports. Administrative actions are recorded. |
| AUD-02 | APPROVED | Ordinary users and Agents cannot modify or delete audit records. Authorized administrators and Auditors may view audit history; System Administrators have read-only log access. Auditor role restrictions and authorization are in AUTHZ-09/10. |
| AUD-03 | APPROVED | Support CSV and PDF audit exports. Record exports, including actor/user, timestamp, and export details. Auditor exports only approved evidence. |
| AUD-04 | APPROVED | Retention follows company-approved records-retention/compliance policy; no fixed duration is invented or hardcoded. |
| AUD-05 | UNRESOLVED | Applicable policies and exact retention durations remain unconfirmed separately for general application audit logs, authentication/security events, ticket/approval histories, attachments/supporting evidence, and exported audit reports. |
| AUD-06 | APPROVED | Compliance/Records Management identifies applicable company policies and confirms retention periods. IT Management reviews and approves operational implementation. System Administrators configure approved settings but do not independently determine retention durations. Auditors access retained records under approved read-only permissions. |

## 12. Reporting and dashboards

| ID | Status | Requirement |
|---|---|---|
| REP-01 | APPROVED | MVP reporting includes Ticket Volume, Ticket Backlog, Ticket Ownership, SLA Performance, Resolution Performance, Team Workload, and Approval Performance. |
| REP-02 | APPROVED | Employees see own tickets and request progress. Agents see assigned tickets, pending work, and personal SLA performance. Supervisors see team workload, backlog, overdue tickets, and agent performance. IT Managers see organization-wide operational performance. System Administrators see system activity and administrative audit information. |
| REP-03 | APPROVED | Include date, department, support-team, and ticket-type filters; provide CSV/PDF exports where appropriate. Dashboard data access must respect ticket authorization rules. |
| REP-04 | DEFERRED | Requester satisfaction surveys and advanced predictive analytics are deferred to a later release. |

## 13. Attachments and security

| ID | Status | Requirement |
|---|---|---|
| ATT-01 | APPROVED | MVP attachments are supported for all five ticket types, for example evidence, logs, plans, authorization documents, and investigation materials. |
| ATT-02 | APPROVED | File-size and file-type restrictions are configurable. Malware scanning occurs before uploaded files become accessible. Store attachment metadata. Audit uploads and downloads. |
| ATT-03 | APPROVED | Attachment access follows parent ticket authorization. Users cannot access attachments for tickets they cannot view. |
| ATT-04 | UNRESOLVED | Allowed file types, size limits, attachment retention, and accountable owner for the configurable limits are not specified. No storage provider is selected. |
| SEC-01 | APPROVED | Ticket access follows approved authorization policies and is enforced server-side. Ticket history remains available after closure under approved access rules. Administrative actions are audited. |

## 14. Availability, backup, and recovery

| ID | Status | Requirement |
|---|---|---|
| AV-01 | APPROVED | Service Desk application availability target is 99.5% monthly; platform is accessible 24/7. This is separate from ticket SLA hours and support staffing coverage. |
| AV-02 | APPROVED | Planned maintenance preferably outside normal business hours, with at least 48 hours' advance notice; schedule to minimize disruption. Unexpected outage communications and operational monitoring/recovery support the availability objective. |
| DR-01 | APPROVED | Automated daily database backups. Point-in-time recovery supported where available through selected database hosting plan. |
| DR-02 | APPROVED | RPO maximum 15 minutes of data loss; RTO service restoration within 4 hours. Encrypt backups and restrict access. Retain at least 30 days subject to company retention policy. Periodically test restoration. |
| DR-03 | APPROVED | Protect tickets/history, comments/conversations, approval workflows/history, assignment history, SLA/escalation history, audit records, attachment metadata/files, configuration, and other essential operational data. |
| DR-04 | APPROVED | Daily backups alone do not guarantee the approved 15-minute RPO. The hosting/database arrangement must support an appropriate recovery mechanism. Do not claim targets achieved until recovery implementation is tested. |

## 15. Support teams and operational coverage

| ID | Status | Requirement |
|---|---|---|
| OPS-01 | PROVISIONAL | Initial five-team structure, subject to validation against actual IT organization: IT Service Desk / First-Level Support; Application Support; Infrastructure and Network Support; Database Support; Information Security. This supersedes the earlier exploratory six-team list as the current proposed structure; exact organization remains to be confirmed. |
| OPS-02 | APPROVED | Each support team has at least one Supervisor; larger teams may have multiple. Exact Agent/Supervisor and total support headcounts remain unknown. |
| OPS-03 | APPROVED | Coverage: Service Desk Monday–Friday 08:00–17:00 WAT, no routine after-hours coverage, escalation where necessary; Application Support on-call for critical applications; Infrastructure/Network Support on-call for critical infrastructure incidents; Database Support on-call for critical database/production incidents; Information Security on-call for critical security incidents. Not every team must be staffed around the clock. |
| OPS-04 | PROVISIONAL | Initial capacity assumptions: approximately 1,000 total registered users including all roles; 30–50 average daily tickets and 100–150 peak daily tickets. Platform should accommodate growth without complete architectural redesign. No role-specific user counts are assumed. |
| OPS-05 | APPROVED | Maintain centralized company department register; each department has a Department Manager responsible for confirming/maintaining its information. Maintain centralized service register with service name, description, responsible team, designated Service Owner. IT Management oversees and approves ownership changes; authorized System Administrators maintain approved data; changes audited. |
| OPS-06 | UNRESOLVED | Actual department names/managers, service names/owners, agent counts, Supervisor counts per team, and total launch support staffing remain open. |

## 16. Cross-cutting unresolved requirements

See [open-items.md](open-items.md) for owners/dependencies and [requirements-discovery.md](requirements-discovery.md) for approval history. Key unresolved items include exact approval thresholds/configuration, retention periods, actual critical-service entries, the on-call manager roster, Emergency Change resubmission interpretation, notification details, and attachment limits/retention.

## Decision traceability — Prior approved round

| Decision ID | Status | Decision | Related requirement IDs | Approval source | Approval date |
|---|---|---|---|---|---|
| DEC-SLA-TARGETS | APPROVED | P1–P4 response and resolution targets; configurability and service calendar application | SLA-01, SLA-02, SLA-05 | Project Owner (Justin) | Not stated in available approval record |
| DEC-IMPACT-URGENCY | APPROVED | Impact/urgency definitions and matrix; initial priority calculation and authorized priority changes | PRI-01–PRI-05 | Project Owner (Justin) | Not stated in available approval record |
| DEC-SLA-ESCALATION | APPROVED | 75/90/100% threshold notifications and post-breach escalation cadence | SLA-06–SLA-08 | Project Owner (Justin) | Not stated in available approval record |
| DEC-CRITICAL-CLASSIFICATION | APPROVED | Critical-service/incident criteria, declaration authority, interim handling, review, and audit | CRIT-01–CRIT-04 | Project Owner (Justin) | Not stated in available approval record |
| DEC-AUDIT-ACCESS | APPROVED | Auditor/System Administrator access, export accountability, and policy-based audit retention | AUTHZ-09, AUTHZ-10, AUD-01–AUD-05 | Project Owner (Justin) | Not stated in available approval record |

The approval source is preserved from the owner's explicit approval in the discovery conversation. No approval date was included in that source, so none is inferred. The exact audit-retention policy and period remain unresolved (AUD-05/OI-01).

## Decision traceability — Current approved round

| Decision ID | Status | Decision | Related requirement IDs | Approval source | Approval date |
|---|---|---|---|---|---|
| DEC-P1-HANDLING | APPROVED | Stop 15-minute P1 reminders after a manager decision; continue two-hour cadence; record decision; allow reasoned reactivation | SLA-07, SLA-09 | Project Owner | 2026-11-28 (Africa/Lagos) |
| DEC-IMPACT-OWNERSHIP | APPROVED | Requester inputs, system calculation, Agent validation, Supervisor disagreement/change authority, IT Manager override, and full change record | PRI-01, PRI-04, PRI-05 | Project Owner | 2026-11-28 (Africa/Lagos) |
| DEC-REJECT-RESUBMIT | APPROVED | REJECTED status, reason/notification/audit rules, immutable original, linked revised submission, new approval cycle and type-specific approval roles | TYPE-03, TYPE-06, APR-03, APR-04, APR-07, LIFE-05–LIFE-07 | Project Owner | 2026-11-28 (Africa/Lagos) |
| DEC-CRITICAL-REGISTER | APPROVED | Register ownership, assessment criteria, required fields, six-month and event-triggered reviews, approval and audit | CRIT-01, CRIT-04, CRIT-05 | Project Owner | 2026-11-28 (Africa/Lagos) |
| DEC-AUDIT-RETENTION-OWNERSHIP | APPROVED | Compliance/Records identifies policy and periods; IT Management approves operations; System Administrators configure; Auditors have authorized read-only access | AUD-02, AUD-05, AUD-06 | Project Owner | 2026-11-28 (Africa/Lagos) |

The five retention periods remain unresolved as listed in AUD-05/OI-01; this approval establishes responsibility, not durations.
