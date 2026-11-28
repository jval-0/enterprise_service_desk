# Enterprise Service Desk Requirements Discovery

> **Record location:** This root-level addendum is retained as the original Round 6 decision record. The consolidated, status-classified requirements now live in [docs/requirements/requirements-register.md](docs/requirements/requirements-register.md), with the discovery history in [docs/requirements/requirements-discovery.md](docs/requirements/requirements-discovery.md) and open dependencies in [docs/requirements/open-items.md](docs/requirements/open-items.md). This addendum is not the complete requirements history.

## Decision register addendum

This discovery record captures the five newly approved decisions and their reconciliation notes. It is a business requirements discovery record, not a PRD, SRS, architecture, schema, API specification, or implementation plan. It supplements the previously approved decisions in the project discovery conversation; it does not replace or amend them.

## Newly approved decisions

### 1. SLA response and resolution targets — Approved

| Priority | Response target | Resolution target |
|---|---:|---:|
| P1 Critical | 15 minutes | 4 hours |
| P2 High | 30 minutes | 8 hours |
| P3 Medium | 4 business hours | 2 business days |
| P4 Low | 8 business hours | 5 business days |

Targets are configurable. Standard services use the approved business calendar (Monday–Friday, 08:00–17:00, Africa/Lagos, Nigerian public holidays). Critical services may use 24/7 SLA coverage. This does not change the separate 24/7 availability requirement for the Service Desk application.

### 2. Impact, urgency, and priority — Approved

| Impact / Urgency | Low | Medium | High |
|---|---|---|---|
| Low | P4 | P4 | P3 |
| Medium | P4 | P3 | P2 |
| High | P3 | P2 | P1 |

- **High impact:** Multiple departments, critical business services, or a significant number of employees are affected.
- **Medium impact:** A department, team, or several employees are affected.
- **Low impact:** One employee or a non-critical function is affected.
- **High urgency:** Immediate action is needed to prevent serious disruption, security risk, or significant service impact.
- **Medium urgency:** Timely attention is needed, but a workaround or limited delay is acceptable.
- **Low urgency:** Normal support scheduling is sufficient.

The system calculates initial priority from impact and urgency. Agents may recommend a priority change; Supervisors approve changes within their teams; IT Managers may override across teams. Record old and new priority, reason, actor, and timestamp.

### 3. SLA escalation, including after breach — Approved

- At 75% consumed: notify the assigned Agent.
- At 90% consumed: notify the assigned Agent and Supervisor.
- At 100% consumed/breach: notify the assigned Agent, Supervisor, and IT Manager.
- 30 minutes after breach: notify the Supervisor and IT Manager again.
- 1 hour after breach: notify the IT Manager and designated on-call manager.
- Every 2 hours thereafter: notify the IT Manager and designated on-call manager until the ticket is Resolved, Closed, or Cancelled.
- P1 Critical tickets: escalate every 15 minutes after breach until resolved or an authorized manager records an escalation-handling decision.
- Intervals are configurable by priority. Escalation does not automatically change priority or assignment. All escalation events are audited.

### 4. Critical service and incident designation — Approved

Critical-service criteria include essential business operations or processes; significant impact across departments or employees; core banking, financial processing, production systems, or critical infrastructure; serious security, regulatory, financial, or data-integrity risk; or formal company designation.

Critical incident/outage criteria include a critical service being unavailable or severely degraded; disruption to a major business operation; a serious security incident threatening company systems or sensitive data; or a production failure with significant financial, operational, or data-integrity consequences.

IT Management approves and maintains the critical-service register. An IT Manager, Supervisor, or authorized on-call person may declare an incident Critical. Agents may recommend Critical classification and must immediately escalate suspected critical incidents. Potentially critical incidents are treated as Critical until assessed by an authorized operational role. Critical classification and priority changes require a reason and audit record. IT Management may review or downgrade a Critical classification with justification and audit logging.

### 5. Audit retention and access — Approved, with retention dependency open

- **Auditor:** Read-only access to authorized audit history; may export approved evidence in CSV and PDF; may not modify tickets, approve requests, change configurations, or delete audit records.
- **System Administrator:** Read-only access to audit logs; may not modify or delete audit records.
- **Other users:** No audit-log access unless separately authorized.
- IT Management and the relevant Compliance/Records owner authorize Auditor role assignments. System Administrators assign the role only after authorization.
- Audit-log access and exports are themselves recorded, including actor, timestamp, and export details.
- Retention follows company-approved records-retention and compliance policy. No duration is invented or hardcoded. The exact policy and retention period remain unresolved pending confirmation by the responsible company owner.

## Reconciliation with previously approved requirements

These decisions preserve the earlier ticket SLA calendar, pause rules, response-SLA definition, notification channels, ticket lifecycle, roles, access controls, audit coverage, support coverage, critical-service 24/7 SLA option, and application availability target. They add detail to priority calculation, breach escalation, critical classification, and auditor access without changing those earlier decisions.

## Dependencies and unresolved details

1. The responsible company owner must identify the applicable records-retention/compliance policy and exact retention period.
2. The designated on-call manager role/roster and contact responsibility must be established for breach escalation.
3. The business must determine who supplies or validates initial impact and urgency values for a ticket; the matrix and priority-change authority are approved, but initial impact/urgency attribution is not specified here.
4. The critical-service register must be populated and maintained by IT Management. Actual service designations are not supplied in this decision set.
5. The relationship between a P1 escalation-handling decision and the general two-hour post-breach notifications is not explicit. The P1-specific 15-minute escalation ends on that decision; the general cadence otherwise continues until a terminal ticket state, unless clarified.

## Contradictions and risks identified

- No direct contradiction with prior approved requirements was identified.
- “Critical” service/incident designation and P1 priority are related but distinct concepts in the approved rules. Their operational use should remain distinguishable; a Critical designation does not by itself replace the impact/urgency priority matrix.
- The P1-specific escalation stop condition differs from the general post-breach stop condition. Requirements clarification is needed to determine whether the general cadence continues after a manager records a P1 handling decision.
- The approved 15-minute RPO and four-hour RTO remain business targets, not demonstrated outcomes; recovery capability must be implemented and tested before claiming achievement.

## Status of related planning assumptions

Previously recorded planning assumptions remain provisional and unchanged: approximately 1,000 total users; five initial support teams; 30–50 average daily tickets and 100–150 peak daily tickets. Exact staffing, role counts, and company-specific service/department data remain open. Previously approved uptime and backup/recovery requirements remain in force.
