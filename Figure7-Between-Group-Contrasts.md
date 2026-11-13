| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Figure 7：直接组间迁移差异
## 状态与代码
方法草案 draft；`plots/supplementary/batch.py` 的summarize、bootstrap_mean(other=...)、draw_contrasts。重构前路径待映射；研究者未确认科学接受。

## 为什么另画这张图
“Both组有改善而Angle组不显著”不能推出两组差异。这张图直接计算两组平均个人变化之差，并给出同一个差值的区间。

## 端点与方向
继承Figure5的个人ΔMAE=post−baseline。四个实测端点分别比较Both−Strength、Both−Angle、Strength−Angle：
θ_AB=mean(Δ_A)−mean(Δ_B)。
θ<0说明A的观测MAE变化更负；通常可描述为A更有利，但需同时看两组原始Δ，避免把“两组都变差但A较少变差”写成A改善。方向与Figure3 Tukey输出group2−group1未必相同，比较CSV时必须核对标签。

## 推断
在每个组内独立重抽样受试者差值，保持组内pre/post配对，计算bootstrap组均值差；默认9999次、seed20261108。组间不是同一个受试者，不能强行pair两组。BCa、常数区间、n<3与percentile fallback规则同Figure5，并输出method与双方n。

95%区间逐项计算，未对4端点×3比较整体校正，也不是Tukey校正区间；不能给这张图附“经多重比较控制”的结论。随机分组之外的混杂和baseline测量误差也不由bootstrap解决。

## 图形和输出
四端点2×2，横坐标为组间变化差，0线为无组间差异，黑色点线避免把某一比较误认成单组均值。各行同量纲范围一致。输出figure7_group_contrasts.png/pdf/_caption.txt与group_contrast_statistics.csv，所有图共用source_hashes.json及run_manifest.json。

## 运行与验证
统一运行plots/supplementary/batch.py，勿单独手填统计数。test_supplementary_analyses.py检查contrast方向和配对计算；verify_supplementary_analyses.py复核源摘要及产物。本文未执行测试，不替代本次重构验证记录。需要核对contrast标签、实际n和CI方法；解释时结合Figure3的假设检验以及Figure5组内变化，避免只选择显著结果。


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
