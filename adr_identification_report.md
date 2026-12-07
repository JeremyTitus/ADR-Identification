# ADR Identification Report
## Synthetic Pharmacovigilance Training Pack — ADR Identification Basics

**Repository:** ADR-Identification
**Analyst:** Jeremy Samuel Titus.
**Date:** 7/12/2026.
**Scope:** Educational analysis of 18 fictional, de-identified case narratives.
**Disclaimer:** All cases and identifiers are fictional. This is not clinical
care and not a regulatory submission. No causality is inferred from reporting
frequency or from the existence of a temporal association.

---

## 1. Objective

Identify the suspect product and correlate adverse-event timelines using
clinical intake records, producing one structured ADR identification row per case.

## 2. Method

1. Extracted the suspect product from the `SuspectProduct` field.
2. Kept concomitant medicines separate; a co-medicine is never promoted to
   suspect without narrative support.
3. Extracted the adverse event in reporter terminology.
4. Recorded time-to-onset in days from first dose.
5. Recorded the outcome after treatment discontinuation from the narrative.
6. Copied `Seriousness` and `ExpectednessReference` from source; not re-derived.
7. Recorded `Dechallenge`/`Rechallenge` in the note as source fields, flagging
   any conflict with narrative outcome as a data-quality limitation.
8. Marked absent facts as **unknown**. Nothing was inferred.

## 3. Validity check (ICH E2D / GVP Module VI minimum criteria)

| Criterion | Present in all 18 cases? | Comment |
|---|---|---|
| Identifiable patient | Yes | Age in all; sex in 11, **unknown in 7** |
| Identifiable reporter | Yes | 4 Consumer, 6 Pharmacist, 8 Physician |
| Suspect product | Yes | Single named product in every case |
| Adverse event | Yes | Single named event in every case |
| Chronology (optional) | Yes | Onset interval in all 18 |
| Seriousness (optional) | Yes | All 18 populated |
| Outcome (optional) | Yes | Narrative outcome in all 18 |

**Result:** all 18 cases meet the four minimum criteria for a valid ICSR.

## 4. ADR Identification Table

| Case | Suspect medicine | Co-meds | Reaction | Onset (days) | Stopped, then? | Seriousness / Expectedness | Note |
|---|---|---|---|---|---|---|---|
| SYN-PV-001 | Amoxicillin 250 mg TID, oral | None reported | Rash | 17 | Stopped; not recovered at follow-up | Medically important / Known | Possible ADR: timing plausible. Source D/R Negative/Positive. No recovery at follow-up argues against simple drug attribution; other causes not ruled out. |
| SYN-PV-002 | Atorvastatin 10 mg OD, oral | None reported | Myalgia | 1 | Stopped; recovered | Not serious / Known | Possible ADR: early onset, improvement on withdrawal. Source D/R Unknown/Negative. Causal link not established. |
| SYN-PV-003 | Metformin 500 mg BID, oral | Vitamin D | Nausea | 13 | Stopped; recovered | Hospitalisation / Known | Possible ADR. Source D/R Negative/Negative conflicts with narrative recovery — data-quality limitation. |
| SYN-PV-004 | Amlodipine 5 mg OD, oral | None reported | Peripheral oedema | 21 | Stopped; recovered | Medically important / Known | Possible ADR: D/R Positive/Negative consistent with improvement after withdrawal. |
| SYN-PV-005 | Ciprofloxacin 500 mg BID, oral | None reported | Tendon pain | 15 | Stopped; not recovered at follow-up | Medically important / Known | Possible ADR: D/R Unknown/Not done. No recovery at follow-up; alternative musculoskeletal causes not ruled out. |
| SYN-PV-006 | Sertraline 100 mg OD, oral | Paracetamol | Dizziness | 3 | Stopped; recovering | Medically important / Known | Possible ADR: D/R Positive/Not done. Paracetamol present but not implicated by the report. |
| SYN-PV-007 | Omeprazole 20 mg OD, oral | Paracetamol | Headache | 16 | Stopped; recovered | Medically important / Known | Possible ADR. Source D/R Negative/Negative conflicts with narrative recovery — data-quality limitation. |
| SYN-PV-008 | Losartan 50 mg OD, oral | Paracetamol | Fatigue | 2 | Stopped; recovering | Not serious / **Unexpected** | Possible ADR: unexpected against reference. D/R Negative/Not done; early onset. |
| SYN-PV-009 | Amoxicillin 500 mg TID, oral | Vitamin D | Rash | 7 | Stopped; recovering | Medically important / Known | Possible ADR: D/R Positive/Not done; timing plausible for a hypersensitivity-type rash. |
| SYN-PV-010 | Atorvastatin 10 mg OD, oral | Paracetamol | Myalgia | 21 | Stopped; recovered | Hospitalisation / Known | Possible ADR: D/R Unknown/Negative. Hospitalisation recorded despite full recovery. |
| SYN-PV-011 | Metformin 500 mg BID, oral | None reported | Nausea | 19 | Stopped; recovering | Medically important / Known | Possible ADR: D/R Unknown/Positive — positive rechallenge recorded. Strongest temporal support in the set; still not proof. |
| SYN-PV-012 | Amlodipine 5 mg OD, oral | None reported | Peripheral oedema | 4 | Stopped; not recovered at follow-up | Medically important / Known | Possible ADR: D/R Unknown/Positive. No recovery at follow-up despite withdrawal. |
| SYN-PV-013 | Ciprofloxacin 500 mg BID, oral | Vitamin D | Tendon pain | 5 | Stopped; not recovered at follow-up | Medically important / Known | Possible ADR. Source dechallenge "Negative" conflicts with narrative non-recovery — data-quality limitation. |
| SYN-PV-014 | Sertraline 50 mg OD, oral | Paracetamol | Dizziness | 9 | Stopped; recovering | Hospitalisation / Known | Possible ADR. Source D/R Negative/Negative conflicts with recovering narrative — data-quality limitation. |
| SYN-PV-015 | Omeprazole 40 mg OD, oral | None reported | Headache | 16 | Stopped; recovered | Hospitalisation / Known | Possible ADR: D/R Unknown/Positive; timing plausible. |
| SYN-PV-016 | Losartan 100 mg OD, oral | None reported | Fatigue | 10 | Stopped; not recovered at follow-up | Not serious / **Unexpected** | Possible ADR: unexpected. Source dechallenge "Positive" conflicts with narrative non-recovery — data-quality limitation. |
| SYN-PV-017 | Amoxicillin 500 mg TID, oral | Vitamin D | Rash | 21 | Stopped; recovering | Medically important / Known | Possible ADR: D/R Unknown/Positive; longer latency than other amoxicillin rashes in the set. |
| SYN-PV-018 | Atorvastatin 40 mg OD, oral | None reported | Myalgia | 17 | Stopped; not recovered at follow-up | Hospitalisation / Known | Possible ADR: D/R Unknown/Positive; no recovery at follow-up. |

