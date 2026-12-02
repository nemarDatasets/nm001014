[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001014-blue)](https://doi.org/10.82901/nemar.nm001014)

# Data from: Multi-gesture drag-and-drop decoding in a 2D iBCI control task

## What this dataset is

Intracortical brain-computer interface (iBCI) neural feature recordings from the left precentral gyrus of two BrainGate2 clinical trial participants (`sub-T5`, `sub-T11`) performing sustained hand-gesture attempts (1, 2, and 4 s durations; `task-gesturehero`) and a 2D multi-gesture drag-and-drop cursor control task (`task-draganddrop`), released on Dryad with Gusman et al. (2025, *Journal of Neural Engineering*, doi:10.1088/1741-2552/adb180).

Each recording stores 1,344 continuous channels sampled at 50 Hz (20 ms bins), corresponding to 7 online neural features (`ncTX`, `spikePower`, `STFT 0-8`, `STFT 12-16`, `STFT 20-31`, `STFT 39-125`, `STFT 129-250`) computed across 192 Utah-array electrodes (`U001`-`U192`).

## Source and license

- Source record: https://datadryad.org/dataset/doi:10.5061/dryad.98sf7m0v1 (`doi:10.5061/dryad.98sf7m0v1`)
- License on the source record: CC0-1.0
- Primary publication: Gusman J, Hosman T, Crawford R, Singer-Clark T, Kapitonava A, Kelemen J, Hahn N, Henderson JM, Hochberg L, Simeral J, Vargas-Irwin C. *Multi-gesture drag-and-drop decoding in a 2D iBCI control task.* Journal of Neural Engineering (2025), https://doi.org/10.1088/1741-2552/adb180 (PMC11983719)

## Contents

- Participants: 2 (`sub-T5`, `sub-T11`).
- Sessions and recordings: 5 continuous BrainVision recordings (`ieeg/`), totaling 4.530 h (1,411.92-4,393.54 s per recording):
  - `sub-T11`: `ses-01` (`task-draganddrop`, 4,393.54 s; `task-gesturehero`, 3,330.86 s) and `ses-02` (`task-draganddrop`, 3,839.14 s; `task-gesturehero`, 3,332.10 s).
  - `sub-T5`: `ses-01` (`task-gesturehero`, 1,411.92 s).
- Sampling rate: 50 Hz (20 ms bins; `PowerLineFrequency` 60 Hz).
- Channels: 1,344 channels per recording (6,720 total; typed `SEEG` in `*_channels.tsv`, `units` = `n/a`).
- Events: 5 `*_events.tsv` files with trial onset, duration, and `trial_type` (`draganddrop` / `gesturehero`).

## Conversion

The Dryad release's 20 ms binned online neural feature arrays were written unchanged to continuous BrainVision files (`.vhdr`/`.vmrk`/`.eeg`) at 50 Hz under `ieeg/`, with `SoftwareFilters.OnlineNeuralFeatures` documenting the seven feature bands and 20 ms bin width. Trial intervals were exported to `*_events.tsv`. Channels with held or clipped values are marked `status = bad` in `*_channels.tsv` with `status_description`.

## Known limitations

- Signal representation: signals are 20 ms binned online neural features (`ncTX`, spike-band power, and STFT bands) as provided in the Dryad release, not raw broadband voltage waveforms; physical units are not stated by the source (`n/a`).
- Electrode coordinates (`*_electrodes.tsv` / `*_coordsystem.json`) and recording reference (`iEEGReference`) are not provided by the source (`n/a`).
- No per-participant demographic columns are included in `participants.tsv` (participant descriptions are in the published article).

## Ethics

> Permissions for this study were granted by the US Food and Drug Administration (FDA, Investigational Device Exemption #G090003) and the Institutional Review Boards (IRBs) of Massachusetts General Hospital (#2009P000505, initially approved 15 May, 2009, includes ceded review for Stanford University and Brown University) and Providence VA Medical Center (#2011-009, initially approved 9 March, 2011). This study was conducted in accordance with the Declaration of Helsinki.

Source: Gusman et al. (2025), *Journal of Neural Engineering*, https://doi.org/10.1088/1741-2552/adb180 (Europe PMC PMC11983719).

## Citation and contact

Jacob Gusman, Tommy Hosman, Rekha Crawford, Tyler Singer-Clark, Anastasia Kapitonava, Jessica Kelemen, Nick Hahn, Jaimie M. Henderson, Leigh Hochberg, John Simeral, Carlos Vargas-Irwin. "Data from: Multi-gesture drag-and-drop decoding in a 2D iBCI control task". Dryad, https://datadryad.org/dataset/doi:10.5061/dryad.98sf7m0v1, and *Journal of Neural Engineering* (2025), https://doi.org/10.1088/1741-2552/adb180.

## At a glance

- 2 participant(s); 5 BrainVision recording(s); 1,344 feature channels at 50 Hz (20 ms bins); 4.530 h total; task(s): draganddrop, gesturehero (conversion is signal-identical; details in Conversion above).
