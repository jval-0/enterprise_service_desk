# Enterprise Service Desk — Requirements Discovery

## Purpose and status convention

This document records discovery history, decisions, and unanswered questions. The consolidated requirement statements are in [requirements-register.md](requirements-register.md); current open decisions and organizational dependencies are in [open-items.md](open-items.md); question IDs, statuses, and progress counts are in [discovery-progress.md](discovery-progress.md). This is not the PRD/SRS and contains no architecture or implementation design.

Every item is classified as `APPROVED`, `PROVISIONAL`, `UNRESOLVED`, or `DEFERRED`. Approved requirements are not changed by this record. Provisional estimates and unresolved details are not promoted to approved.

## Discovery history and decision register

| Round | Questions/topics explored | Recorded result |
|---|---|---|
| Initial discovery | Objectives, organization, roles, ticket types/lifecycle, teams/assignment, SLAs, approvals, notifications, knowledge, reporting, attachments, audit/compliance, integrations, security, usage/availability, MVP | **APPROVED** decisions were subsequently identified for one-company internal scope, user groups, five ticket types, support routing, permissions, authentication/notifications and defined workflows. Initial success metrics were labelled initial targets and remain **PROVISIONAL** pending measurement/owner confirmation. Full status and detail appear in the register. |
| Round 1 | Approval conditions, ticket visibility, reopening, SLA calendar/pause, routing fallback | **APPROVED:** conditional Service Request approvals; ordered Access approvals; Normal Change approvals and Emergency/Standard categories; visibility by role; reopening/closure rules; business calendar and pause behavior; routing fallback and tie handling. |
| Round 2 | Approval thresholds, access/security approval conditions, change classification, routing fallback, resolution evidence/closure | **APPROVED:** threshold/restricted-resource/policy approval model; IT/Security access criteria and rejection handling; Change classes and emergency review; routing precedence/fallback; type-specific resolution evidence and seven-day auto-close after requester notification. |
| Round 3 | Official Supervisor role, response-SLA definition, escalation thresholds, audit history/export, MVP dashboards | **APPROVED:** Supervisor is official (Support Team Leader removed); meaningful requester-facing response definition; 75/90/100% escalations; audit event/export rules; seven MVP reports/dashboards and audiences/filters. Satisfaction surveys and predictive analytics **DEFERRED**. |
| Round 4 | MVP scope, authentication/email integration, attachments, knowledge base, capacity/availability/recovery | **APPROVED:** all five ticket types in MVP; email/password plus email OTP and Google email service; secure attachments for all types; Knowledge Base **DEFERRED**. **PROVISIONAL:** 1,000 users, later clarified as total across all roles; 30–50 average and 100–150 peak daily tickets. **APPROVED:** 99.5% monthly availability, 24/7 access, backup/recovery targets. |
| Round 5 | Staff principles, support coverage, department/service ownership, service catalog, maintenance/outage communications | **APPROVED:** minimum one Supervisor per team and role responsibilities; coverage/on-call model; centralized department/service registers; configurable service/category catalog; 48-hour maintenance notice and outage communications/audit. **PROVISIONAL:** five-team structure subject to validation. Staffing numbers and company-specific data remain open. |
| Round 6 | SLA targets, impact/urgency matrix, post-breach escalation, critical-service/incident rules, audit retention/access | **APPROVED:** P1–P4 target table; impact/urgency matrix and priority-change authority; post-breach cadence; critical criteria/designation authority; Auditor permissions and audit access logging. Exact retention policy/duration remains **UNRESOLVED**. |
| Round 7 | P1 post-management escalation; impact/urgency ownership; rejection/resubmission; critical-service register governance; audit-retention responsibility | **APPROVED:** general two-hour notifications continue after P1-specific reminders stop; initial impact/urgency responsibilities and change traceability; REJECTED handling, notifications, immutable history and fresh type-specific approvals; register fields and six-month/event-triggered review; retention responsibility model. Five category-specific retention periods remain **UNRESOLVED**. |

### Round 6 approval traceability

| Decision ID | Approved decision | Related register entries | Approval source | Approval date |
|---|---|---|---|---|
| DEC-SLA-TARGETS | P1–P4 response/resolution targets and configurable calendar application | SLA-01, SLA-02, SLA-05 | Project Owner (Justin) | Not stated in available approval record |
| DEC-IMPACT-URGENCY | Impact/urgency definitions and matrix; priority calculation and change authority | PRI-01–PRI-05 | Project Owner (Justin) | Not stated in available approval record |
| DEC-SLA-ESCALATION | Threshold and post-breach escalation notifications/cadence | SLA-06–SLA-08 | Project Owner (Justin) | Not stated in available approval record |
| DEC-CRITICAL-CLASSIFICATION | Critical service/incident criteria, authority, interim handling, review and audit | CRIT-01–CRIT-04 | Project Owner (Justin) | Not stated in available approval record |
| DEC-AUDIT-ACCESS | Auditor/System Administrator access and audit export controls; policy-based retention | AUTHZ-09, AUTHZ-10, AUD-01–AUD-05 | Project Owner (Justin) | Not stated in available approval record |

