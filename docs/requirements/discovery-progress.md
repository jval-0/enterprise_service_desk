# Enterprise Service Desk — Discovery Progress

**Last updated:** 2026-11-28 (Africa/Lagos)  
**Current round:** R09 — four organizational dependencies and one Project Owner decision remain  
**Current question:** 5  
**Next pending question:** R09-Q05 — Do resubmitted Emergency Change Requests require both approvals in all cases, or can the approved emergency exception apply?

## Progress counts

The historical discovery record did not assign IDs to questions, and the initial discovery questionnaire included bundled subquestions across 16 areas. Therefore, the **complete historical total is not yet verifiable**. The counts below cover the **45 individually identifiable questions** presented in nine explicit five-question sets; they must not be interpreted as the total number of all questions ever raised.

| Measure | Count among the 45 identifiable questions |
|---|---:|
| Approved | 35 |
| Rejected | 0 |
| Deferred | 1 |
| Pending Project Owner decision | 1 |
| Unresolved (answered in part or dependent on missing company detail) | 8 |
| Total identifiable five-question prompts | 45 |
| Complete historical total | Not yet verifiable |

There are **10 unresolved open items** in [open-items.md](open-items.md). Of these, nine are organizational/policy/configuration inputs requiring company stakeholders; one (OI-14) is a business-rule interpretation requiring resolution by IT/change leadership and the Project Owner. These dependencies are not counted as pending discovery questions unless presented as a question requiring a separate Project Owner decision.

### Why the complete historical total is not yet verifiable

- The initial discovery covered 16 subject areas with multiple embedded decision questions but did not assign question IDs or enumerate every subquestion.
- Earlier five-question sets were not recorded with consistent question-level status and approval dates.
- This file reconstructs the nine explicit five-question sets from the available conversation and records only traceable outcomes. Historical approval dates not stated in the source are marked as not recorded, not inferred.

## Question ledger

Question IDs use `Rnn-Qnn`. Dates marked **Not recorded** were absent from the available source. Recommendations are discovery guidance, not approved requirements.

### R01 — Initial priority questions

| ID | # | Question | Why it matters | Recommended approach | Status | Project Owner decision / date |
|---|---:|---|---|---|---|---|
| R01-Q01 | 1 | What business problems must the service desk solve, and how will success be measured? | Objectives and measures set scope and acceptance criteria. | Confirm problem statement and approve measurable targets with baselines and periods. | UNRESOLVED | Problems were described; initial metrics remain provisional. Approval date not recorded. |
| R01-Q02 | 2 | Which organization(s) and user groups will the MVP serve? | Defines service boundary and user population. | Serve the single company and its defined employee/support/management roles; validate any additional user scope separately. | APPROVED | Internal single-company platform and user groups confirmed; multi-tenant SaaS excluded. Approval date not recorded. |
| R01-Q03 | 3 | Which ticket types and lifecycle states are required? | Defines supported work and completion flow. | Include the five identified ticket types with distinct resolution/closure and type-specific completion criteria. | APPROVED | All five MVP types and lifecycle requirements approved. Approval date not recorded. |
| R01-Q04 | 4 | Which support teams handle tickets, and how are tickets assigned/reassigned? | Determines ownership and routing responsibilities. | Use configurable routing, manual reassignment, team/agent assignment, escalation, and auditable history; validate actual team structure. | UNRESOLVED | Routing/assignment rules approved; five-team structure remains provisional and staffing unknown. Approval date not recorded. |
| R01-Q05 | 5 | How are priorities set, and what response/resolution targets apply? | Priority and targets drive service handling and performance reporting. | Use impact/urgency and configurable priority-based targets aligned with the approved calendar. | APPROVED | Priority matrix, P1–P4 targets, calendar, and SLA rules approved. Approval date not recorded. |

### R02 — Approval, access, reopening, and SLA operation

