| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Robust baseline–transfer scatterplots: individual estimates and group summaries

## Purpose and implementation
Draft explanation of `plots/baseline_transfer/robust_comparison.py`, especially extract_clean_series, compute_stage_metrics, compute_group_summary_table, and draw_paired_scatter_panel. These figures are distinct from publication Figures 2–4; matching figure numbers do not imply matching estimators.

## What one small point represents
One small point is **one participant**, not one shot: x is that participant's baseline-stage estimate and y is the corresponding transfer/test-stage estimate for the same task and measurement. Four endpoints are measured: strength and angle in Both-task, strength in Strength-only, and angle in Angle-only. Only complete baseline/test pairs for the displayed endpoint enter the panel. Actual valid counts are used; nominal 10/30 trials are not imposed.

Baseline/test values must be finite. Where channel_status exists, it must equal scored after lowercasing; otherwise score_complete, when present, must equal 1. Where channel_valid exists it must equal 1. Historical outlier flags do not additionally remove baseline/test observations in this pipeline. Training summaries instead retain finite values excluding outlier=1 without an additional status restriction. This differs from common/publication_data.py, which requires scored and excludes any available outlier=1. Issue #2 tracks this unresolved scientific choice.

The endpoint determines how each coordinate is computed:
- **Signed mean:** the fitted location μ of a constant Student-t location–scale model, ν=5, df_mean=df_scale=1, fitted separately for each participant and stage. This is not generally the arithmetic average.
- **Variance:** the same model's distribution variance, σ²ν/(ν−2)=5σ²/3. It is not σ², the variance of a fitted mean, or the ordinary sample variance.
- **MAE:** the arithmetic mean of absolute valid recorded values. It is neither |μ| nor a Student-t estimate of latent E|Y|.

At least five valid observations are needed for a stage fit; the shared fitter also checks exact observations and identifiability. Failed fits remain unavailable with messages, without a substitute OLS estimate. Proven censoring contributes tail probabilities at the signed boundary; an uncapped prediction is not substituted as an exact measurement. Raw arithmetic mean and sample variance are exported separately from fitted parameters.

## What the large group point and crosshair represent
For the n participants with both coordinates available, the large point is (mean(x_i), mean(y_i)). Each participant has equal weight, irrespective of their valid shot count. It is **an arithmetic mean of participant-level estimates**, not a new pooled Student-t fit across all shots. For variance panels it averages participant model variances, not the variance of participant means.

The horizontal arm is ±SD(x_i)/√n and the vertical arm is ±SD(y_i)/√n, using sample SD (ddof=1) across participants separately on each axis. Thus these are **marginal ±1 SEM**, not trial SD, 95% confidence intervals, or a joint confidence region. The axes are calculated separately but the observations remain paired; this does not assert statistical independence of baseline and test. Crosshairs require n≥2, use zorder=5, and sit above individual points at zorder=3.

## Paired summaries versus between-group inference
The companion table calculates each person's d_i=y_i−x_i, its mean/SD/SEM, paired t-test, Wilcoxon signed-rank test (zero_method=wilcox), and Cohen's dz=mean(d)/SD(d). Tests require n≥2 and nondegenerate differences. The paired t-test uses scipy.stats.ttest_rel(test,baseline). These tests ask about **within-group stage change**, not differences in change between training groups. Their p-values are not automatically corrected across all displayed endpoints/groups.

The SEM of a paired change is SD(y−x)/√n; it is not recoverable by simply adding the two crosshair arms. Crosshair overlap is not a hypothesis test. “Significant in one group, nonsignificant in another” does not establish a group difference; Figure 3 or Figure 7 uses direct between-group change comparisons, under a different loader.

For signed means, y<x only means a numerical decrease; improvement means approaching zero. For MAE/variance, smaller values describe lower observed absolute error/model dispersion. The exported percentage below y=x should therefore not be called an improvement rate for signed means.

## Layout and outputs
Signed means and variances use separate 2×2 figures, approximately 180×170 mm. Signed axes share ±1.14M, where M is the largest absolute coordinate across the relevant task row. Nonnegative axes start at zero and add 12% headroom. Extremes are retained; symmetry does not remove compression.

Variance uses symlog with linthresh=0.01 for strength squared and 0.1 for degree squared, linscale=0.6. This changes display only. Conditional angle insets use the 85th percentile of absolute coordinates times 1.12, while the full panel retains every point. Long statistics are external tables rather than text over the data.

