| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Figure 7: direct between-group transfer contrasts
## Purpose and implementation
Draft account of plots/supplementary/group_contrasts.py and shared statistics.py:summarize/bootstrap_mean(other=...). A significant change in one group and nonsignificant change in another is not itself evidence of a group difference. This plot estimates that difference directly.

## Direction
For each of four endpoints, use participant ΔMAE=post−baseline and compare Both−Strength, Both−Angle and Strength−Angle:
θ_AB=mean(Δ_A)−mean(Δ_B).
Negative means A's observed change is more favorable relative to B. Inspect both group changes: “both worsened, A less” must not be called A's absolute improvement. Figure3's Tukey group2−group1 convention can differ; always read labels.

## Inference
Resample participant changes independently within each group, keeping each person's pre/post pairing embedded in their change score. Different groups are not paired participants. Defaults are9999 draws, seed20261108 and BCa. Constant intervals, n<3 and percentile fallback behavior match Figure5, with method and both sample counts exported.

Intervals are pointwise95%, not adjusted across4×3 comparisons and not Tukey intervals. Bootstrap does not resolve confounding or baseline measurement error.

## Display, outputs and validation
Four2×2 endpoints, horizontal axis showing the between-group change difference and a zero reference. Neutral black point/interval marks prevent confusion with a single group mean; same-unit rows share limits. Outputs: figure7_group_contrasts.png/pdf/_caption.txt and group_contrast_statistics.csv, with shared hashes/run manifest.

Run the supplementary batch rather than manually entering statistics. Migrated tests check contrast direction and pairing; independent verification checks source summaries and outputs. Interpret together with Figure3's tests and Figure5's within-group changes, not by selecting only favorable intervals.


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
### plots/supplementary/group_contrasts.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/group_contrasts.py)

- [`draw_contrasts(table, out)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/group_contrasts.py#L13)
