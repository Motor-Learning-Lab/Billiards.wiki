| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Figure 3: transfer-specific MAE-change rainclouds
## Input and pairing
Draft account of plots/publication/raincloud.py, called by the publication entry. participant_deltas, _panel_statistics and draw_raincloud consume the strict loader's stage table. Each participant's ΔMAE=MAE_test−MAE_baseline; negative means smaller recorded absolute error. Pairing is within participant/task/channel, with actual available pairs. Duplicate stages or group conflicts are rejected rather than averaged.

## Six panels, four measured endpoints
The15×9-inch2×3 layout uses strength/angle rows and Both/Strength/Angle task columns. Strength in Angle-only and angle in Strength-only are not measured; their panels contain no synthetic zero points or tests. Half KDE violins describe shape, boxes show median/IQR, and jittered dots each represent one participant. The zero line means unchanged MAE. KDE is visual smoothing, not a Student-t model; approximately ten observations do not establish multimodality.

## Tests and multiplicity
One-way independent-group ANOVA compares the three groups' participant change scores, df_between=2 and df_within=N−3. It does not treat pre/post trials as independent samples. Median-centered Levene diagnostics are exported. **The implementation does not automatically switch to Welch/Games–Howell when Levene is significant.**

Omnibus p-values receive Holm adjustment across the four measured endpoints. statsmodels.pairwise_tukeyhsd supplies three pairwise comparisons within each panel. Stars use Tukey p<.05/.01/.001, otherwise n.s. Tukey adjustment is within panel, not across all panels. Exported Tukey mean_difference is group2−group1, which must not be confused with Figure7's explicitly ordered A−B.

Fewer than two participants in any group, no pairs or zero total within-group variation produces unavailable with a reason, not fabricated p=1.

## Outputs and checks
figure3_delta_mae_raincloud.png/pdf, figure3_participant_deltas.csv, figure3_statistics.csv and figure3_caption.txt. PNG300DPI, Okabe–Ito colors. Use the unified publication command. Tests: migrated test_publication_raincloud.py.

Verify point counts, empty unmeasured cells, pairing, direction and adjustment scope. Small-sample distribution/equal-variance assumptions remain important. Effect sizes and uncertainty in Figures5/7 complement tests; observed MAE with caps is not latent uncensored mean error.


## Current organization and verification (2026-11-14)

Source data: `data/participants/<ID>/processed_csv`; authoritative training: `data/participants/<ID>/outlier_results/labeled_csv`; configuration: `data/group_assignments.json`. Existing outputs are preserved under `results/`. New verification outputs are under `results/refactor_validation/`. Shared strict loader: `common/publication_data.py`.

59 regression tests pass. Actual publication/supplementary/baseline batches ran for all 30 participants, and the participant app ran for 01. Independent supplementary checks covered 240 stage summaries and 120 paired endpoints; all 211 read-input hashes unchanged. Original 2,523 CSVs and 210 video records remain intact. This is implementation evidence, not researcher scientific acceptance or confirmed understanding.

Historical publication outputs have 62 input-hash mismatches against current data; they are retained as historical artifacts. Pre-refactor and refactored loaders are exactly equal on current inputs. Never use old output dates as evidence of current-data validity. See `docs/maintenance/refactor_validation.json`.

## Pinned source and callable interface

This draft explains [PR #6](https://github.com/ayyyeeeee/Billiards/pull/6), code commit `952ad2831097863cb83951b5bfcb8cf5fdc04d0e`; it is not merged-main documentation.

### plots/publication/raincloud.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/raincloud.py)

- [`participant_deltas(stage_table)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/raincloud.py#L27)
- [`draw_raincloud(stage_table: pd.DataFrame, out: Path)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/raincloud.py#L98)
