# Decision log

Date: 2026-12-24. “Baseline” means explicitly prescribed by the PRD or current task, not newly approved by this documentation author. “Proposed” means awaiting Gautham and Sudheer's review. No owner sign-off has occurred in this pass.

| ID | Status | Decision / proposal | Basis and consequence |
| --- | --- | --- | --- |
| DEC-001 | Baseline | Preserve PRD as primary product source; Phase 0 documentation only | Task; no application, dependencies, schema or infrastructure changes |
| DEC-002 | Baseline | Keep Phases 0–7 numbering; detail only Phase 1 | Task and PRD §5; future requirements stay high-level |
| DEC-003 | Baseline | Local fictional Phase 1; no public finance service | PRD Phase 1 and §14; no real-data deployment |
| DEC-004 | Baseline | Deterministic money calculations, private records, device-local statement files and optional AI | PRD §§4,6,8–9; canonical controls in linked registers |
| DEC-005 | Proposed | Two applications, one modular backend; no Phase 1 persistence dependency | P-ARCH-001–002; keeps the learning slice small |
| DEC-006 | Proposed | Add PostgreSQL/Spring Security in Phase 2, browser parser in Phase 3, server AI adapter in Phase 4 | P-ARCH-003–005; defer framework details and deployment choices |
| DEC-007 | Proposed | Docker optional initially; controlled cloud staging/release and filtered monitoring later | Deployment proposal; OQ-008/OQ-009 |
| DEC-008 | Proposed | Fixed fixture default, coherent latest-month responses and explicit empty/zero distinction | P-P1-001–003; OQ-003 |
| DEC-009 | Proposed | Read-only agents throughout committed roadmap | Resolves ambiguity conservatively; OQ-002 still requires owner decision |
| DEC-010 | Proposed | Phase 0 package complete for review; owner gate remains open | Detailed Phase 2 criteria deferred under task scope; OQ-001 |
| DEC-011 | Proposed | Adopt P-RULE interpretations only after review | Known-category fixtures do not settle future refund/sign/rounding policy |

To approve or revise: record owner names, date, rationale, affected requirement IDs and changed documents. Preserve stable IDs; mark superseded decisions rather than silently replacing history. See [questions](open-questions.md), [architecture](../architecture/high-level-design.md) and [Phase 1](../requirements/phase-1-dashboard.md).
