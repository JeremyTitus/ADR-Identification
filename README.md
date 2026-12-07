# ADR Identification Basics

Educational analysis of 18 fictional, de-identified ICSR narratives

**Repository:** ADR-identification
**Task:** ADR Identification Basics
**Pack:** Synthetic Pharmacovigilance Training Pack

## Deliverable
- [`adr_identification_report.md`](./adr_identification_report.md) — structured ADR identification table with per-case rationale.

## Source data (copied verbatim from the training pack)
- [`data/case_scenarios.csv`](./data/case_scenarios.csv)
- [`data/field_guide.csv`](./data/field_guide.csv)

## Scope
Suspect-product attribution, adverse-event extraction, time-to-onset, and
dechallenge outcome only. No causality determination is made.

## Limitations
Missing medical history, absent alternative-aetiology data, unknown sex in 7
cases, and dechallenge/rechallenge fields that conflict with narrative outcome
in 6 cases. Conflicts are documented, not resolved by assumption.

All cases and identifiers are fictional. Not clinical care, not a regulatory submission.
