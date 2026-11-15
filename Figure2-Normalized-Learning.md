| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Figure 2: group-level normalized learning dynamics
## Data and implementation
Draft account of common/publication_data.py and plots/publication/dynamics.py: select_values, load_data, participant_indices, fit_decay and draw_learning. group_assignments.json selects IDs01–30, checks ten people per group and training filename/group agreement. Baseline/test come from processed_csv; training comes from labeled_csv and requires the relevant outlier column.

Values must be finite and channel_status, stripped and lowercased, must equal scored; any available numeric outlier=1 is excluded. Sources must be unique. Missing/duplicate files do not silently select an arbitrary recording.

Training blocks use original shots1–10,11–20,…,131–140. Shots must be unique integers in1–140. Gaps remain gaps. MAE needs at least one valid trial; sample SD requires two.

## Normalization and group aggregation
For each participant/channel, r_ic=√mean(baseline_y²) from the matched training task. Divide each block's MAE and sample SD by this positive baseline RMS. Both participants average the two normalized component statistics equally; if either is missing, the composite is missing. Single-modality groups use their trained channel. Degrees and strength units are never directly pooled.

Group means and SEM=s/√n are calculated from participant block summaries, with actual n exported. Participants receive equal weight, not weight proportional to trial count. Shading is between-participant ±SEM, not trial SD or95%CI.

## Exponential model
Nonlinear least squares fits group means to y=A exp(−block/τ)+C, with A≥0,0.05≤τ≤200,C≥0 and at least five finite blocks. A fit is displayed only if A>0.05×mean(y),0.5≤τ≤observed block span, covariance SEs are finite, SE(τ)<2τ and R²>0. Otherwise it is labeled decay not identifiable. Fourteen blocks do not robustly support a double-exponential model.

**This figure uses ten-shot empirical summaries and exponential least squares, not Student-t likelihood, latent censoring correction or trial-level spline fits.** Recorded caps remain recorded scores. The dashed fitted curve does not replace the observed block line.

## Outputs and interpretation
1×2 panels,12×5 inches, PNG300DPI/PDF; figure2_learning_dynamics, participant_block_indices, group_blocks and decay_fits, plus channel blocks, selection audit, source hashes and METHODS.md. Both is #0072B2, Strength #D55E00, Angle #009E73.

This is a normalized trained-task index across different modalities, not a same-endpoint group efficacy comparison. Correlated blocks make curve_fit covariance SEs numerical diagnostics rather than valid population learning-rate CIs. Lower observed SD alone does not prove internal motor-noise elimination.

Run the compatibility entry python plot_publication_figures.py --root D:\experiment. Tests are under tests/; source hashes are checked before/after.


## Current organization and verification (2026-11-14)

Source data: `data/participants/<ID>/processed_csv`; authoritative training: `data/participants/<ID>/outlier_results/labeled_csv`; configuration: `data/group_assignments.json`. Existing outputs are preserved under `results/`. New verification outputs are under `results/refactor_validation/`. Shared strict loader: `common/publication_data.py`.

59 regression tests pass. Actual publication/supplementary/baseline batches ran for all 30 participants, and the participant app ran for 01. Independent supplementary checks covered 240 stage summaries and 120 paired endpoints; all 211 read-input hashes unchanged. Original 2,523 CSVs and 210 video records remain intact. This is implementation evidence, not researcher scientific acceptance or confirmed understanding.

Historical publication outputs have 62 input-hash mismatches against current data; they are retained as historical artifacts. Pre-refactor and refactored loaders are exactly equal on current inputs. Never use old output dates as evidence of current-data validity. See `docs/maintenance/refactor_validation.json`.

## Pinned source and callable interface

This draft explains [PR #6](https://github.com/ayyyeeeee/Billiards/pull/6), code commit `952ad2831097863cb83951b5bfcb8cf5fdc04d0e`; it is not merged-main documentation.

### common/publication_data.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/common/publication_data.py)

- [`select_values(df, channel, training=False)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/common/publication_data.py#L16)
- [`discover(root, participant)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/common/publication_data.py#L30)
- [`load_data(root)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/common/publication_data.py#L50)
### plots/publication/dynamics.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/dynamics.py)

- [`participant_indices(blocks)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/dynamics.py#L24)
- [`decay(t, amplitude, tau, asymptote)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/dynamics.py#L35)
- [`fit_decay(x, y)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/dynamics.py#L39)
- [`draw_learning(blocks, out)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/dynamics.py#L65)
- [`main()`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/dynamics.py#L120)
