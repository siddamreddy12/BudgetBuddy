# AI engineering strategy

## AI used to build the product

Development assistance is available throughout the roadmap; it is distinct from sending user financial information to a product model. PRD §12 names Codex for implementation/explanations and Antigravity for interface exploration and a separate review pass, with one editor and another reviewer. This documentation pass does not claim that an independent reviewer has approved it.

For each feature: review requirements and acceptance criteria; agree screen/data/API behavior at the appropriate phase; supply relevant repository context; prepare commands, safe fixtures and allowed tools; run focused tests/evaluations; review safety and security. Phase 0 creates the context and requirements. Executable harness commands will be documented only after tools exist in Phase 1. Do not invent runnable commands now. Read [AGENTS.md](../../AGENTS.md) before future changes.

## AI integrated into the product

| Phase | Learning and implementation proposal | Traditional programming owns | AI can help with | Dependencies to research |
| --- | --- | --- | --- | --- |
| 1–3 | Build reliable deterministic foundations first | Dashboard, records, auth, exact arithmetic, file parsing, validation, duplicate workflow | No runtime AI required | Local stack, identity and verified statement format |
| 4 | Prompt engineering, OpenAI adapter, structured outputs and personalized spending explanations | Recurrence evidence, scenario amounts, flexible-spending/goal-shortfall calculations, consent | Explain supplied periods/amounts and summarize uncertainty | Model/API choice, structured-output support, cost, provider data settings |
| 5 | Small RAG pilot over dated benefit documents; embeddings, retrieval, tool calling and bounded read-only agent workflows | Equivalent-item matching constraints, checkout/reward arithmetic, eligibility, freshness checks | Retrieve and summarize relevant terms with citations; orchestrate approved reads | Source access/permissions, freshness, coverage, embedding/retrieval choices, offer lookup |
| 6 | Deterministic loan engine with optional AI explanation | EMI, interest, repayment, pre-closure calculations and assumptions | Explain already-calculated differences | Formula/input conventions and reliable lender terms |
| 7 | Conversational assistant with approved read-only tools and evaluation harness | Ownership, tool authorization, totals, settings, consent, fallback | Interpret questions, request clarification, explain grounded results | Approved tool catalog, evaluation thresholds, cost/latency limits |

Phase 6 explanations are a task-requested proposal consistent with the PRD's optional-AI principle; they are not a new dependency for loan calculations. Structured outputs, embeddings and bounded orchestration are learning/design proposals, not selected libraries or providers beyond the PRD's proposed OpenAI integration.

Start with a direct explanation request before introducing RAG or agents. Retrieval is useful when an explanation needs a dated source document; it does not make a source current or trustworthy. Manual terms remain the Phase 5 starting point. Do not promise live offers or current lender coverage before research resolves [OQ-013/OQ-014](../decisions/open-questions.md).

[Guardrails](ai-guardrails.md) define constraints; [data flow](../architecture/data-flow.md) shows consent boundaries; [testing](../testing/testing-strategy.md) defines evaluation cases.
