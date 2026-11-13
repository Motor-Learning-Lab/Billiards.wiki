| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Figure 6：观测 MSE 的偏差平方与方差分解
## 状态与来源
方法草案 draft；`plots/supplementary/batch.py` 的paired_metrics、summarize、draw_decomposition。重构前路径待映射，基于publication严格选择的baseline/test，研究者理解待确认。

## 要回答的问题
绝对误差变小可能同时涉及系统偏差与试次离散程度。这张图用平方误差的精确代数分解描述两者贡献，不能把它与MAE相加，也不能把它自动命名为神经噪声分解。

## 精确公式
对每位、每阶段的n个有效带符号误差：
MSE=(1/n)Σy_i²=ȳ²+(1/n)Σ(y_i−ȳ)²。
源码保存样本SD s（ddof=1），因此variance=s²(n−1)/n，bias_squared=ȳ²，两者和为mse。阶段差均为post−pre，故ΔMSE=Δbias_squared+Δvariance。任一阶段n<2，不参加该分解。

组内先计算个人差值，再等权平均；不能先把30人的所有击球合并后分解，否则混入参与者间偏差。绘图两组成分条和总MSE菱形遵守加和关系，MSE菱形区间来自个人ΔMSE的bootstrap，不是相加两个CI端点。

## 有限样本敏感性
同时导出corrected_bias_squared=ȳ²−s²/n和sample_variance=s²，仍精确相加为观测MSE。这种偏差校正依赖iid解释，corrected_bias_squared可能负值，程序保留它，不截为0。它只是对有限样本均值估计噪声的敏感性分解，不代表真实偏差平方可以为负。baseline/test有效n不同，正是需要报告该敏感性的原因。

## 显示和产物
四实测端点2×2；力度单位平方与deg²分开，各面板按实际范围绘制并明示范围不同。输出figure6_error_decomposition.png/pdf/_caption.txt、component_statistics.csv以及共享participant_paired_metrics.csv。bootstrap与Figure5同为9999次/固定seed/BCa及记录的退化处理。

## 限制与验证
记录截顶会压缩观测方差，序列相关会影响有限n校正；未拟合Student-t潜在方差。没有为得到“噪声减小”再剔除极值。核验应从原始有效试次直接算mean(y²)，检查两种分解逐人逐阶段等式和组差之和。verify_supplementary_analyses.py执行此类独立检查；本页未运行。测试入口test_supplementary_analyses.py。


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
