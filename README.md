# financial-ai-incident-card-profile

> **Financial AI Incident Card Profile v0.1 draft.** Profile of the AI Incident Card spec scoped to **FinTech AI consumer-harm events** — CFPB enforcement actions + FCRA dispute patterns + UDAAP violations + state banking-regulator findings + OCC/FRB/FDIC matter-requiring-attention findings + Section 1071 LAR failures + BSA/AML SAR pattern failures + FinCEN enforcement + state-AG financial-fraud filings + class-action plaintiff filings. Provides the severity / event_type / regulator-referral / outside-counsel-engagement taxonomy a financial institution's General Counsel + Chief Risk Officer + Chief Compliance Officer + outside banking counsel expect.

Part of the [Kinetic Gain Protocol Suite](https://suite.kineticgain.com).

> Status: v0.1 draft. Profile at [`profile.json`](./profile.json), canonical example at [`examples/meridian-thin-file-redlining-incident.json`](./examples/meridian-thin-file-redlining-incident.json).

## Event type taxonomy (15 types)

Covers AI disparate-impact pattern (credit + redlining) + individual adverse-action error + FCRA permissible-purpose + FCRA dispute + CFPB UDAAP + Section 1071 LAR + OCC/FRB/FDIC MRA + BSA/AML SAR pattern + FinCEN + state banking-regulator + state-AG + class-action + vendor control failure + GLBA data breach.

## Severity scale (4 tiers)

S1-low → S2-moderate (state-banking-regulator notification recommended) → S3-serious (CFPB + primary federal supervisor + state-banking-regulator notification REQUIRED) → S4-critical (multi-agency referral + outside counsel REQUIRED).

## Regulator referral pathways (9)

`cfpb-notification` · `primary-federal-supervisor-notification` (routes to OCC for national banks / FRB for member SHCs / FDIC for state non-member / NCUA for credit unions) · `state-banking-regulator-notification` · `fincen-sar-narrative-update` · `ofac-update` · `cfpb-fair-lending-referral` · `doj-civil-rights-referral` · `state-ag-financial-fraud-referral` · `ftc-referral` (non-bank fintechs).

## Canonical example

[`examples/meridian-thin-file-redlining-incident.json`](./examples/meridian-thin-file-redlining-incident.json) — Meridian Financial's S3-serious **ai-redlining-pattern-flagged**: VendorF CreditMind v4.x intersectional four-fifths-violation for AIAN + thin-file + ZIP3 570 (Pine Ridge Reservation area) applicants. 1,843 affected across SD/ND/NE. CFPB + CFPB Office of Fair Lending + FDIC (primary federal supervisor) + 3 state banking-regulator notifications all filed. DOJ Civil Rights evaluation pending. FTC + state AGs evaluated and not-required with reasons. Outside counsel (Buckley LLP) engaged. FDIC examination cycle MRA anticipated. Cross-references the [`financial-decision-record-audit-stream`](https://github.com/mizcausevic-dev/financial-decision-record-audit-stream) sibling AND the [`financial-applicant-bias-coverage-lab`](https://github.com/mizcausevic-dev/financial-applicant-bias-coverage-lab) sibling via shared bundle ID.

## Composes with

| Repo | Role |
| --- | --- |
| [`financial-decision-record-audit-stream`](https://github.com/mizcausevic-dev/financial-decision-record-audit-stream) | Source of `linked_audit_stream_event_ids` |
| [`financial-applicant-bias-coverage-lab`](https://github.com/mizcausevic-dev/financial-applicant-bias-coverage-lab) | Source of `linked_bias_coverage_bundle_id` |
| [`cfpb-readiness-evidence-bundle`](https://github.com/mizcausevic-dev/cfpb-readiness-evidence-bundle) | Broader CFPB readiness bundle the incident becomes part of |
| [`state-financial-ai-disclosure-tracker`](https://github.com/mizcausevic-dev/state-financial-ai-disclosure-tracker) | Determines which state's banking-regulator pathway applies |
| [`medical-adverse-event-incident-card`](https://github.com/mizcausevic-dev/medical-adverse-event-incident-card) | Sibling HealthTech Incident Card |
| [`ai-student-record-incident-card-profile`](https://github.com/mizcausevic-dev/ai-student-record-incident-card-profile) | Sibling EdTech Incident Card |
| [`title-chain-evidence-incident-card-profile`](https://github.com/mizcausevic-dev/title-chain-evidence-incident-card-profile) | Sibling PropTech Incident Card |
| [`unfair-discrimination-incident-card-profile`](https://github.com/mizcausevic-dev/unfair-discrimination-incident-card-profile) | Sibling InsurTech Incident Card |
| [`employment-ai-incident-card-profile`](https://github.com/mizcausevic-dev/employment-ai-incident-card-profile) | Sibling HR Tech Incident Card |

## Compliance posture

FinTech-readiness scaffolding for the Incident Card record a financial institution maintains for AI-implicating consumer-harm events. Supports a program toward CFPB investigation readiness, OCC/FRB/FDIC MRA response readiness, state-banking-regulator examination readiness, Section 1071 LAR submission failure response, FinCEN SAR narrative-update readiness, OFAC update readiness, and class-action defense preparation. Does not by itself establish compliance with any statute. Per the standing public-language guardrail: *readiness · evidence · posture · controls · scaffolding* — never "CFPB-compliant" or "fair-lending-attested" without an external attestation.

## License

MIT — see [`LICENSE`](./LICENSE).
