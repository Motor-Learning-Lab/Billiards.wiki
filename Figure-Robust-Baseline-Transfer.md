| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/bivariate-t-scatter-centers |

# Baseline and post-test scatterplots with bivariate Student-t population points

## Purpose and implementation
Three figures show how participant summaries change from baseline (x) to immediate post-test (y). Each panel has one symbol per participant and a larger symbol for each training group's fitted population center. A circle denotes Both training, a square Strength training, and a triangle Angle training. Panel A measures strength in the Both task, B strength in the Strength-only task, C angle in the Both task, and D angle in the Angle-only task.

## What one small point represents
One small point shows **one participant's paired stage estimates** for the same task and channel. Each stage estimate uses the available valid shots. A participant contributes to a panel when both coordinates are finite.

Baseline/test values must be finite. Where channel_status exists, it must equal scored after lowercasing; otherwise score_complete, when present, must equal 1. Where channel_valid exists it must equal 1. Historical outlier flags do not additionally remove baseline/test observations in this pipeline. Training summaries instead retain finite values excluding outlier=1 without an additional status restriction. This differs from common/publication_data.py, which requires scored and excludes any available outlier=1. Issue #2 tracks this unresolved scientific choice.

The quantity on each axis depends on the figure.

- **Signed mean.** The fitted location μ of a constant Student-t location–scale model with ν=5, fitted separately for each participant and stage.
- **Variance.** The same model's within-person trial variance, σ²ν/(ν−2)=5σ²/3, where σ is the fitted scale.
- **Mean absolute error (MAE).** The arithmetic mean of the absolute values of that participant's valid recorded errors for the stage.

At least five valid observations are needed for a stage fit; the shared fitter also checks exact observations and identifiability. Failed fits remain unavailable with messages, without a substitute OLS estimate. Proven censoring contributes tail probabilities at the signed boundary; an uncapped prediction is not substituted as an exact measurement. Raw arithmetic mean and sample variance are exported separately from fitted parameters.

## How the population point is fitted

For each training group, task, channel and figure, use one vector per participant, $z_i=(x_i,y_i)$, with both coordinates available. Fit a bivariate Student-t distribution with fixed $\nu=5$ by maximum likelihood. Its two-dimensional location $\mu=(\mu_x,\mu_y)$ gives the coordinates of the large symbol. Its full, positive-definite $2\times2$ scatter matrix $S$ allows the two stages to be correlated. For this Student-t model the population covariance is $5S/3$. The matrix describes dispersion among paired participant summaries.

The fit updates a single weight per participant using the squared Mahalanobis distance $d_i^2=(z_i-\mu)^\mathsf{T}S^{-1}(z_i-\mu)$. At the fitted solution, $w_i=7/(5+d_i^2)$ and $\mu=\sum_i w_i z_i/\sum_i w_i$. A pair far from the fitted center relative to the shape and orientation of the cloud receives a smaller weight on **both** coordinates. All complete pairs still appear in the scatterplot. Each participant contributes one pair regardless of stage trial counts. The group model treats participant-stage estimates as observed values, conditioning on their fitted coordinates. [Bivariate density and parameter definitions in SciPy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.multivariate_t.html).

The three figures and four panels give 36 separate population fits across the three training groups. Fit and plot coordinates use the original measurement units, including squared units for variance. The variance axes use a zero-safe logarithmic display after fitting. The enlarged angle insets show the corresponding full-panel fit. The large symbols display point estimates alone. Older revisions displayed arithmetic means and marginal ±1 SEM crosshairs.

For variance and MAE, individual summaries are nonnegative. An elliptical Student-t distribution assigns probability across the real plane. Its location here summarizes the observed cloud. This support difference limits its use for predicting new variances or absolute errors.

## Paired summaries versus between-group inference
The companion table calculates each person's d_i=y_i−x_i, its mean/SD/SEM, paired t-test, Wilcoxon signed-rank test (zero_method=wilcox), and Cohen's dz=mean(d)/SD(d). Tests require n≥2 and nondegenerate differences. The paired t-test uses scipy.stats.ttest_rel(test,baseline). These tests ask about **within-group stage change**, not differences in change between training groups. Their p-values are not automatically corrected across all displayed endpoints/groups.

The distance of a fitted center above or below the identity line is a descriptive comparison. Its vertical displacement at the center's baseline coordinate is $\mu_y-\mu_x$. The paired t-test in the companion table targets the arithmetic mean of the individual differences. Figure 3 and Figure 7 use a separate loader to compare changes directly between training groups.

For signed means, y<x only means a numerical decrease; improvement means approaching zero. For MAE/variance, smaller values describe lower observed absolute error/model dispersion. The exported percentage below y=x should therefore not be called an improvement rate for signed means.

## Layout and outputs
Signed means and variances use separate 2×2 figures, approximately 180×170 mm. Signed axes share ±1.14M, where M is the largest absolute coordinate across the relevant task row. Nonnegative axes start at zero and add 12% headroom. Extremes are retained; symmetry does not remove compression.