Outputs under results/baseline_vs_transfer_robust include subject_baseline_vs_transfer_metrics.csv, group_summary_statistics.csv, subject_training_outlier_summary.csv, publication_statistics.csv/md, figure files and METHODS.txt. Source CSVs are unchanged. Check fit_success, actual n, censor counts and raw-versus-model summaries before interpreting apparent changes; heavy-tail fitting does not guarantee a stable variance estimate.


## Current organization and verification (2026-11-14)

Source data: `data/participants/<ID>/processed_csv`; authoritative training: `data/participants/<ID>/outlier_results/labeled_csv`; configuration: `data/group_assignments.json`. Existing outputs are preserved under `results/`. New verification outputs are under `results/refactor_validation/`. Shared strict loader: `common/publication_data.py`.

59 regression tests pass. Actual publication/supplementary/baseline batches ran for all 30 participants, and the participant app ran for 01. Independent supplementary checks covered 240 stage summaries and 120 paired endpoints; all 211 read-input hashes unchanged. Original 2,523 CSVs and 210 video records remain intact. This is implementation evidence, not researcher scientific acceptance or confirmed understanding.

Historical publication outputs have 62 input-hash mismatches against current data; they are retained as historical artifacts. Pre-refactor and refactored loaders are exactly equal on current inputs. Never use old output dates as evidence of current-data validity. See `docs/maintenance/refactor_validation.json`.

Variance display uses symlog: strength linthresh=0.01, angle=0.1, linscale=0.6. Angle insets are conditional and use 85th-percentile absolute-value range times 1.12; all points remain in the main panel.

## Pinned source and callable interface

This draft explains [PR #6](https://github.com/ayyyeeeee/Billiards/pull/6), code commit `952ad2831097863cb83951b5bfcb8cf5fdc04d0e`; it is not merged-main documentation.

### plots/baseline_transfer/robust_comparison.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/baseline_transfer/robust_comparison.py)

- [`find_csv_file(subj_dir: Path, stage_prefix: str, search_subdirs: List[str])`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/baseline_transfer/robust_comparison.py#L115)
- [`detect_training_group_from_file(filepath: Path, df: pd.DataFrame)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/baseline_transfer/robust_comparison.py#L137)
- [`extract_clean_series(df: pd.DataFrame, value_col: str, outlier_col: str, is_training: bool=False)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/baseline_transfer/robust_comparison.py#L158)
- [`compute_stage_metrics(df: pd.DataFrame, is_training: bool=False)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/baseline_transfer/robust_comparison.py#L185)
- [`load_all_subjects(root_dir: Path, subject_ids: Optional[List[str]]=None)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/baseline_transfer/robust_comparison.py#L223)
- [`compute_group_summary_table(wide_df: pd.DataFrame)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/baseline_transfer/robust_comparison.py#L354)
- [`compute_shared_limits(x: np.ndarray, y: np.ndarray, zero_origin: bool=False)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/baseline_transfer/robust_comparison.py#L447)
- [`draw_paired_scatter_panel(ax: plt.Axes, df_task: pd.DataFrame, m_key: str, m_short: str, m_unit: str, zero_origin: bool, groups_to_show: List[str], panel_title: str, show_subject_ids: bool=False, shared_lims: Optional[Tuple[float, float]]=None)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/baseline_transfer/robust_comparison.py#L467)
- [`plot_overview_figure(wide_df: pd.DataFrame, measures: List[Tuple], fig_title: str, out_prefix: Path, show_subject_ids: bool=False)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/baseline_transfer/robust_comparison.py#L655)
- [`plot_by_group_grid_for_measure(wide_df: pd.DataFrame, m_tuple: Tuple, out_prefix: Path, show_subject_ids: bool=True)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/baseline_transfer/robust_comparison.py#L760)
- [`plot_by_task_3x4_grid(wide_df: pd.DataFrame, out_prefix: Path, show_subject_ids: bool=False)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/baseline_transfer/robust_comparison.py#L822)
- [`write_publication_tables(summary, out_dir)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/baseline_transfer/robust_comparison.py#L889)
- [`main()`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/baseline_transfer/robust_comparison.py#L936)

## Additional group estimators and inference
The new [[Method-Group-Estimators-and-Hierarchical-Inference]] analysis compares mean, median and trimmed-mean group points and adds a trial-level Bayesian hierarchy with direct group-change contrasts. It is a separate candidate analysis under Issue #7. It does not retroactively turn the existing arithmetic group points or marginal SEM crosshairs into Bayesian estimates.
