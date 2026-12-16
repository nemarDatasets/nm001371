[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001371-blue)](https://doi.org/10.82901/nemar.nm001371)

# michail89/predictive-coding-EEG-mixed-linear-models: Late Event Related Potentials as prediction error signals that determine the updating of prior information with sensory evidence. EXP1 raw EEG data

## What this dataset is

Raw BioSemi BDF scalp EEG BIDS dataset (`DatasetType: "raw"`) containing all 28 Experiment 1 recordings (`30.16 h` total measured from BDF headers) from a preregistered predictive-coding study on how spoken action intentions (`"I'll take it!"` vs. `"I'll leave it!"`) and observed hand kinematics update prior expectations (`task-handmotionintention`).

## Source and upstream citation

- Upstream dataset title: `michail89/predictive-coding-EEG-mixed-linear-models: Late Event Related Potentials as prediction error signals that determine the updating of prior information with sensory evidence. EXP1 raw EEG data`
- Pinned source release: Ntikas, Michail (2026). Zenodo, record `23123736` (published `2026-10-03`), https://doi.org/10.5281/zenodo.23123736 (`https://zenodo.org/records/23123736`).
- Registered licence: `CC-BY-4.0` (Creative Commons Attribution 4.0 International; covers the BDF recordings and `derivatives/neuralreport/`).
- Companion publication: Ntikas, M., et al. *Late Event Related Potentials as prediction error signals that determine the updating of prior information with sensory evidence*. PsyArXiv preprint, https://doi.org/10.31234/osf.io/tfxh8_v1

## Participants, recordings, and hardware

- Participants: 28 (`sub-001` to `sub-043`, preserving the 28 upstream participant file identifiers `P001.bdf`-`P043.bdf`). As documented in Experiment 1 Methods (`10.31234/osf.io/tfxh8_v1`), 37 participants took part in Experiment 1 and 9 were excluded under preregistered EEG quality / behavioral criteria, leaving the final published Experiment 1 sample of 28 participants. `participants.tsv` lists subject labels only.
- Acquisition hardware and channels: Recorded at `512 Hz` with a **BioSemi ActiveTwo** system (hardware CIC anti-aliasing response `104 Hz` recorded in BDF headers). Twenty-four BDF files contain 73 channels (`64` scalp EEG + `8` external `EXG1`-`EXG8` channels typed as `EEG` + `1` `Status` `TRIG` channel), and 4 BDF files (`sub-001`, `sub-003`, `sub-005`, `sub-034`) additionally retain 7 auxiliary BioSemi sensor channels (`GSR1`, `GSR2`, `Erg1`, `Erg2`, `Resp`, `Plet`, `Temp`, typed as `MISC`, 80 channels total).
- Conversion and anonymisation: All 28 upstream `.bdf` files in Zenodo record `23123736` were included without resampling, filtering, or channel deletion; only the BDF header date (`01.01.85`), patient, and recording text fields were scrubbed for de-identification, and `Status` trigger transitions were extracted to `events.tsv`. (Experiment 2 is archived separately upstream and is not part of this Experiment 1 deposit.)

## Ethics

`EthicsApprovals` quotes the companion manuscript (`10.31234/osf.io/tfxh8_v1`, Section 1.1.1) verbatim:
"The experiment was conducted in accordance with the declaration of Helsinki and received approval from the ethics committee of the University of Aberdeen."
