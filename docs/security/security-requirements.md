# Security requirements

Canonical security register. Source: PRD §§5,8,10,14. These are required outcomes, not finalized security implementation choices.

| ID | Requirement | Gate / evidence |
| --- | --- | --- |
| SEC-001 | Secure sign-in/out, sessions, expiry, safe password handling where relevant, rate limiting and protected account recovery | Phase 2; authentication/session/recovery checks |
| SEC-002 | Backend authorization and individual ownership on every request; never trust client user ID as ownership proof | Phase 2 onward; two-account read/write/export/delete tests and later tool tests |
| SEC-003 | HTTPS for hosted traffic; private database; encrypted stored financial data and backups | Before real-data hosting; configuration review |
| SEC-004 | Keep application credentials and AI provider secrets outside source code; AI keys remain server-side | Every relevant phase; repository/artifact/configuration review |
| SEC-005 | Limit imported fields and sizes; never execute spreadsheet formulas, macros or external links | Phase 3 hostile synthetic-file and network tests; limits TBD |
| SEC-006 | Validate all backend inputs, including minimized candidate records; reject raw file uploads | Relevant APIs; Phase 3 negative upload/field checks |
| SEC-007 | Safe logging honors PRIV-004; monitored environments must avoid sensitive payloads | Before staging; inspect success/error logs and monitoring |
| SEC-008 | Verify backup and restore plus recovery and rollback in fictional staging before real-data use | Phase 2 release evidence; schedules/RPO/RTO TBD |
| SEC-009 | Require MFA or passkeys before personal use | PRD §14; Phase 2 identity gate |
| SEC-010 | Every AI tool call checks ownership and respects read-only boundaries | Phase 5 tools onward; cross-account and forbidden-action evaluations |

Proposed defense work for future design: session/CSRF protection appropriate to the selected authentication approach; output encoding and restrictive browser policies; dependency review; secret rotation; least-privilege database/service access; bounded requests and import workloads. A pasted comparison URL must be treated as untrusted: any later server retrieval needs destination validation and protection against private-network access. These are P-SEC-001 design proposals, not permission to implement or a claim that controls already exist.

Threat review focuses on cross-account access, statement exfiltration, hostile spreadsheets, accidental logging, leaked secrets, external-text prompt injection and unauthorized agent actions. [Testing strategy](../testing/testing-strategy.md) maps release evidence. [Open questions](../decisions/open-questions.md) identifies undecided thresholds and recovery policies.
