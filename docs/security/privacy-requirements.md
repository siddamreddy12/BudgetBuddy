# Privacy requirements

Canonical privacy register. Source: PRD §§3–5,8–9. Phase gates below indicate when evidence is needed, not permission to use real records earlier.

| ID | Requirement | Verification / phase |
| --- | --- | --- |
| PRIV-001 | Original bank files remain on the user's device; backend rejects raw uploads | Phase 3 network inspection plus backend negative checks |
| PRIV-002 | Browser maps approved fields only and removes account numbers, UPI IDs, phone numbers and unnecessary identifiers before any transmission | Phase 3 synthetic sensitive-field fixtures and captured requests |
| PRIV-003 | Backend validates minimized records only; collect no bank credentials, card numbers, CVVs or PINs | Phases 2–5 field validation and UI inspection |
| PRIV-004 | Keep bank files, sensitive descriptions, identifiers, credentials and raw prompts out of logs, analytics, test fixtures and coding-assistant prompts | All phases review of fixtures, telemetry and AI development context |
| PRIV-005 | Show exact limited AI summary and obtain consent for each enabled sharing flow; keep provider keys server-side | Phase 4 onward consent and network checks; details OQ-012 |
| PRIV-006 | Provide record export/deletion and define retention and backup expiry before real-data production | Phase 2 release gate; OQ-011 specifies semantics |
| PRIV-007 | Development and staging use fictional data only | Every phase fixture and environment review |

Proposed minimization inventory: Phase 1 holds fictional fixtures only; Phase 2 needs dates, amounts, classifications and authenticated ownership; Phase 3 admits only approved candidate fields; Phase 4 onward may share aggregate summaries explicitly previewed and consented. Exact allowlists are future feature-design decisions. Free text is not automatically safe because obvious account numbers were removed.

External model processing crosses an additional trust boundary. Provider retention, training use settings, processing region, failure behavior and access conditions must be researched and reviewed before enabling sharing; no claim about provider policy is assumed here. Deletion must define active records, pending imports, derived data, retrieval stores if personal data is ever included, and backup expiry. Export format, account deletion, local parser cleanup and consent withdrawal behavior remain [open questions](../decisions/open-questions.md).
