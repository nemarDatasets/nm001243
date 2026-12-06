[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001243-blue)](https://doi.org/10.82901/nemar.nm001243)

# Dataset of Electrophysiological signatures of temporal context in the bisection task

## Overview

Raw 64-channel BrainVision EEG dataset from Baykan et al. (2023, Experimental Brain Research, doi:10.1007/s00221-023-06670-1) investigating contextual modulation of interval timing in auditory temporal bisection tasks across two distinct participant cohorts (total 39 valid EEG recordings / 55.17 hours from 40 recruited adults at LMU Munich). Curated from GIN archive https://doi.gin.g-node.org/10.12751/g-node.7snfwg (doi:10.12751/g-node.7snfwg).

## Experiment Layout & Subject Mapping

Upstream stores `Experiment 1` and `Experiment 2` with overlapping `sub-001`..`sub-020` folder names for two independent 20-participant groups. To avoid merging distinct humans under one `participant_id`, this deposit assigns unique identifiers:
- **Experiment 1 (`sub-e101`..`sub-e120` excluding `sub-e115`, `task-bisectionexp1`)**: 19 valid recordings; stimulus spacing modulation (positively skewed PS vs negatively skewed NS). Note: upstream `Experiment 1/sub-015` lacks an `.eeg` binary waveform file (only `.vhdr`/`.vmrk` sidecars exist upstream), matching the Experiment 1 README exclusion (`Participant 15 was excluded from the analyses due to excessive head movements`), so 39 of 40 recruited participants have EEG recordings in the tree.
- **Experiment 2 (`sub-e201`..`sub-e220`, `task-bisectionexp2`)**: 20 valid recordings; sample frequency modulation (descending frequency DF vs ascending frequency AF, with a 300 ms pre-response buffer).

## Hardware, Channels, and Pre-upload BIDS Hygiene

- **Acquisition**: Brain Products BrainAmp amplifier (`DC` to `250 Hz` stated in paper; `.vhdr` hardware table records `Low Cutoff [s]=10`, i.e., `0.015915 Hz`, `High Cutoff [Hz]=1000`, `Software Filters: Disabled`), `1000 Hz` sampling rate, actiCAP 64 electrodes, online reference `FCz` (`EEGReference='FCz'`, `PowerLineFrequency=50`). Preserved original raw signal values (`DatasetType: raw`).
- **Channel remediation**: Retyped channel 32 (`VEOG`) from `EEG` to `EOG` (`63` EEG + `1` EOG) across all 39 `*_channels.tsv` and `*_eeg.json` files.
- **De-identification & encoding**: Stripped acquisition timestamps from `.vmrk` `New Segment` markers, `.vhdr` impedance notes, and `*_scans.tsv` (`acq_time='n/a'`); removed UTF-8 BOMs and normalized LF line endings; updated `DataFile`/`MarkerFile` references; split task metadata into `task-bisectionexp1_events.json` and `task-bisectionexp2_events.json` with `Units: 's'`; excluded non-BIDS upstream Rmd/CSV/PNG `derivates/` directory.

## Ethics & License

- **License**: CC0-1.0 (matching GIN `LICENSE` and DataCite metadata).
- **Ethics (doi:10.1007/s00221-023-06670-1, Methods)**: The study was approved by the Ethics Board of the Department of Psychology at LMU Munich.