**D/R** = source `Dechallenge` / `Rechallenge` fields, recorded verbatim.
"None reported" = no concomitant medicine listed; not evidence that none were taken.

## 5. Descriptive summary (not a signal analysis)

- Cases: 18. All valid ICSRs on minimum criteria.
- Onset range: **1–21 days** (median 12.5 days).
- Most frequent suspect: Amoxicillin and Atorvastatin (3 each), then Metformin,
  Amlodipine, Ciprofloxacin, Sertraline, Omeprazole, Losartan (2 each).
- Seriousness as recorded: Medically important **10**, Hospitalisation **5**,
  Not serious **3**.
- Expectedness: Known **16**, Unexpected **2** (SYN-PV-008, SYN-PV-016).
- Sex: Male 5, Female 6, **Unknown 7**.
- Reporter: Consumer 4, Pharmacist 6, Physician 8.

Reporting frequency here reflects how the pack was constructed. **No signal meaning.**

## 6. Limitations

1. **Causality is not assessed.** Every row is "possible ADR" only. No Naranjo,
   WHO-UMC, or Bradford Hill scoring applied — separate task.
2. **Conflicting dechallenge/rechallenge fields** in 6 cases (003, 007, 013, 014,
   016, partially 001). Both values reported; neither silently overwritten.
3. **Missing facts:** medical history, labs, alternative aetiologies absent
   throughout; recorded as unknown.
4. **Unknown sex in 7 cases** (002, 005, 006, 009, 011, 016, 017).
5. **No denominator** — no exposure counts, so no incidence or comparative rate.
6. **Synthetic data** — nothing generalises to real clinical practice.

## 7. Conclusion

All 18 cases yield a defensible identification row: named suspect product, named
adverse event, documented time-to-onset, co-medications held separate.
SYN-PV-011 carries the strongest temporal support (positive rechallenge plus
recovery on withdrawal); SYN-PV-001, 005, 012, 013, 016 and 018 are weakened by
non-recovery after withdrawal. None of this establishes causation. The two
unexpected cases (SYN-PV-008, SYN-PV-016) are natural candidates for a separate
signal-evaluation exercise.