The explicit owner approval is preserved as the source. The approval date was not present in the available approval record and is not inferred. Audit retention duration remains unresolved; see [open-items.md](open-items.md#unresolved-decisions-and-dependencies), OI-01.

### Round 7 approval traceability

| Decision ID | Approved decision | Related register entries | Approval source | Approval date |
|---|---|---|---|---|
| DEC-P1-HANDLING | Stop P1-specific reminders after manager decision, continue general two-hour notices, record decision, permit reasoned reactivation | SLA-07, SLA-09 | Project Owner | 2026-11-28 (Africa/Lagos) |
| DEC-IMPACT-OWNERSHIP | Requester input; system priority calculation; Agent validation; Supervisor dispute/change authority; IT Manager cross-team override; audit all changed values | PRI-01, PRI-04, PRI-05 | Project Owner | 2026-11-28 (Africa/Lagos) |
| DEC-REJECT-RESUBMIT | REJECTED state, mandatory reason, email/in-app notice, audit, immutable original, linked revision and fresh type-specific approval cycle | TYPE-03, TYPE-06, APR-07, LIFE-05–LIFE-07 | Project Owner | 2026-11-28 (Africa/Lagos) |
| DEC-CRITICAL-REGISTER | Service Owner assessment with IT Management; specified register fields; six-month and event-triggered reviews; approve and audit changes | CRIT-01, CRIT-04, CRIT-05 | Project Owner | 2026-11-28 (Africa/Lagos) |
| DEC-AUDIT-RETENTION-OWNERSHIP | Compliance/Records identifies policies/periods; IT Management approves operational implementation; System Administrators configure; Auditors retain approved read-only access | AUD-02, AUD-05, AUD-06 | Project Owner | 2026-11-28 (Africa/Lagos) |

The five retention durations remain unresolved individually; see OI-01 in [open-items.md](open-items.md). The current-round decisions are cross-referenced in the register and open-items resolution history.

### Discovery decisions preserved

The detailed approved decisions are recorded by topic and identifier in [requirements-register.md](requirements-register.md). The following earlier proposals are explicitly not final policy: initial success metrics (OBJ/MET); the service catalog example; provisional user/ticket capacity estimates and team structure. Exact support staffing and company-specific organization/catalog data remain open. The earlier exploratory six-team list was superseded by the later five-team provisional structure; this is a change in provisional planning structure, not a change to an approved fixed staffing decision.

### Superseded or removed items

- `Support Team Leader` is removed from the role model. Use `Supervisor`.
- A prior suggestion to design for future multi-organization support was superseded by the project owner's confirmed internal, single-company scope. No multi-tenant requirement is in force.
- The earlier six-name exploratory support-team list is not the current planning baseline; use the five-team provisional structure in OPS-01 pending company validation.

## Questions answered during discovery

The following question areas have approved answers and should not be reopened absent a change request: company scope and groups; ticket types and lifecycle states; role visibility and backend authorization; approval types and change classes; reopening and closure; routing factors and fallback; SLA calendar, pause, targets, priority matrix and notification thresholds; critical-service criteria and authority; audit coverage/export/access; MVP reporting; Google email/OTP authentication; attachment controls; Knowledge Base deferral; application uptime, support coverage, maintenance/outage communications; backup and recovery objectives.

## Unresolved discovery questions

These remain open; detailed owners/dependencies are listed in [open-items.md](open-items.md).

1. Which company policy and retention period apply to each of the five records categories (OI-01)?
2. Which actual services and classifications should IT Management enter in the Critical Service Register (OI-04)?
3. What are the exact service-specific financial thresholds, restricted resources, and approval configurations (OI-05)?
4. Who is the designated on-call manager, and how is the role/roster maintained (OI-07)?
5. What are the actual Agent/Supervisor headcounts and department/service ownership records (OI-08/OI-09)?
6. What are the initial catalog entries and detailed ticket-event notification recipients/preferences (OI-10)?
7. What file types, size limits, attachment retention rules, and configuration owner are required (OI-11)?
8. Which alternative external channel is approved when both the platform and email are unavailable (OI-12)?
9. How do resubmitted Emergency Change Requests interact with the approved emergency approval exception (OI-14)?

## Source and completeness note

The workspace audit found only a root-level `requirements-discovery.md`, which contained the latest five-decision addendum, and no pre-existing files under `docs/requirements/`. The discovery conversation available for this task contains the earlier decisions summarized above. This consolidation uses that conversation as the historical source. No other historical requirements file was available to inspect; if an external or earlier record exists outside this workspace/conversation, it has not been verified and may contain additional decisions.
