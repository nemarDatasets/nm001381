# EEG data of 239 participants during passive viewing of IAPS images in clearly distinct valence categories (positive, neutral, negative) with MatLab scripts

## Overview
This BIDS `raw` dataset contains the raw BioSemi ActiveTwo electroencephalography (EEG) recordings (**239** `.bdf` recordings across **237** unique participants; **301.56 hours** total header-measured duration; **356,495** BioSemi `Status` trigger events) collected at Tilburg University during passive viewing of 150 International Affective Picture System (IAPS) images spanning positive, neutral, and negative valence categories crossed with high and low arousal.

## Upstream Source Citation & Rights
- **Upstream title**: EEG data of 239 participants during passive viewing of IAPS images in clearly distinct valence categories (positive, neutral, negative) with MatLab scripts
- **Upstream creators**: Hans Revers, Jeroen J. Stekelenburg, Jean Vroomen, Katrijn Van Deun, Marcel Bastiaansen
- **Pinned dataset release**: DOI `10.34894/TCRZEM`, Version `1.0` (https://dataverse.nl/dataset.xhtml?persistentId=doi:10.34894/TCRZEM&version=1.0 / https://doi.org/10.34894/TCRZEM)
- **Companion publication**: Revers, H., Stekelenburg, J. J., Vroomen, J., Van Deun, K., & Bastiaansen, M. (2025). *Dissociating Affective Salience and Valence in (Very) Long-Latency ERPs*. Psychophysiology. https://doi.org/10.1111/psyp.70030
- **License**: Creative Commons Attribution-NonCommercial 4.0 International (`CC-BY-NC-4.0`)

## What Is Included vs. Omitted in This BIDS Conversion
- **Converted (`raw` EEG subset)**: A subset of **239** of the **240** raw 512 Hz BioSemi ActiveTwo `.bdf` files from `Data EEG/` (`41` channels per file: `32` 10-20 scalp EEG electrodes `Fp1..Cz` + `2` mastoid reference electrodes `M1`, `M2` + `4` EOG channels `EOGu`, `EOGd`, `EOGl`, `EOGr` + `2` ECG channels `ECGa`, `ECGb` + `1` digital `Status` trigger channel), together with extracted BioSemi `Status` trigger events (`*_events.tsv`, mapping stimulus codes `41`, `42`, `51`, `52`, `61`, `62` documented in `Analysis/ERP_IAPS_valence_analysis.m`) and participant demographics from `Data ratings demographics/All_data.csv` (`participants.tsv`), plus `derivatives/neuralreport/` QC summary.
- **Participant and recording count reconciliation**: The pinned DataverseNL version 1.0 file listing contains **240** BDF files under `Data EEG/`, covering **237** source participant labels. This conversion contains **239** BDF recordings across **237** participants. The unmatched source file is `Data EEG/S709.2.bdf` (Dataverse file ID `472810`, 44,660,736 bytes; SHA-1 `05400b8e72b39a0899934fa92376eafa50c90a37`). Its header declares 709 one-second data records with 41 channels. It has **no separately converted counterpart in this release** and is not asserted to be a duplicate. The source's separate `S709.bdf` file is included; it has a different size (311,364,096 bytes) and header duration (4,944 seconds). These header differences do not establish whether their samples overlap. The two other split source recordings are retained as separate runs, so 237 participants plus two additional runs give 239 included recordings. The source title's “239 participants” does not match the 237 distinct participant labels in its BDF filenames; no additional participant identities are inferred. Several included participants have no matching row in the exported demographics table and therefore have `n/a` demographic cells.

- **Omitted from this BIDS tree**: Preprocessed BrainVision Analyzer exports, MATLAB analysis scripts (`Analysis/*.m`, `*.mat`), OpenSesame experiment packages (`Experiment/*.osexp`), stimulus spreadsheets/PDFs (`*.xlsx`, `Data report.pdf`, article PDF), all of which remain accessible at the pinned DataverseNL Version 1.0 release (https://dataverse.nl/dataset.xhtml?persistentId=doi:10.34894/TCRZEM&version=1.0).

## De-identification & Ethics
- All 256-byte BDF headers were scrubbed (`Local Patient Identification` = `X X X X`, `Local Recording Identification` = `Startdate 01-JAN-1985 X X X`, `startdate` = `01.01.85`).
- **Ethics approval**: All experimental procedures were approved by the Ethics Review Board of the School of Social and Behavioral Sciences of Tilburg University (EC‐2016.48).

## File Layout

- `dataset_description.json`: BIDS dataset metadata, authorship, `CC-BY-NC-4.0` license, ethics approval, and pinned DataverseNL `SourceDatasets` provenance.
- `participants.tsv` and `participants.json`: Participant demographics for all 237 unique participant labels (`sub-*`).
- `sub-<label>/eeg/`: Raw BioSemi ActiveTwo EEG recordings in BDF format (239 recordings across 237 participants at 512 Hz, 41 channels) with accompanying `*_eeg.json`, `*_channels.tsv`, and `*_events.tsv` sidecars.
- `derivatives/neuralreport/`: Automated signal quality summary generated with `neural_report_qc`.
- `CHANGES`: Revision history.
