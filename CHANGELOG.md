# Changelog

## [0.1] — 2026-05-29

### Added

- Initial profile.
- 15-event-type taxonomy.
- 4-tier severity scale with explicit regulator-notification triggers per severity.
- 9 regulator-referral pathways with evaluation-state tracking, including the FinTech-specific `primary-federal-supervisor-notification` routing (OCC for national banks / FRB for member SHCs / FDIC for state non-member / NCUA for credit unions) + `fincen-sar-narrative-update` + `ofac-update` + `cfpb-fair-lending-referral`.
- Required + recommended field lists including FinTech-specific `consumer-restitution-envelope-estimate`, `consent-order-evaluation`, `civil-money-penalty-exposure-estimate`, `matter-requiring-attention-status`.
- Audit-stream emission conventions.
- Canonical example: Meridian Financial S3-serious ai-redlining-pattern-flagged incident — VendorF CreditMind v4.x intersectional four-fifths-violation for AIAN + thin-file + ZIP3 570 applicants. 1,843 affected across SD/ND/NE. Full regulator-referral evaluation chain (CFPB + CFPB OFL + FDIC + 3 state banking regulators filed; DOJ Civil Rights evaluation pending; FTC + state AGs evaluated as not-required/not-applicable).

### Not yet

- Per-event-type specific field requirements.
- Class-action-specific Incident Card variant.