| ID | # | Question | Why it matters | Recommended approach | Status | Project Owner decision / date |
|---|---:|---|---|---|---|---|
| R02-Q01 | 1 | Which ticket types or conditions require approval, and who approves? | Prevents unauthorized requests while allowing urgent incident response. | Apply type-specific approval rules and configure authorized approvers. | APPROVED | Incident, conditional Service Request, Access, Change, and Problem approval rules approved. Approval date not recorded. |
| R02-Q02 | 2 | Who may see tickets across departments and teams? | Establishes confidentiality and operational visibility. | Enforce role- and sharing-based permissions on the backend. | APPROVED | Employee, Agent, Supervisor, IT Manager, and Administrator visibility approved. Approval date not recorded. |
| R02-Q03 | 3 | Who may reopen tickets, and under what conditions? | Preserves accountability while allowing unresolved work to resume. | Define requester time limit, staff reason requirement, and closed-ticket handling. | APPROVED | Seven-day requester reopen window, staff reopening with reason, closed-ticket linking, and audited admin override approved. Approval date not recorded. |
| R02-Q04 | 4 | Which business calendar applies to SLA calculations? | SLA measurements depend on hours, holidays, and timezone. | Use a company-wide calendar initially and identify any 24/7 critical-service exceptions. | APPROVED | Monday–Friday, 08:00–17:00 WAT, Nigerian public holidays; critical service option approved. Approval date not recorded. |
| R02-Q05 | 5 | Which waiting states pause SLAs, and what criteria route tickets automatically? | Controls target calculations and team ownership. | Pause only the specified resolution clock in approved waiting states; route using service, type, category, urgency/impact, skills, and availability. | APPROVED | Response continues; resolution pauses in named waiting states; routing criteria approved. Approval date not recorded. |

### R03 — Approval details, fallback routing, and resolution

| ID | # | Question | Why it matters | Recommended approach | Status | Project Owner decision / date |
|---|---:|---|---|---|---|---|
| R03-Q01 | 1 | What makes a Service Request require authorization? | Gives requesters and approvers predictable authorization criteria. | Configure financial thresholds, restricted resources, sensitive systems/data, and policy rules with business owners. | APPROVED | Conditional triggers and Finance/IT/Service Owner responsibilities approved; actual thresholds/configuration remain open. Approval date not recorded. |
| R03-Q02 | 2 | When is IT/Security approval required for an Access Request? | Protects privileged access and sensitive systems/data. | Require Department Manager first, then IT/Security for approved sensitive access conditions. | APPROVED | Trigger conditions, order, rejection handling, and provisioning restriction approved. Approval date not recorded. |
| R03-Q03 | 3 | How are Standard, Normal, and Emergency Changes classified and approved? | Controls risk and authorization before implementation. | Use the approved change classes, risk authority, emergency procedure, and after-action review. | APPROVED | Classification, approval roles, emergency exception and review approved. Approval date not recorded. |
| R03-Q04 | 4 | What happens when routing finds equal matches, no match, or no available team? | Prevents tickets from becoming ownerless. | Choose the configured primary team for ties and Service Desk fallback for unmatched/unavailable cases. | APPROVED | Matching precedence, fallback, supervisor conflict resolution, IT Manager override, and audit approved. Approval date not recorded. |
| R03-Q05 | 5 | What evidence is required to resolve and close each ticket type? | Makes completion auditable and consistent. | Define evidence by ticket type and keep Resolved distinct from Closed. | APPROVED | Type-specific evidence, requester notice, seven-day auto-close and reopening rules approved. Approval date not recorded. |

### R04 — Role, response, escalation, audit, and reporting

| ID | # | Question | Why it matters | Recommended approach | Status | Project Owner decision / date |
|---|---:|---|---|---|---|---|
| R04-Q01 | 1 | Is Support Team Leader separate from Supervisor? | Prevents conflicting role and permission definitions. | Use one official role unless separate responsibilities are explicitly required. | APPROVED | Supervisor is the official role; Support Team Leader removed. Approval date not recorded. |
| R04-Q02 | 2 | What starts and stops the response SLA? | Enables consistent response compliance measurement. | Start at submission and stop at first meaningful requester-facing agent message. | APPROVED | Start, qualifying responses, and excluded automatic/internal events approved. Approval date not recorded. |
| R04-Q03 | 3 | Who is notified as SLA consumption approaches or breaches target? | Defines timely action and escalation accountability. | Use configurable threshold notifications by priority and record each event. | APPROVED | 75%, 90%, 100% escalation thresholds, channels, and audit approved. Approval date not recorded. |
| R04-Q04 | 4 | What audit events, access, retention, and export are required? | Supports accountability and evidence needs. | Audit key events, restrict log access, export approved evidence, and follow company retention policy. | APPROVED | Event coverage, read-only access, CSV/PDF export, and policy-based retention approved; exact duration remains open. Approval date not recorded. |
| R04-Q05 | 5 | Which MVP reports and dashboards are needed, and by whom? | Ensures performance visibility supports operational decisions. | Provide role-scoped core volume, backlog, ownership, SLA, resolution, workload, and approval reporting. | APPROVED | Measures, role audiences, filters, exports approved; surveys/predictive analytics deferred. Approval date not recorded. |

