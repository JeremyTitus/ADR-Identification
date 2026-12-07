# Field Guide — Completed

| Field | RequiredForValidCase | StudentEntry | SourceEvidence |
|---|---|---|---|
| Identifiable patient | Yes | Met in all 18 cases. Age present in all 18; sex present in 11 and **unknown in 7** (SYN-PV-002, 005, 006, 009, 011, 016, 017). | `Age`, `Sex` columns |
| Identifiable reporter | Yes | Met in all 18 cases. 4 Consumers, 6 Pharmacists, 8 Physicians. | `Reporter` column |
| Suspect product | Yes | Met in all 18 cases. One named suspect product per case, with dose and route recorded. Co-medicines held separate and never promoted to suspect. | `SuspectProduct`, `Dose`, `Route`, `ConcomitantMedicines` columns |
| Adverse event | Yes | Met in all 18 cases. One named adverse event per case, in reporter terminology. | `Reaction` column |
| Chronology | No | Present in all 18 cases. Time-to-onset 1–21 days from first dose. | `OnsetDays` column plus narrative ("was reported N day(s) after treatment began") |
| Seriousness | No | Present in all 18 cases. Medically important 10, Hospitalisation 5, Not serious 3. Copied from source, not re-derived; not conflated with clinical severity. | `Seriousness` column |
| Outcome | No | Present in all 18 cases, taken from the narrative: recovered, recovering, or not recovered at follow-up. In 6 cases this conflicts with the structured `Dechallenge` field — both recorded, conflict flagged as a data-quality limitation. | Narrative ("treatment was stopped and the patient was/was not…") cross-checked against `Dechallenge` |
