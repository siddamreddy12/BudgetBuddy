# BudgetBuddy agent instructions

BudgetBuddy is a private personal finance web application for two initial individual users, focused on India. Current product phase: **Phase 0 — Requirements and design; documentation prepared, owner review pending.** No applications exist yet.

## Read before work

Read [docs/product/PRD.md](docs/product/PRD.md) as the primary product source, [docs/README.md](docs/README.md) for navigation, and the relevant phase requirements, business rules, security/privacy requirements and decisions before changing a feature. Phase 1 is specified in [docs/requirements/phase-1-dashboard.md](docs/requirements/phase-1-dashboard.md). Resolve conflicts through [open questions](docs/decisions/open-questions.md); proposed decisions are not approvals.

## Scope and development principles

- Current authorization is documentation only. Do not generate application code, initialize applications, install dependencies, create schemas/infrastructure or implement product phases until owners authorize implementation.
- After authorization, work only on the requested phase. Phase 1 is local, fictional-data web/API learning; do not add authentication, persistence, imports, budgets, runtime AI or public deployment to it by default.
- Keep initial architecture simple; React/TypeScript and Spring Boot are proposed, with later PostgreSQL and optional server-side AI. Do not finalize contracts or low-level design prematurely.
- Follow the PRD AI SDLC loop: requirements, spec-driven design, context, harness, testing/evaluations, safety/security. Keep one editor responsible for a change and use a separate review pass when arranged; do not claim review that did not occur.

## Security and financial boundaries

- Use fictional financial data in development, staging, examples and tests. Never put real statements, identifiers, credentials or raw sensitive prompts in assistant context or logs.
- Original statement files remain on the device. Browser processing must not execute spreadsheet formulas, macros or links; send approved minimized records only.
- Backend identity and ownership checks protect every record operation and tool call. Keep secrets server-side/outside source; real-data use requires the documented security gates, including MFA/passkeys.
- Apply [business rules](docs/requirements/business-rules.md): exact decimal money, confirmed status, refund/transfer/card-payment handling, transaction-date periods and clearly labeled estimated surplus. Never use AI as the arithmetic source of truth.
- AI is optional, consented and minimized. Tools remain read-only under the proposed boundary pending OQ-002; do not treat confirmation as authorization to invent write tools.

## Verification and maintenance

Use [testing strategy](docs/testing/testing-strategy.md) and relevant acceptance IDs. Run focused checks appropriate to a change; record what actually ran and what remains unverified. Do not invent commands before a toolchain exists. Keep docs, decision status, requirements and acceptance criteria aligned; use stable IDs and relative links. Preserve existing work and the PRD unless explicitly asked to revise it. Owner approval and completion evidence must be recorded honestly before changing phase status.
