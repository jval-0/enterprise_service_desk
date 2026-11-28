# Enterprise Service Desk — Project Instructions

## Project phase and scope

- The project is in business requirements discovery until the Project Owner explicitly approves the consolidated requirements and authorizes the next phase.
- Do not begin implementation, generate application code, database schemas, APIs, or technical architecture, or produce the PRD/SRS unless separately authorized by the Project Owner.
- Do not treat approval of a business requirement as authorization to implement it.
- Do not invent business rules, policies, company data, or approvals. Silence is not approval.

## Permanent decision-documentation policy

**Adopted 2026-11-28 (Africa/Lagos) by the Project Owner, Justin.**

Whenever the Project Owner explicitly approves a requirement, business decision, recommendation, workflow, policy, or architectural decision:

1. Record it immediately in the appropriate project document; do not wait until the end of a discovery round or leave it only in a conversation.
2. Update the authoritative register and, when relevant, the discovery history and open-items register.
3. Resolve or update affected open items, dependencies, and cross-references.
4. Preserve superseded decisions in the decision history; update the authoritative record without silently erasing the prior decision.
5. Confirm the changed files and provide a concise summary before proceeding to the next discovery question.

Use these document locations and avoid unnecessary duplicates:

| Decision category | Authoritative location |
|---|---|
| Business requirements and scope | `docs/requirements/requirements-register.md` |
| Discovery questions and decision history | `docs/requirements/requirements-discovery.md` |
| Unresolved decisions and dependencies | `docs/requirements/open-items.md` |
| System architecture | `docs/architecture/` |
| Database | `docs/database/` |
| API specifications | `docs/api/` |
| Security and access control | `docs/security/` |
| UI/UX | `docs/ui-ux/` |
| Deployment | `docs/deployment/` |
| Testing | `docs/testing/` |
| Implementation planning | `docs/implementation-plan/` |

Every documented decision or requirement must include, where applicable:

- A unique requirement or decision ID.
- A concise title and the approved details.
- One status: `APPROVED`, `PROVISIONAL`, `UNRESOLVED`, or `DEFERRED`.
- Approval date and approval source (`Project Owner — Justin`) for approved items.
- Related requirements/decisions, dependencies, and implementation considerations when applicable.

Only explicit Project Owner approval permits `APPROVED`. Do not promote proposals, assumptions, or unresolved items. Record approval dates in the project timezone (Africa/Lagos); do not invent historical dates when the source does not establish one. If a relevant document does not exist, create it in the appropriate directory. Keep records readable and cross-linked.

## Requirements discovery practices

- Preserve all previously approved requirements when updating records.
- Keep provisional estimates, unresolved decisions, and deferred scope visibly distinct from approved requirements.
- Identify contradictions and dependencies; do not resolve them by silently changing a rule.
- Ask a manageable number of high-priority questions per discovery round and do not repeat questions already answered or approved.
- Do not generate the PRD/SRS until discovery is sufficiently complete and the Project Owner approves the consolidated requirements.

## Permanent accuracy, evidence, and discovery-tracking rules

**Adopted 2026-11-28 (Africa/Lagos) by the Project Owner.**

### Accuracy and evidence

- Prioritize factual accuracy over speed. Never invent requirements, approvals, company policy, technical decisions, system behavior, or project progress.
- Never present assumptions as confirmed facts or mark a requirement `APPROVED` without explicit Project Owner approval.
- State when information is unavailable; identify uncertainty and ask rather than guess.
- Do not claim that files were created, changed, inspected, or verified unless the operation actually succeeded. Do not fabricate command output, test results, Git status, implementation progress, or validation.
- Before making project claims, inspect relevant files and use their contents/command output as evidence. Verify document edits and report errors or incomplete operations honestly.
- Distinguish verified facts, approved decisions, recommendations, provisional assumptions, and unresolved questions. When a requirement cannot be verified from project records or discovery history, classify it as `UNRESOLVED` and identify the missing evidence.

### Central discovery progress and question tracking

- Maintain [`docs/requirements/discovery-progress.md`](docs/requirements/discovery-progress.md) as the central discovery progress record.
- Track the total questions raised, approved, rejected, deferred, pending Project Owner decision, unresolved organizational dependencies, current round, current question number, next pending question, and update date.
- Do not count an organizational dependency as a pending discovery question unless it requires a separate Project Owner decision.
- Every new discovery question must have a unique ID, round, question number, wording, rationale, recommended approach, status (`APPROVED`, `REJECTED`, `DEFERRED`, `PENDING`, or `UNRESOLVED`), Project Owner decision when available, and approval/resolution date.
- Never repeat an approved question unless a new requirement creates a genuine need to revisit it.
- Report actual counts at the end of each discovery update. If historical records are incomplete, state that the total is not yet verifiable, explain why, and separately report any countable set without presenting it as the complete total.

### Requirements quality control

- Before another discovery round, check contradictions, missing business rules, requirement dependencies, and whether an item needs Project Owner approval or confirmation from another company stakeholder.
- Preserve changed-decision history. Do not silently overwrite approved decisions.
- Do not generate the PRD/SRS until discovery is sufficiently complete and the Project Owner explicitly authorizes it.
