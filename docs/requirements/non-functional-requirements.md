# Non-functional requirements

Canonical quality requirements; security, privacy and AI constraints are owned by their [security](../security/security-requirements.md), [privacy](../security/privacy-requirements.md) and [guardrail](../ai/ai-guardrails.md) registers.

| ID | Requirement | Source | Verification / gate |
| --- | --- | --- | --- |
| NFR-001 | Responsive interface on common mobile and desktop browser sizes | PRD §11 | Phase 1 layout checks; supported matrix proposed in OQ-006 |
| NFR-002 | Clear loading, empty, error and success states; understandable form validation | §11 | Phase 1 state checks; form checks as forms arrive |
| NFR-003 | Decimal-safe deterministic financial calculations with automated unit tests | §§6,11 | Known examples and boundary cases each relevant phase |
| NFR-004 | API validation, authorization and isolation tests | §11 | Phase 1 sample validation; ownership in Phase 2 |
| NFR-005 | Import reliability covers formats, malformed input, refunds, transfers, duplicates and retries | §11 | Phase 3 test suite and network evidence |
| NFR-006 | Remain useful without AI, with grounded evaluations and failure fallback | §§9,11 | Phase 4 onward deterministic fallback and evaluations |
| NFR-007 | Comparisons show source, assumptions and freshness | §11 | Phases 5–6 review of verified/unverified examples |
| NFR-008 | Maintain local setup, test and deployment documentation | §11 | Local instructions in Phase 1; deployment instructions before deployment |
| NFR-009 | Controlled deployments and monitoring | §§10,14 | Staging/rollback checks before Phase 2 personal use |

Proposals, not PRD commitments: P-NFR-001 keyboard-operable month/retry controls and textual chart equivalents; P-NFR-002 machine-readable safe operational events and request correlation. Availability, performance budgets, accessibility standard, browser matrix and observability retention remain OQ-006/OQ-008/OQ-009. No unsupported service-level target is assumed.
