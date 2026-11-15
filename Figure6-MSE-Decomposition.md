| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Figure 6: observed MSE decomposition
## Purpose and implementation
Draft account of plots/supplementary/decomposition.py and shared statistics.py, using strict publication baseline/test selection. This figure separates systematic signed bias and dispersion in squared error. It does not decompose MAE or directly identify neural motor noise.

## Exact identity
For n valid signed errors in one participant/stage:
MSE=(1/n)Σy_i²=mean(y)²+(1/n)Σ(y_i−mean(y))².
The stored sample SD s uses ddof=1, so variance=s²(n−1)/n and bias_squared=mean(y)². Their sum is mse. Stage differences are post−pre, hence ΔMSE=Δbias_squared+Δvariance. Each stage must have n≥2.

Calculate individual differences first and then average equally across participants. Pooling all trials would mix between-person bias into the decomposition. Component bars sum to the total-MSE diamond. The total interval bootstraps individual ΔMSE directly; it is not the sum of separate interval endpoints.

## Finite-sample sensitivity
Also export corrected_bias_squared=mean(y)²−s²/n and sample_variance=s². These again sum to observed MSE. The correction's interpretation assumes iid observations. Corrected squared bias may be negative and is not truncated; this is a finite-sample estimator, not a claim that a physical squared quantity is negative. Different baseline/post n motivates reporting this sensitivity.

## Outputs and limitations
Four endpoints in2×2 panels, strength-unit squared anddeg² separated, panel-dependent ranges explicitly indicated. Outputs: figure6_error_decomposition.png/pdf/_caption.txt, component_statistics.csv and shared participant_paired_metrics.csv. Bootstrap defaults and recorded fallback methods match Figure5.

Capping compresses observed variance; serial dependence affects the finite-n correction. This is not Student-t latent variance. No extra deletion is performed to obtain a noise-reduction conclusion. Independent verification recomputes mean(y²) from raw eligible trials and checks both identities per person/stage and group differences; migrated test_supplementary_analyses.py provides regression tests.


## Current organization and verification (2026-11-14)

Source data: `data/participants/<ID>/processed_csv`; authoritative training: `data/participants/<ID>/outlier_results/labeled_csv`; configuration: `data/group_assignments.json`. Existing outputs are preserved under `results/`. New verification outputs are under `results/refactor_validation/`. Shared strict loader: `common/publication_data.py`.

59 regression tests pass. Actual publication/supplementary/baseline batches ran for all 30 participants, and the participant app ran for 01. Independent supplementary checks covered 240 stage summaries and 120 paired endpoints; all 211 read-input hashes unchanged. Original 2,523 CSVs and 210 video records remain intact. This is implementation evidence, not researcher scientific acceptance or confirmed understanding.

Historical publication outputs have 62 input-hash mismatches against current data; they are retained as historical artifacts. Pre-refactor and refactored loaders are exactly equal on current inputs. Never use old output dates as evidence of current-data validity. See `docs/maintenance/refactor_validation.json`.

## Pinned source and callable interface

This draft explains [PR #6](https://github.com/ayyyeeeee/Billiards/pull/6), code commit `952ad2831097863cb83951b5bfcb8cf5fdc04d0e`; it is not merged-main documentation.

### plots/supplementary/statistics.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/statistics.py)

- [`paired_metrics(stages)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/statistics.py#L12)
- [`bootstrap_mean(values, rng, resamples=9999, other=None)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/statistics.py#L43)
- [`summarize(paired, seed=20261108, resamples=9999)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/statistics.py#L72)
### plots/supplementary/decomposition.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/decomposition.py)

- [`draw_decomposition(table, out)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/decomposition.py#L13)