### R05 — MVP boundary, integrations, files, knowledge, and capacity

| ID | # | Question | Why it matters | Recommended approach | Status | Project Owner decision / date |
|---|---:|---|---|---|---|---|
| R05-Q01 | 1 | Which capabilities and ticket types are launch-critical? | Prevents unapproved feature expansion. | Include the five approved types and their supporting workflows; separately approve additions. | APPROVED | All five ticket types and the listed supporting capabilities are MVP scope. Approval date not recorded. |
| R05-Q02 | 2 | Which existing systems must the MVP integrate with? | Required services affect authentication and communication. | Use company email/password plus email OTP and Google email for OTP/application mail; no corporate IdP initially. | APPROVED | Google Gmail/Workspace approved; method/credentials reserved for technical design. Approval date not recorded. |
| R05-Q03 | 3 | Are file attachments required, and what controls apply? | Files may carry sensitive operational evidence. | Support files under configurable limits, malware scan, ticket permissions, metadata, and audit. | APPROVED | Secure attachments for all five ticket types approved; provider unspecified. Approval date not recorded. |
| R05-Q04 | 4 | Is a Knowledge Base required for the MVP? | Determines self-service and content-management scope. | Defer until support content is sufficiently established, absent separate approval. | DEFERRED | Full Knowledge Base deferred. Approval date not recorded. |
| R05-Q05 | 5 | What usage, application availability, and recovery expectations apply? | Capacity and continuity targets require a business baseline. | Set user/ticket planning estimates and separately define uptime, maintenance, backup, RPO, and RTO. | UNRESOLVED | 1,000 users and ticket volumes are provisional; availability/recovery targets are approved; role/staffing breakdown remains open. Approval date not recorded. |

### R06 — Staffing, coverage, organizational registers, and communications

| ID | # | Question | Why it matters | Recommended approach | Status | Project Owner decision / date |
|---|---:|---|---|---|---|---|
| R06-Q01 | 1 | What staffing levels and Supervisor coverage are needed by team? | Workload and oversight depend on staffing capacity. | Require at least one Supervisor per team; confirm actual counts with the company. | UNRESOLVED | Staffing principles approved; headcounts and Supervisor counts remain unknown. Approval date not recorded. |
| R06-Q02 | 2 | What support coverage applies outside business hours? | 24/7 application availability does not itself provide staffed support. | Use team-specific business-hour and on-call coverage for critical services/incidents. | APPROVED | The five-team coverage and critical on-call model approved. Approval date not recorded. |
| R06-Q03 | 3 | How are departments, service ownership, and responsible teams maintained? | Enables approvals, routing, sharing, and accountability. | Maintain centralized registers with named department/service owners and controlled changes. | APPROVED | Department and service register responsibilities/configuration/audit approved; actual entries remain open. Approval date not recorded. |
| R06-Q04 | 4 | How should requesters classify services, categories, and subcategories? | Supports routing and consistent reporting. | Use a concise configurable service-dependent catalog, not hardcoded values. | APPROVED | Catalog management, approvals, mapping, audit, and history requirements approved; actual entries remain open. Approval date not recorded. |
| R06-Q05 | 5 | How should planned maintenance and unexpected outages be communicated? | Users need actionable notice even when the app is unavailable. | Notify in advance by email/in-app; use external fallback if necessary; audit communications. | APPROVED | 48-hour notice, content, channels, outage updates/recovery, owners, and audit approved. Approval date not recorded. |

### R07 — SLA targets, priority matrix, criticality, and audit access

| ID | # | Question | Why it matters | Recommended approach | Status | Project Owner decision / date |
|---|---:|---|---|---|---|---|
| R07-Q01 | 1 | Should proposed response/resolution targets become policy? | Targets drive service performance commitments. | Approve configurable P1–P4 targets against coverage calendars. | APPROVED | P1 15m/4h; P2 30m/8h; P3 4 business hours/2 business days; P4 8 business hours/5 business days. Approval date not recorded. |
| R07-Q02 | 2 | How do impact and urgency map to priority? | Consistent urgency classification drives SLA and routing. | Use the approved 3×3 matrix and role-controlled changes. | APPROVED | Definitions, matrix, calculation and change authority approved. Approval date not recorded. |
| R07-Q03 | 3 | What occurs after an SLA breach? | Prevents stalled breached work. | Escalate on a configurable cadence by priority and audit events. | APPROVED | Post-breach cadence approved; later clarification governs P1 manager handling. Approval date not recorded. |
| R07-Q04 | 4 | What makes services/incidents critical, and who may designate them? | Criticality affects on-call and 24/7 SLAs. | Define criteria, authority, interim treatment, and audit. | APPROVED | Criteria/authority/interim treatment approved; register governance later clarified. Approval date not recorded. |
| R07-Q05 | 5 | What audit retention/access and export policy applies? | Protects evidence and limits audit-log changes. | Use authorized read-only Auditor/Admin access and company retention policy. | APPROVED | Auditor role, exports, access logging and policy-based retention approved; exact durations unresolved. Approval date not recorded. |

