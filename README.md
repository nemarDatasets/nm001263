[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001263-blue)](https://doi.org/10.82901/nemar.nm001263)

# Roessingh Research &amp; Development-MyLeg database for activity prediction (MyPredict)

Source repository: https://doi.org/10.4121/20418720 (DOI: `10.4121/20418720`). Licence: `CC-BY-4.0` (see `LICENSE`).
Associated publication: Schulte et al. (2021), *Frontiers in Robotics and AI*, `10.3389/frobt.2021.710806` (https://doi.org/10.3389/frobt.2021.710806).

## Cohort & Dataset Scope
This derivative BIDS EMG deposit converts the **MyPredict 1** cohort (`10` able-bodied participants: `sub-MP101` through `sub-MP110`; `1` session `ses-01` per subject = `10` sessions total; `350` EDF recordings total) from `MP101.hdf5`..`MP110.hdf5` in 4TU.ResearchData (`doi:10.4121/20418720`, Version 1). Each recording contains `16` bipolar surface EMG channels (`EMG_Left_*` and `EMG_Right_*`: BF, GM, Gmax, Gmed, RF, ST, TA, VL) sampled at `1000.0 Hz` during level walking, turning, stair ascent/descent, ramp ascent/descent, uneven terrain walking, and stepping transitions (`7.4227 h` signal duration across 350 trials; `7.466667 h` in EDF headers due to EDF 1-second record padding).

The other two cohorts in the upstream 4TU.ResearchData release—**MyPredict 2** (`MP201`..`MP235`, 64-channel multi-array EMG plus optical kinematics) and **MyPredict 3** (`MP301`..`MP310`, multi-day cohort)—are omitted from this BIDS deposit and remain available at `doi:10.4121/20418720` (see `sourcedata/README`).

## Conversion Scope
Each HDF5 trial (`Trial_YY`) in each measurement day (`Day_X` -> `ses-01`) is exported as an independent BIDS `emg` run (`task-gait_run-YY`) with sample-wise `Label` transitions preserved as `*_events.tsv` annotations. EDF `prefiltering` (`HP:0.0Hz LP:500.0Hz N:50.0Hz`) reflects the MNE-BIDS export Nyquist/line-frequency placeholder (`*_channels.tsv` `low_cutoff`/`high_cutoff` = `n/a`).

## Event Label Key
All `350` `*_events.tsv` and `*_events.json` files use a canonical 1-to-1 integer mapping (`value` `1`–`19`) for the 19 gait activity `trial_type` labels present across `MyPredict 1`:
- `1`: `sitting` (upstream HDF5 code `0`), `2`: `standing` (`1`), `3`: `walking` (`2`), `4`: `turning` (`2.1`), `5`: `stair_ascent` (`3`), `6`: `stair_descent` (`4`), `7`: `ramp_ascent` (`5`), `8`: `ramp_descent` (`6`), `9`: `uneven_terrain_walking` (`7`), `10`: `diagonal_step_back_left` (`8.1`), `11`: `diagonal_step_back_right` (`8.2`), `12`: `diagonal_step_front_left` (`8.3`), `13`: `diagonal_step_front_right` (`8.4`), `14`: `small_steps_back` (`8.5`), `15`: `small_steps_front` (`8.6`), `16`: `small_steps_left` (`8.7`), `17`: `small_steps_right` (`8.8`), `18`: `between_tracks` (`-2`), `19`: `data_error` (`-1`).
*(Upstream HDF5 sub-codes `7.1` `uneven_terrain_grass`, `7.2` `uneven_terrain_track3_mid`, `7.3` `uneven_terrain_track3_end`, and `9` `lying_down` do not occur in the 350 `MyPredict 1` recordings.)*

## Derivatives (NeuralReport QC)
- `derivatives/neuralreport/`: automated EMG quality control and feasibility summary (`README.md`, `dataset_description.json`, `report.html`, and `summary.json`) generated for the `350` EDF recordings (`10` subjects, `16` channels at `1000.0 Hz`, `7.4667` EDF hours).

## Ethics
The protocol was reviewed and approved by Medical research Ethics Committees United (MEC-U) Nieuwegein, Netherlands. The participants provided their written informed consent to participate in this study.

## Recording Setup & Directory Layout
- Subjects: `10` (`sub-MP101`..`sub-MP110`); Sessions: `10` (`ses-01` per subject); Recordings: `350` EDF files (`16` EMG channels per recording at `1000.0 Hz`).
- `dataset_description.json`: BIDS dataset metadata (`Version: 1.0.3`, `License: CC-BY-4.0`).
- `CHANGES`, `LICENSE`, `README.md`: release notes, official `CC-BY-4.0` license text, and documentation.
- `participants.tsv`, `participants.json`: participant demographics table (`10` rows) and column descriptions.
- `sourcedata/README`: upstream inventory note documenting `MyPredict 1`, `MyPredict 2`, and `MyPredict 3`.
- `sub-MP101/`..`sub-MP110/`: `ses-01/emg/` directories containing `*_emg.edf`, `*_emg.json`, `*_channels.tsv`, `*_events.tsv`, `*_events.json`, and `ses-01` `*_scans.tsv`.
- `derivatives/neuralreport/`: `README.md`, `dataset_description.json`, `report.html`, `summary.json`.
