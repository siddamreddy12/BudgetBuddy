# BudgetBuddy documentation

Current state: Product Phase 0 documentation prepared for owner review; application development has not started. The [PRD](product/PRD.md) is the primary product source. Requirements extracted from it are distinguished from proposed refinements; conflicts are tracked rather than silently resolved.

## Reading order and document purposes

| Document | Purpose |
| --- | --- |
| [PRD](product/PRD.md) | Original full product vision and phase plan; preserved unchanged |
| [Roadmap](product/roadmap.md) | All eight phase objectives, value, scope, dependencies, deliverables, gates and AI role |
| [Business requirements](requirements/business-requirements.md) | Problem, users, outcomes and product boundaries |
| [Functional register](requirements/functional-requirements.md) | High-level capabilities and business traces outside detailed Phase 1 |
| [Quality requirements](requirements/non-functional-requirements.md) | Responsiveness, correctness, reliability, testability and operations |
| [Business rules](requirements/business-rules.md) | Canonical financial meanings and proposed interpretations |
| [Phase 1 dashboard](requirements/phase-1-dashboard.md) | Stories, detailed requirements, sketch, journey, sample data and acceptance criteria |
| [High-level design](architecture/high-level-design.md) | Proposed components, system context and deployment boundaries |
| [Data flow](architecture/data-flow.md) | Import, financial and future AI flows across trust boundaries |
| [Privacy requirements](security/privacy-requirements.md) | Minimization, local files, consent and retention/deletion gates |
| [Security requirements](security/security-requirements.md) | Identity, ownership, encryption, secrets, logging and recovery |
| [AI strategy](ai/ai-strategy.md) | Development assistance versus runtime AI and the learning roadmap |
| [AI guardrails](ai/ai-guardrails.md) | Grounding, read-only tools, consent and fallback expectations |
| [Open questions](decisions/open-questions.md) | Gaps/conflicts, proposed treatment and phase deadlines |
| [Decision log](decisions/decision-log.md) | Baseline versus proposed decisions and future approval history |
| [Testing strategy](testing/testing-strategy.md) | Requirement-linked checks and Phase 0 completion checklist |
| [Agent instructions](../AGENTS.md) | Rules and navigation for future coding agents |
| [Repository README](../README.md) | Project entry point and current work boundary |

## Traceability and maintenance

BR identifies business outcomes; FR-Pn identifies functional requirements by product phase; RULE identifies financial rules; NFR, PRIV, SEC and AI identify quality/safety requirements. US-P1 and AC-P1 identify Phase 1 stories and acceptance criteria. OQ and DEC identify questions and decisions. P- prefixes mark proposals, not approved requirements.

Each requirement is defined in one canonical register. Other documents reference IDs or summarize purpose rather than redefining requirements. PRD section references provide provenance without modifying its original text. Tests link back to requirements, and future implementation changes should name affected IDs. Phase numbering refers to product phases, not the six AI SDLC activities.

Start review with Phase 1, then decisions and the [completion checklist](testing/testing-strategy.md#phase-0-completion-checklist). Do not start coding until the owners review the package and authorize Phase 1.
