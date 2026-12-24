# Business requirements

Status: extracted from [PRD](../product/PRD.md) v2.1; proposals require owner review.

## Problem, vision and users

People need a clear view of monthly money, progress toward goals, and understandable comparisons. BudgetBuddy brings those views together while leaving financial decisions and control of money with the user. Initial users are Gautham and Sudheer, with separate accounts and private records; the primary market is India. Shared household finances are a possible future extension, not committed scope (PRD §§1–4).

| ID | Business outcome | Source | Evidence of success |
| --- | --- | --- | --- |
| BR-001 | Understand where monthly money went | §§1–2 | Selected-month totals and categories reconcile to known records |
| BR-002 | Understand budget and savings-goal progress | §2 | Budget remaining and goal plan match deterministic examples |
| BR-003 | Compare choices with visible inputs and assumptions | §§2,5 | Offers and loans expose terms, costs and uncertainty |
| BR-004 | Maintain private individual records across supported devices | §§2–3 | Signed-in users see only their records |
| BR-005 | Keep users in control of changes, sharing and financial decisions | §4 | Import confirmation and AI consent are verifiable |
| BR-006 | Deliver and review useful increments while learning AI SDLC | §§4,12 | Each phase has reviewed scope, focused checks and a handoff |
| BR-007 | Keep the product useful without AI | §§5,9 | Core calculations work when model access is disabled or fails |

No adoption, revenue, latency or accuracy percentage targets are specified. Do not invent targets; see [open questions](../decisions/open-questions.md).

## Boundaries and dependencies

Phase 1 is a local fictional-data prototype. Phase 2 introduces secure manual records; Phase 3 introduces browser-only file processing. Later phases depend on reliable records and calculations. Live bank connections, credential collection, money movement, loan applications and autonomous financial changes are outside committed scope. Source-backed comparisons depend on available, sufficiently fresh terms. See the [roadmap](../product/roadmap.md) for per-phase boundaries and [functional register](functional-requirements.md) for coverage.

PRD assumptions: INR, Indian calendar months and Asia/Kolkata defaults; manual entry precedes imports; users confirm imports; no initial live bank connectivity. These are PRD assumptions, not independently validated market findings.
