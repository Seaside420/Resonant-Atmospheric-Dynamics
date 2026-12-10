Resonant Atmospheric Dynamics — public prediction record
Author: Rikki D. Scott (GitHub: Seaside420)
ORCID: 0009-0005-6439-9190
Framework: Solattice
Product / live service: Atmodynamics.com
What this repository is
This repository is a public, timestamped, auditable record of forward
weather predictions made by the Resonant Atmospheric Dynamics model, together
with the observed conditions that followed. Its purpose is to establish priority
and to allow independent verification.
`predictions/` — forward predictions, written once on their issue date and
never edited afterwards. Each file is named `issued-YYYY-MM-DD_<location>_<range>.csv`.
`actuals/` — observed conditions for the same target dates, appended as they occur,
with the observation source stated.
`METHOD.txt` — a description of the model's structure.
Predictions were generated before the target dates occurred. The git commit
history records when each prediction file was first published and is the primary
evidence of priority.
Scope of the claim
The model predicts, for a given location and date, a categorical outlook
(HIGH / LOW / NEUTRAL) and a signed percentage expressing the strength of the
predicted anomaly. It is a long-range method based on lunar-period atmospheric
standing waves (see `METHOD.md`).
This record is intended to accompany a scientific manuscript in preparation.
It does not, by itself, establish the model's skill; skill is assessed by scoring
the predictions against the actuals and against climatological and persistence
baselines.
License / attribution
The predictions and records in this repository are published by Rikki D. Scott
for verification and citation. Please cite this repository and the associated
manuscript if you use them.