Variance uses symlog with linthresh=0.01 for strength squared and 0.1 for degree squared, linscale=0.6. This changes display only. Conditional angle insets use the 85th percentile of absolute coordinates times 1.12, while the full panel retains every point. Long statistics are external tables rather than text over the data.

The figure outputs are in `results/baseline_vs_transfer_robust/`. The three names below identify the endpoint supplied to the population fit.

| Figure | One participant's (baseline, post-test) coordinates |
|---|---|
| [fig1a_signed_means.png](https://github.com/Motor-Learning-Lab/Billiards/blob/cf46044f9da4db344fa50af6faf06346cef91c6c/results/baseline_vs_transfer_robust/fig1a_signed_means.png) | Signed locations from the two stage fits, in strength units or degrees |
| [fig1b_variances.png](https://github.com/Motor-Learning-Lab/Billiards/blob/cf46044f9da4db344fa50af6faf06346cef91c6c/results/baseline_vs_transfer_robust/fig1b_variances.png) | Within-person trial variances from the two stage fits, in squared units |
| [fig2_supplementary_abs_errors_baseline_vs_transfer.png](https://github.com/Motor-Learning-Lab/Billiards/blob/cf46044f9da4db344fa50af6faf06346cef91c6c/results/baseline_vs_transfer_robust/fig2_supplementary_abs_errors_baseline_vs_transfer.png) | Mean absolute recorded errors at the two stages, in strength units or degrees |

`subject_baseline_vs_transfer_metrics.csv` contains the participant estimates used for the plotted points. Running the plotting entry point with `--metrics-csv` pointing to that table reproduces the figures from those estimates. `population_points.csv` gives the group fits used for the large, black-outlined symbols. The companion paired tests and arithmetic descriptive summaries are in the group and publication statistics tables.

## Reproduce and check the revised figures

Run this command in the repository root at the figure revision in [draft PR #10](https://github.com/Motor-Learning-Lab/Billiards/pull/10).

```powershell
python plot_baseline_vs_transfer.py --metrics-csv results/baseline_vs_transfer_robust/subject_baseline_vs_transfer_metrics.csv
```

All 36 fits used 10 participant pairs and converged in 24–90 expectation-maximization iterations. An independent numerical likelihood optimization gave the same centers within $2.1\times 10^{-8}$ in the reported units. The figure check matched all 360 participant markers to their saved coordinates and all 36 main-panel and 12 inset centers to the exported locations. [Population-point table](https://github.com/Motor-Learning-Lab/Billiards/blob/cf46044f9da4db344fa50af6faf06346cef91c6c/results/baseline_vs_transfer_robust/population_points.csv). [Estimator](https://github.com/Motor-Learning-Lab/Billiards/blob/cf46044f9da4db344fa50af6faf06346cef91c6c/analysis/robust/bivariate_t.py). [Plotting code](https://github.com/Motor-Learning-Lab/Billiards/blob/cf46044f9da4db344fa50af6faf06346cef91c6c/plots/baseline_transfer/robust_comparison.py).

For example, the circle in variance panel C summarizes angle measurements for participants who trained on the Both task. Its baseline coordinate is 1.548 deg² and its post-test coordinate is 0.510 deg². The point falls below the identity line, indicating a smaller fitted center for within-person angular variance at post-test in this group. A comparison with another training group requires a direct change contrast.


## Historical organization and verification (2026-11-14)

Source data: `data/participants/<ID>/processed_csv`; authoritative training: `data/participants/<ID>/outlier_results/labeled_csv`; configuration: `data/group_assignments.json`. Existing outputs are preserved under `results/`. New verification outputs are under `results/refactor_validation/`. Shared strict loader: `common/publication_data.py`.

59 regression tests pass. Actual publication/supplementary/baseline batches ran for all 30 participants, and the participant app ran for 01. Independent supplementary checks covered 240 stage summaries and 120 paired endpoints; all 211 read-input hashes unchanged. Original 2,523 CSVs and 210 video records remain intact. This is implementation evidence, not researcher scientific acceptance or confirmed understanding.

Historical publication outputs have 62 input-hash mismatches against current data; they are retained as historical artifacts. Pre-refactor and refactored loaders are exactly equal on current inputs. Never use old output dates as evidence of current-data validity. See `docs/maintenance/refactor_validation.json`.

Variance display uses symlog: strength linthresh=0.01, angle=0.1, linscale=0.6. Angle insets are conditional and use 85th-percentile absolute-value range times 1.12; all points remain in the main panel.

## Historical implementation and callable interface

The links in this section document the November 14 refactor, including the earlier arithmetic group markers. [Historical PR #6](https://github.com/Motor-Learning-Lab/Billiards/pull/6).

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
The [[Method-Group-Estimators-and-Hierarchical-Inference]] page covers a separate sensitivity analysis of arithmetic means, medians and trimmed means, as well as trial-level Bayesian estimates of group changes. The three scatterplots on this page summarize paired participant estimates with a bivariate Student-t likelihood.
