| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Signed-score preprocessing: historical data generation
## Implementation and purpose
Draft account of processing/preprocess/signed_values.py: apply_strength_sign_and_fill, apply_angle_sign_and_fill, process_single_csv. It reads each participant's MOLT4_results/csv/*.csv, identifies Strength/Angle/Both mode, and writes processed_csv/<original-name>.csv. Strength retains recorded units; angle retains degrees.

Strength receives a positive absolute value beyond the target line and a negative value before it, based on the endpoint plane coordinates. Angle is negative left of the estimated table center and positive right of it. Zero is the target; sign describes direction, not quality. A negative signed change is not necessarily improvement.

## Algorithm and missing values
The program calibrates a target line/plane and estimates center x. Existing magnitudes are made absolute before geometric sign assignment. Missing strength tries strength_unconfirmed_estimate, strength_uncapped, uncapped_value, then signed endpoint-to-line distance a*x+b*y+c. Missing angle tries angle_uncapped, angle_raw_degrees, uncapped_value. These fallbacks can be estimates and must not automatically be presented as directly observed scores.

It calculates mean and sample variance (ddof=1) from available scores. Default SUMMARY_OUTPUT_MODE="columns" places strength_mean, strength_variance, angle_mean, angle_variance only in the first row, preserving trial rows. Optional rows/both appends mean and variance rows and therefore changes the one-row-per-trial contract. Subsequent analyses recalculate statistics from eligible trials rather than trusting these summary fields.

## Output and present-day restriction
The output uses UTF-8 BOM, updates measured value columns and adds summaries while carrying other fields forward. BACKUP_REL_PATH is actually processed_csv; its name does not imply a separate protective backup. BASE_DIR now resolves the participant data root.

**Existing processed_csv files are protected read-only research inputs. This historical generator writes that directory and must not be rerun over the reviewed dataset.** Future regeneration needs an explicitly separate destination and source/geometry/hash checks. This documentation task did not execute it.

## Verification and limitations
Check known left/right and near/far examples against signs, preserve IDs and group assignment, and verify unchanged trial counts in column mode. This preprocessing does not implement the later strict scored selector; consumers must inspect status independently. Historical imputation, coordinate calibration and censoring remain source uncertainties that plotting or smoothing cannot erase.


## Current organization and verification (2026-11-14)

Source data: `data/participants/<ID>/processed_csv`; authoritative training: `data/participants/<ID>/outlier_results/labeled_csv`; configuration: `data/group_assignments.json`. Existing outputs are preserved under `results/`. New verification outputs are under `results/refactor_validation/`. Shared strict loader: `common/publication_data.py`.

59 regression tests pass. Actual publication/supplementary/baseline batches ran for all 30 participants, and the participant app ran for 01. Independent supplementary checks covered 240 stage summaries and 120 paired endpoints; all 211 read-input hashes unchanged. Original 2,523 CSVs and 210 video records remain intact. This is implementation evidence, not researcher scientific acceptance or confirmed understanding.

Historical publication outputs have 62 input-hash mismatches against current data; they are retained as historical artifacts. Pre-refactor and refactored loaders are exactly equal on current inputs. Never use old output dates as evidence of current-data validity. See `docs/maintenance/refactor_validation.json`.

## Pinned source and callable interface

This draft explains [PR #6](https://github.com/ayyyeeeee/Billiards/pull/6), code commit `952ad2831097863cb83951b5bfcb8cf5fdc04d0e`; it is not merged-main documentation.

### processing/preprocess/signed_values.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py)

- [`detect_file_mode(filepath: Path, df: pd.DataFrame)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L63)
- [`calibrate_strength_plane(df: pd.DataFrame)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L85)
- [`estimate_center_x(df: pd.DataFrame)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L155)
- [`apply_strength_sign_and_fill(df: pd.DataFrame)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L189)
- [`apply_angle_sign_and_fill(df: pd.DataFrame)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L264)
- [`process_single_csv(src_file: Path, dst_file: Path)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L319)
- [`parse_folder_selection(user_input: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L396)
- [`process_experiment_folders(folder_ids: list[str], base_dir: Path=BASE_DIR)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L420)
