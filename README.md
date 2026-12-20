# Roessingh Research & Development-MyLeg database for activity prediction (MyPredict)

Source repository: https://doi.org/10.4121/20418720 (DOI: 10.4121/20418720). Licence: CC-BY-4.0.
Associated publication: Schulte et al. (2021), Frontiers in Robotics and AI, 10.3389/frobt.2021.710806. This deposit contains the MyPredict1 cohort (10 able-bodied participants).

This derivative BIDS EMG dataset contains 1000 Hz bipolar surface EMG recordings (`10` able-bodied participants, `7.4227` hours total across labeled gait trials) from lower-limb muscles (`EMG_Left_*` and `EMG_Right_*`: BF, GM, Gmax, Gmed, RF, ST, TA, VL) during level walking, turning, stair ascent/descent, ramp ascent/descent, uneven terrain walking, and stepping transitions.

## Scope
Each HDF5 trial (`Trial_YY`) in each measurement day (`Day_X` -> `ses-XX`) is exported as an independent BIDS `emg` run (`task-gait_run-YY`) with sample-wise `Label` transitions preserved as `*_events.tsv` annotations. EDF `prefiltering` (`HP:0.0Hz LP:500.0Hz N:50.0Hz`) reflects the MNE-BIDS export Nyquist/line-frequency placeholder (`*_channels.tsv` `low_cutoff`/`high_cutoff` = `n/a`).

## Label Key
- `sitting` (0), `standing` (1), `walking` (2), `turning` (2.1), `stair_ascent` (3), `stair_descent` (4), `ramp_ascent` (5), `ramp_descent` (6), `uneven_terrain_walking` (7), `uneven_terrain_grass` (7.1), `uneven_terrain_track3_mid` (7.2), `uneven_terrain_track3_end` (7.3), `diagonal_step_*` (8.1-8.4), `small_steps_*` (8.5-8.8), `lying_down` (9), `between_tracks` (-2), `data_error` (-1).

## Derivatives (NeuralReport QC)
- `derivatives/neuralreport/`: automated EMG quality control and feasibility summary (`README.md`, `dataset_description.json`, sanitized inline-SVG `report.html`, and `summary.json`) generated during curation by `nemar-digestion-framework`.

## Ethics
The protocol was reviewed and approved by Medical research Ethics Committees United (MEC-U) Nieuwegein, Netherlands. The participants provided their written informed consent to participate in this study.

## Recording Duration Note

Raw sample duration totals 7.4227 h across 350 trials, which equals 7.466667 h in EDF headers due to standard EDF 1-second data-record padding.

## Recording Setup & File Organization
- Channels: 16 channels per recording.
- dataset_description.json, participants.tsv, CHANGES, README.md
- sub-*/: BIDS-formatted subject directories with recordings and sidecars.
