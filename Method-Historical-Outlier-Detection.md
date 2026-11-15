| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Historical outlier labeling: externally studentized spline residuals
## Implementation and input
Draft account of processing/outlier_labeling/batch.py. It discovers training CSVs in processed_csv and identifies three training modes. Each channel is assessed independently using finite values and, when present, scored status, score_complete and channel_valid. Historical review flags are no longer an additional exclusion. Input rows and fields are preserved.

## Algorithm
A fit requires at least 15 eligible observations. Ordinary least squares fits a cubic B-spline in shot number, starting at six basis degrees of freedom and restricting the dimension for smaller samples. Externally studentized residuals standardize each observation using residual variance estimated without that observation. Two-sided t-tail probabilities receive Bonferroni correction within the eligible channel observations; adjusted p<0.05 flags an outlier.

**This is an OLS residual test, not a Student-t observation likelihood.** Its blue spline is not the later robust location–scale curve. The distinction matters for interpreting the supervisor's request for heavy-tailed likelihoods.

## Label semantics
strength_outlier and angle_outlier appear immediately after their corresponding value columns and contain integers 0 or 1 only. One means flagged; zero means not flagged, including untested rows, insufficient samples and undefined tests. Zero is not a guarantee that all quality checks passed. The channels are independent; one invalid channel does not erase the other channel's valid score. There is no needs-review third class or blank/nan label.

## Outputs and safeguards
Outputs are outlier_results/labeled_csv/*_outlier_labeled.csv, reports/, plots/ and logs. UTF-8 BOM and all original rows are retained; source hashes check that input files were not changed. The current labels were subsequently reviewed and are authoritative training exclusions. Rerunning the old detector may overwrite those decisions, so this page documents provenance rather than recommending regeneration. The later robust model does not redefine manual waste trials or delete more points to strengthen an effect.

## Verification and limitations
The migrated test_outlier_batch.py checks eligibility and output behavior; distinguish execution evidence from researcher acceptance. Serial dependence, heteroscedasticity and censoring can affect calibration of externally studentized tests. These concerns motivated a separate location–scale model rather than renaming the original procedure.


## Current organization and verification (2026-11-14)

Source data: `data/participants/<ID>/processed_csv`; authoritative training: `data/participants/<ID>/outlier_results/labeled_csv`; configuration: `data/group_assignments.json`. Existing outputs are preserved under `results/`. New verification outputs are under `results/refactor_validation/`. Shared strict loader: `common/publication_data.py`.

59 regression tests pass. Actual publication/supplementary/baseline batches ran for all 30 participants, and the participant app ran for 01. Independent supplementary checks covered 240 stage summaries and 120 paired endpoints; all 211 read-input hashes unchanged. Original 2,523 CSVs and 210 video records remain intact. This is implementation evidence, not researcher scientific acceptance or confirmed understanding.

Historical publication outputs have 62 input-hash mismatches against current data; they are retained as historical artifacts. Pre-refactor and refactored loaders are exactly equal on current inputs. Never use old output dates as evidence of current-data validity. See `docs/maintenance/refactor_validation.json`.

## Pinned source and callable interface

This draft explains [PR #6](https://github.com/ayyyeeeee/Billiards/pull/6), code commit `952ad2831097863cb83951b5bfcb8cf5fdc04d0e`; it is not merged-main documentation.

### processing/outlier_labeling/batch.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py)

- [`sha256_of_file(path: Path)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L84)
- [`parse_participant_ids(raw: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L95)
- [`find_training_csvs(pid: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L123)
- [`detect_training_mode(filename: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L134)
- [`build_eligibility_mask(df: pd.DataFrame, channel: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L191)
- [`OutlierResult()`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L201)
- [`insert_outlier_columns(df: pd.DataFrame, angle_result: OutlierResult, strength_result: OutlierResult)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L405)
- [`write_report(report_dir: Path, csv_name: str, pid: str, mode: str, n_total: int, angle_res: OutlierResult, strength_res: OutlierResult)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L457)
- [`write_summary(report_dir: Path, pid: str, file_results: list[dict])`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L522)
- [`plot_channel(df: pd.DataFrame, res: OutlierResult, plot_dir: Path, csv_stem: str, pid: str, mode: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L565)
- [`process_csv(csv_path: Path, pid: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L656)
- [`process_participant(pid: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L726)
- [`main()`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L773)