### R08 — P1 handling, impact ownership, rejection, register governance, retention ownership

| ID | # | Question | Why it matters | Recommended approach | Status | Project Owner decision / date |
|---|---:|---|---|---|---|---|
| R08-Q01 | 1 | After a P1 manager handling decision, do general two-hour escalations continue? | P1 and general cadence had different stop conditions. | Stop P1 15-minute reminders but continue general notifications to ticket terminal state. | APPROVED | P1-specific reminders stop; general cadence continues; manager can reactivate with reason. Approved 2026-11-28. |
| R08-Q02 | 2 | Who supplies and validates initial impact/urgency? | Priority calculation depends on reliable inputs. | Requester supplies values; Agent validates or determines when requester cannot; Supervisor resolves disagreement. | APPROVED | Requester/system/Agent/Supervisor/IT Manager responsibilities and audit approved. Approved 2026-11-28. |
| R08-Q03 | 3 | How are rejected requests revised and resubmitted? | Preserves decision history and ensures approvals are reconsidered. | Use REJECTED, require reasons/notifications/audit, link revision to original, and start a fresh approval cycle. | APPROVED | Type-specific approval roles and immutable history approved. Approved 2026-11-28. |
| R08-Q04 | 4 | How is the Critical Service Register maintained and reviewed? | Criticality drives SLA and on-call obligations. | IT Management and Service Owners assess entries; review every six months and after material changes. | APPROVED | Required fields, review triggers, approval and audit approved. Approved 2026-11-28. |
| R08-Q05 | 5 | Who determines and configures audit retention periods? | Prevents unauthorized retention decisions. | Compliance/Records identifies policies/periods; IT Management approves operations; admins configure approved values. | APPROVED | Responsibility model approved; five exact periods remain unresolved. Approved 2026-11-28. |

### R09 — Active pending questions

| ID | # | Question | Why it matters | Recommended approach | Status | Project Owner decision / date |
|---|---:|---|---|---|---|---|
| R09-Q01 | 1 | Which retention period applies to each of the five record categories? | Approved retention governance needs actual periods for audit compliance and evidence handling. | Compliance/Records Management should provide the policy and period separately for application audit logs, authentication/security events, ticket/approval histories, attachments/evidence, and exported audit reports. | UNRESOLVED | Awaiting Compliance/Records Management policy input; not counted as a Project Owner decision. — |
| R09-Q02 | 2 | Which actual services should IT Management enter in the Critical Service Register? | Critical designations determine 24/7 SLA coverage and on-call support. | Assess candidates with Service Owners against approved criteria; do not designate candidates automatically. | UNRESOLVED | IT Management/Service Owner register input outstanding; not counted as a Project Owner decision. — |
| R09-Q03 | 3 | What are the actual financial thresholds, restricted resources, and service approval configurations? | The approved conditional approval rules need concrete values and mappings. | Finance sets financial thresholds; IT Managers/Service Owners define service rules; configure only after business approval. | UNRESOLVED | Finance and service-owner configuration input outstanding; not counted as a Project Owner decision. — |
| R09-Q04 | 4 | Who is the designated on-call manager, and who maintains the roster? | SLA breach notifications need an accountable recipient and current coverage list. | IT Management should designate the role and roster owner; do not infer a person or schedule. | UNRESOLVED | IT Management roster input outstanding; not counted as a Project Owner decision. — |
| R09-Q05 | 5 | Do resubmitted Emergency Change Requests require both approvals in all cases, or can the approved emergency exception apply? | New resubmission approvals may interact with the existing Emergency Change procedure. | Preserve both approved rules until clarified; explicitly define when the approved emergency procedure exception applies to a resubmission. | PENDING | Awaiting Project Owner decision. — |

## Cross-check and use

- Approved decisions and requirement IDs: [requirements-register.md](requirements-register.md).
- Organizational dependencies and provisional assumptions: [open-items.md](open-items.md).
- The progress counts above are a traceable subset, not a complete historical count. When older question wording/status is clarified by source records, update this ledger and its counts without guessing.
