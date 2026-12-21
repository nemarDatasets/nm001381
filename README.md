[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001381-blue)](https://doi.org/10.82901/nemar.nm001381)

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
- **Channel-name prefix in 41 recordings**: In 41 recordings (`sub-632` runs 1 and 2, `sub-635` to `sub-645`, `sub-657` to `sub-668`, and `sub-700` to `sub-721`, as present) every channel name in the source BDF header carries a `1-` prefix (for example `1-Fp1`, `1-EOGu`, `1-ECGa`). The prefix is kept in their `*_channels.tsv` files so the names match the BDF files. The channels are the same as in the other recordings: `1-EOGu`, `1-EOGd`, `1-EOGl`, `1-EOGr` are typed `EOG` and `1-ECGa`, `1-ECGb` are typed `ECG`.
- **Participant and recording count reconciliation**: The pinned DataverseNL version 1.0 file listing contains **240** BDF files under `Data EEG/`, covering **237** source participant labels. This conversion contains **239** BDF recordings across **237** participants. The unmatched source file is `Data EEG/S709.2.bdf` (Dataverse file ID `472810`, 44,660,736 bytes; SHA-1 `05400b8e72b39a0899934fa92376eafa50c90a37`). Its header declares 709 one-second data records with 41 channels. It has **no separately converted counterpart in this release** and is not asserted to be a duplicate. The source's separate `S709.bdf` file is included; it has a different size (311,364,096 bytes) and header duration (4,944 seconds). These header differences do not establish whether their samples overlap. The two other split source recordings are retained as separate runs, so 237 participants plus two additional runs give 239 included recordings. The source title's “239 participants” does not match the 237 distinct participant labels in its BDF filenames; no additional participant identities are inferred. Several included participants have no matching row in the exported demographics table and therefore have `n/a` demographic cells.

- **Companion article sample**: The companion article (Revers et al., 2025, Psychophysiology, https://doi.org/10.1111/psyp.70030; PMC11894780), section 2.1, reports: "A total of 228 healthy participants (52 male, 171 female, 5 nonbinary/undisclosed ...) took part in the study" and "Data from four participants were excluded from analyses for having artifacts in more than half of the trials in one of the conditions. The remaining 224 participants (51 male, 168 female, 5 nonbinary/undisclosed)". This release holds 237 participant labels (`participants.tsv` sex column: 181 `F`, 51 `M`, 5 `n/a`). The article does not name the excluded participants and this release does not identify them, so no recording here is marked as excluded.
- **Omitted from this BIDS tree**: Preprocessed BrainVision Analyzer exports, MATLAB analysis scripts (`Analysis/*.m`, `*.mat`), OpenSesame experiment packages (`Experiment/*.osexp`), stimulus spreadsheets/PDFs (`*.xlsx`, `Data report.pdf`, article PDF), all of which remain accessible at the pinned DataverseNL Version 1.0 release (https://dataverse.nl/dataset.xhtml?persistentId=doi:10.34894/TCRZEM&version=1.0).

## De-identification & Ethics
- The 256-byte BDF patient and recording header fields, including the recording startdate fields, were scrubbed and anonymized in every included recording.
- **Ethics approval**: All experimental procedures were approved by the Ethics Review Board of the School of Social and Behavioral Sciences of Tilburg University (EC‐2016.48).

## File Layout

- `LICENSE`: Official NEMAR text for the `CC-BY-NC-4.0` license declared in `dataset_description.json`.
- `dataset_description.json`: BIDS dataset metadata, authorship, `CC-BY-NC-4.0` license, ethics approval, and pinned DataverseNL `SourceDatasets` provenance.
- `README.md`: This file.
- `CHANGES`: Revision history.
- `participants.tsv` and `participants.json`: Participant demographics for all 237 unique participant labels (`sub-*`).
- `task-passiveviewing_events.json`: Top-level JSON sidecar for the passive-viewing events.
- `sub-<label>/eeg/`: 237 participant directories containing 239 raw BioSemi ActiveTwo EEG recordings in BDF format (512 Hz, 41 channels), with accompanying `*_eeg.json`, `*_channels.tsv`, and `*_events.tsv` sidecars.
- `derivatives/neuralreport/`: Automated signal quality summary generated with `neural_report_qc` (`README.md`, `dataset_description.json`, `report.html`, `summary.json`).
- `.bidsignore`, `.gitattributes`, `.gitignore`: Repository and BIDS validator configuration.
- `.github/workflows/`: Repository validation and version-check workflows.
- `.nemar/`: NEMAR platform metadata (git-ignored).
