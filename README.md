# Raw EEG of 237 Participants During Passive Viewing of Affective IAPS Images

## Overview
This BIDS `raw` dataset contains the raw BioSemi ActiveTwo electroencephalography (EEG) recordings (**239** `.bdf` recordings across **237** unique participants; **301.56 hours** total header-measured duration; **356,495** BioSemi `Status` trigger events) collected at Tilburg University during passive viewing of 150 International Affective Picture System (IAPS) images spanning positive, neutral, and negative valence categories crossed with high and low arousal.

## Upstream Source Citation & Rights
- **Upstream title**: EEG data of 239 participants during passive viewing of IAPS images in clearly distinct valence categories (positive, neutral, negative) with MatLab scripts
- **Upstream creators**: Hans Revers, Jeroen J. Stekelenburg, Jean Vroomen, Katrijn Van Deun, Marcel Bastiaansen
- **Pinned dataset release**: DOI `10.34894/TCRZEM`, Version `1.0` (https://dataverse.nl/dataset.xhtml?persistentId=doi:10.34894/TCRZEM&version=1.0 / https://doi.org/10.34894/TCRZEM)
- **Companion publication**: Revers, H., Stekelenburg, J. J., Vroomen, J., Van Deun, K., & Bastiaansen, M. (2025). *Dissociating Affective Salience and Valence in (Very) Long-Latency ERPs*. Psychophysiology. https://doi.org/10.1111/psyp.70030
- **License**: Creative Commons Attribution-NonCommercial 4.0 International (`CC-BY-NC-4.0`)

## What Is Included vs. Omitted in This BIDS Conversion
- **Converted (`raw` EEG subset)**: All **239** raw 512 Hz BioSemi ActiveTwo `.bdf` files from `Data EEG/` (`41` channels per file: `32` 10-20 scalp EEG electrodes `Fp1..Cz` + `2` mastoid reference electrodes `M1`, `M2` + `4` EOG channels `EOGu`, `EOGd`, `EOGl`, `EOGr` + `2` ECG channels `ECGa`, `ECGb` + `1` digital `Status` trigger channel), together with extracted BioSemi `Status` trigger events (`*_events.tsv`, mapping stimulus codes `41`, `42`, `51`, `52`, `61`, `62` documented in `Analysis/ERP_IAPS_valence_analysis.m`) and participant demographics from `Data ratings demographics/All_data.csv` (`participants.tsv`), plus `derivatives/neuralreport/` QC summary.
- **Participant & recording count reconciliation (239 BDFs across 237 unique participants)**: Upstream `Data EEG/` contains 239 `.bdf` files, while the upstream title refers to "239 participants"; inspection of the filenames and `All_data.csv` shows that two participants have split two-part recordings (`S234.bdf` [4,000 s] + `S234_2.bdf` [685 s] mapped to `run-1` and `run-2` of that participant; `S632.bdf` [2,359 s] + `S632_2.bdf` [2,027 s] mapped to `run-1` and `run-2` of that participant), yielding **237** unique `sub-*` directories and **239** BDF recordings. Several participants in `Data EEG/` do not appear in the exported subset of `All_data.csv` and have `n/a` demographic cells in `participants.tsv`.
- **Omitted from this BIDS tree**: Preprocessed BrainVision Analyzer exports, MATLAB analysis scripts (`Analysis/*.m`, `*.mat`), OpenSesame experiment packages (`Experiment/*.osexp`), stimulus spreadsheets/PDFs (`*.xlsx`, `Data report.pdf`, article PDF), all of which remain accessible at the pinned DataverseNL Version 1.0 release (https://dataverse.nl/dataset.xhtml?persistentId=doi:10.34894/TCRZEM&version=1.0).

## De-identification & Ethics
- All 256-byte BDF headers were scrubbed (`Local Patient Identification` = `X X X X`, `Local Recording Identification` = `Startdate 01-JAN-1985 X X X`, `startdate` = `01.01.85`).
- **Ethics approval**: All experimental procedures were approved by the Ethics Review Board of the School of Social and Behavioral Sciences of Tilburg University (EC-2016.48).
