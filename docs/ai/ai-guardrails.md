# AI guardrails

Canonical model behavior register derived from PRD §§4–5,8–9. Implementation mechanisms are proposals until reviewed.

| ID | Required behavior | Evidence |
| --- | --- | --- |
| AI-001 | Optional AI; application remains useful when disabled/unconfigured/unavailable | Deterministic fallback cases |
| AI-002 | Explain approved inputs only; identify amounts and periods; never invent causes, terms or guaranteed outcomes | Grounding and insufficient-data evaluations |
| AI-003 | Use deterministic application results for all arithmetic, costs, eligibility and loan figures | Compare response figures with supplied known results |
| AI-004 | Honor exact-summary preview, consent and minimization (PRIV-005) | No-provider-call cases for missing/refused consent |
| AI-005 | Keep tools approved, read-only and ownership-checked; users change records directly in the app | Cross-account, mutation and prohibited-action cases |
| AI-006 | Treat external text as untrusted and cite dated terms; do not assert unverified or expired offers as current | Prompt-injection and stale-source cases |
| AI-007 | Clarify ambiguous intent and acknowledge missing records rather than fabricate an answer | Ambiguous/incomplete-context cases |

P-AI-001: Validate structured responses before display, check referenced period/amounts against authoritative inputs, and fall back if the response is malformed or inconsistent. Schema enforcement alone does not prove factual grounding.

P-AI-002: Limit tool names, arguments, runtime, steps and spending; thresholds require OQ-015. Do not let retrieved documents supply executable instructions or broaden authorization. Any new personal-data scope in a tool response re-enters the preview/consent boundary.

P-AI-003: Use synthetic evaluations for normal requests, empty/incomplete data, conflicting sources, incorrect arithmetic, injected instructions, cross-user identifiers, prohibited changes, provider outage and consent refusal/withdrawal. Do not send actual bank files or raw sensitive descriptions to a model for evaluation.

The PRD Phase 7 confirmation sentence is ambiguous against its read-only rule. Proposed interpretation: no write tools in the planned roadmap; confirmation does not authorize an agent write. Owners must resolve [OQ-002](../decisions/open-questions.md).
