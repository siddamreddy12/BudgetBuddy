# Testing and evaluation strategy

Status: Phase 0 verification plan. No application exists and no application tests were run. Proposed testing methods below become executable only after implementation authorization. All fixtures must be fictional.

| Layer / phase | Requirement trace | Evidence expected |
| --- | --- | --- |
| Documentation / Phase 0 | FR-P0-001, DEC-001–002 | All requested files, relative-link check, ID integrity, phase mapping review, PRD preservation |
| Financial units / Phase 1 | RULE-001–007, RULE-011; AC-P1-002–003,008–011,013,015 | Exact decimal, status/transfer/card exclusions, refund/category reconciliation, date boundaries and invalid-amount cases |
| API integration / Phase 1 | FR-P1-001–003; AC-P1-001–004,014 | Fictional monthly response matches authoritative example and selected period; no schema/endpoint invented at Phase 0 |
| UI / Phase 1 | FR-P1-003–006; AC-P1-004–009,012,014 | Loading, empty, failure/retry, success, late response race, chart fallback, layout and invalid response behavior |
| Ownership / Phase 2 | FR-P2-001–007; SEC-001–004,008–009 | Two users cannot read/change/export/delete each other's data; session/recovery tests; edits update totals; staging backup restoration and rollback |
| Budgets/goals / Phase 2 | RULE-008–009,012; FR-P2-004–005 | PRD bike examples, zero contribution, reviewed rounding and incomplete-month rules |
| Import / Phase 3 | FR-P3-001–004; PRIV-001–003; SEC-005–006 | Supported and malformed/oversized files, formulas/macros/links, identifier filtering, refunds/transfers, duplicate review, cancellation and retry safety; network capture proves no file upload |
| Recurrence / Phase 4 | FR-P4-001–004; RULE-013 | Expected versus posted separation, confirmation states, source transaction evidence, model-independent scenarios |
| Offers / Phase 5 | FR-P5-001–006; RULE-014 | Equivalent items, unknown usage, fees/caps/minimums/expiry, checkout versus rewards, dated citations, missing/unverified terms |
| Loans / Phase 6 | FR-P6-001–003; RULE-015 | Known formula examples after conventions agreed, zero-rate/boundary cases, lender/source labels, pre-closure fees |
| AI / Phases 4–7 | AI-001–007; PRIV-005; SEC-010 | Grounding, missing-data clarification, no invented causes, consent refusal, provider failure, structured-response rejection, injection, ownership and read-only behavior |

## AI evaluation method proposal

Maintain synthetic cases with approved inputs, authoritative calculated results, permitted sources and expected behaviors. Check figures/periods and tool authorization mechanically where possible; have owners review clarity, unsupported causal claims and missing-data handling. Include adversarial external text, expired sources, unknown benefits, ambiguous requests and model outages. Record model/configuration version and pass/fail evidence without raw sensitive prompts. Thresholds and blocking criteria require OQ-015; do not claim model readiness from a demonstration alone.

## Review and release gates

Phase 1 handoff requires owner-approved requirements, known-example reconciliation, focused tests and local run/test instructions. Before real data in Phase 2, require fictional staging evidence for isolation, recovery, backup restore, rollback, retention/deletion decisions and MFA/passkeys. Later phases repeat relevant gates and add their import/source/AI evidence. Testing ownership and dates are recorded by the owners when work is performed.

## Phase 0 completion checklist

- [x] Complete PRD and existing repository inspected before editing.
- [x] PRD preserved; requested documentation structure created without implementation.
- [x] Business outcomes, requirements, rules, quality/security/privacy and AI registers have stable IDs.
- [x] Phases 0–7 mapped with dependencies, boundaries and completion criteria.
- [x] Detailed Phase 1 stories, sketch, journey, data meanings, fixtures, states, edge cases and Given–When–Then criteria documented.
- [x] Seven requested diagram types included: context, components, journey, import, financial, AI and deployment.
- [x] Architecture choices and unsupported details labeled proposed or open.
- [x] Missing information, conflicts and owner decisions recorded.
- [x] Internal Markdown links, requirement definitions/references, required files and PRD checksum verified in this documentation pass.
- [x] Manual review checked phase mappings, canonical requirement ownership and source coverage; no independent owner review implied.
- [ ] Gautham and Sudheer review Phase 1 scope, definitions, proposed interactions and acceptance criteria.
- [ ] Owners resolve OQ-001 and confirm sufficient Phase 2 scope/acceptance agreement for PRD Phase 0 readiness.
- [ ] Owners review read-only boundary OQ-002 and relevant pre-Phase-1 questions OQ-003/OQ-006.
- [ ] Owners explicitly authorize Phase 1 implementation.

Documentation preparation is complete; product Phase 0 approval remains pending. No unchecked owner action is implied complete by this file.
