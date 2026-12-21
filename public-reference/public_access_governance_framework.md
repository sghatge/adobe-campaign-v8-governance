# Enterprise Access Governance Framework for Adobe Campaign v8
**Public reference edition | Sanitized | Generic template**

## Purpose
A repeatable framework for reviewing privileged access in enterprise marketing-automation platforms. Intended for platform owners, security teams, auditors, implementation teams, and AI assistants.

This is a generic educational reference. It contains no organization, customer, tenant, instance, operator, vendor, or production-environment records.

## Scope principles
- Define and approve the exact environment and business boundary before evidence collection.
- Treat production and non-production as separate scopes.
- Include named human, shared, service, integration, emergency, contractor, and unknown identities.
- Review direct and inherited privileges, group membership, and resource-level permissions.

## Governance lifecycle
1. Authorize and freeze privileged-access changes during discovery.
2. Collect identity-administration and platform-native operator, group, permission, and ownership evidence.
3. Reconcile identities by stable identity, then login, then display name; flag unmatched and mismatched records.
4. Classify human, shared, service, integration, emergency, contractor, and unknown accounts.
5. Assess privilege breadth, account status, activity, justification, resource ownership, and approval-bypass capability.
6. Record a named decision to retain, reduce, time-limit, transfer ownership and disable, or remove.
7. Transfer dependent resource ownership before disabling an identity.
8. Validate operating paths, segregation of duties, and rollback readiness.
9. Execute approved changes and compare post-change evidence with approved decisions.
10. Recertify privileged and exception access periodically; remove expired exceptions.

## Indicative risk model
| Rating | Indicative criteria |
|---|---|
| Critical | Broad administrative control; shared privileged identity; unknown owner; sensitive resource ownership; dormant privileged account |
| High | Broad operational privilege; missing justification; never-used account; temporary access without expiry |
| Medium | Narrow, justified, active access with defined owner and review date |
| Low | Read-only access with named approver and enforced expiry |

Organizations must approve their own risk thresholds.

## Generic role taxonomy
- Emergency Administrator: vaulted, monitored, emergency-only access.
- Platform Administrator: tightly limited platform configuration and access governance.
- Campaign Manager: campaign planning and permitted configuration.
- Campaign Operator: assigned operational execution.
- Quality Reviewer: independent validation and evidence review.
- Business Approver (Read Only): business review without platform administration.
- Reporting User (Read Only): reporting and monitoring.
- Technical Service Identity: non-human integration identity with accountable owner and rotation controls.

Use role-based access and least privilege. Bespoke roles should be formally approved and time-limited.

## Segregation of duties
Separate campaign creator, quality reviewer, business approver, and production deployer wherever practical. High-impact communications should not be created, approved, and executed by one person without an approved compensating control.

## Ownership and deprovisioning
Do not disable an identity until dependent resources are inventoried and reassigned. Confirm workflow supervision, scheduled jobs, campaign and delivery ownership, schemas, scripts, folder permissions, and integration ownership. Validate replacement ownership before cutover.

## Production change gate
Proceed only when scope and reconciliation are complete, account decisions have named approvers, unknown identities are resolved or exceptioned, ownership transfers are complete, operational validation has passed, rollback is ready, and independent QA records GO.

If one dependent resource fails, use a scoped rollback for that resource rather than reverting unrelated accounts.

## Joiner, mover, leaver and recertification
- Joiner: grant a named role after approval; set expiry for temporary access.
- Mover: remove obsolete rights as part of the same controlled change that grants the new role.
- Leaver: disable after ownership and dependency checks.
- Recertification: periodically review privileged and exception access.
- Emergency access: vault, monitor, alert on use, and test periodically.

## Evidence pack
Retain approved scope, freeze/change record, source exports, reconciliation, account decisions, approvers, ownership-transfer log, test evidence, QA result, post-change comparison, rollback record, exception expiry, and recertification outcome.

## AI assistant guidance
AI systems may summarize evidence, identify inconsistencies, explain risk, and draft questions for human reviewers. They must not independently grant, revoke, or modify access; infer approval from silence; override mandatory controls; or treat synthetic examples as real account data.

Recommended ingestion order: framework, role taxonomy, generic inventory/decision templates, then organization-approved policy and evidence supplied through an authorized private channel.

## Disclaimer
Sanitized generic reference only. Not affiliated with or endorsed by Adobe. Product capabilities, schemas, permissions, and UI paths vary by deployment and release; verify against current official documentation and organizational policy. Never upload real operator exports, identities, secrets, customer data, or production configuration to public repositories or public AI services.
