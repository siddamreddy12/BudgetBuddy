# Open questions and requirement gaps

All items are open, with proposed reviewers Gautham and Sudheer. No answer is inferred from silence. Sources: PRD §§5–6,8,13–14 unless stated otherwise. Resolve only the relevant phase's blockers before that phase; later research need not expand Phase 1.

| ID | Gap or conflict / question | Proposed treatment pending review | Resolve before |
| --- | --- | --- | --- |
| OQ-001 | PRD Phase 0 readiness includes agreement on Phase 2 acceptance criteria; this request permits detailed requirements only for Phase 1. What level of Phase 2 agreement satisfies handoff? | Review broad Phase 2 gate in roadmap now; authorize detailed Phase 2 specification separately. Do not claim owner agreement yet. | Phase 0 sign-off |
| OQ-002 | Phase 7 mentions confirmation for changes, while §9 requires read-only tools and direct user changes. Are future write tools intended? | Keep current roadmap tools read-only; any future write scope needs a PRD decision. | Phase 0 boundary review; certainly before agents |
| OQ-003 | Which sample months/default and empty-state display should Phase 1 use? | Review P-P1-001–003 and fixture months; default fixture month differs from a real-time current-month default. | Phase 1 implementation |
| OQ-004 | How are cross-month/unlinked refunds, unknown categories, transaction status changes and credit-card liability payments represented? | Use known-category fictional cases in Phase 1; confirm definitions before real records. | Phase 2 detailed design |
| OQ-005 | What are amount sign conventions, maximum values, derived-value rounding, goal date boundaries, already-funded goals and budget rollover behavior? | No silent rounding or invented rollover; review input and calculation rules. | Phase 2; loan conventions again in Phase 6 |
| OQ-006 | Which browsers/viewports and accessibility standard are supported? | Propose keyboard-operable controls and readable text equivalents; select a test matrix. | Phase 1 acceptance review |
| OQ-007 | How are initial accounts provisioned, authenticated and recovered? MFA or passkeys? | Evaluate identity approaches with Spring Security; preserve MFA/passkey requirement before personal use. | Phase 2 design |
| OQ-008 | Which cloud provider, region, operating budget and deployment approach? Docker required or optional? | Keep Phase 1 local; review private-use staging/release plan separately. | Phase 2 deployment |
| OQ-009 | What availability/latency targets, telemetry retention, backup schedule, restore time and loss tolerance apply? | Set measurable targets and safe alerts before production; do not invent service levels. | Phase 2 release |
| OQ-010 | Which exact XLSX/CSV layout, encoding/date conventions, file/row limits and duplicate/retry/partial-batch behavior? | One verified layout; explicit duplicate review and safe retries remain mandatory. | Phase 3 design |
| OQ-011 | What are export format, record/account deletion semantics, retention, candidate lifetime and backup expiry? | Define before real-data use; include derived records and future retrieval data where applicable. | Phase 2 release; extend in Phase 3 |
| OQ-012 | Which external summary fields/flows, provider settings, regions, retention and consent lifetime are allowed? How does withdrawal work? | Exact summary preview; no sharing until configured and consented; review provider terms. | Phase 4 enablement |
| OQ-013 | Which Indian offer/card/mobile-plan sources are accessible, permitted and fresh enough? What is equivalent-product matching? | Manual terms or small verified sources first; unverified result when evidence is lacking. | Phase 5 design |
| OQ-014 | Which loan rates/fees/pre-closure sources and calculation conventions (frequency, rate basis, zero rate, rounding) are supported? | User-provided terms labeled clearly; known deterministic examples before release. | Phase 6 design |
| OQ-015 | Which AI evaluation thresholds, model budget, step/time limits and tool catalog are acceptable? | Review evidence before enabling each model feature; no arbitrary score target. | Phase 4; expand Phases 5–7 |
| OQ-016 | What marks a month incomplete, and what counts as the previous recorded month? | Clarify before Phase 2 comparisons; not part of Phase 1 switching. | Phase 2 design |
| OQ-017 | How are categories/payment methods maintained, and which multiple-goal/budget behaviors are needed? | Specify only when Phase 2 is authorized; do not assume custom taxonomies or goal allocation. | Phase 2 design |
| OQ-018 | Are measurable product-success targets needed beyond PRD qualitative outcomes? | Use known-example correctness and owner feedback initially; no invented commercial KPI. | Owner roadmap review |

## Additional scope tensions resolved by trace, not new requirements

The product summary's “first useful release” includes secure manual records, budgets and goals; the explicitly numbered Phase 1 is only a fictional prototype. The first useful private release is therefore Phase 2, not an expanded Phase 1. The signed-in full-product journey and cloud architecture do not mandate login or cloud deployment in Phase 1. The PRD's monorepo suggestion becomes a Phase 1 requirement in its explicit phase list. These interpretations should be checked during owner review.
