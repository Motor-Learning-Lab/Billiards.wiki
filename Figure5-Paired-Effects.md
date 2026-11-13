| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Figure 5：配对 MAE 改变量与 bootstrap 区间
## 状态与入口
方法草案 draft；`plots/supplementary/batch.py` 的paired_metrics、bootstrap_mean、draw_estimation。重构前路径待映射。来源/分组选用publication loader规则，未改变原CSV。

## 计算单位
四端点为Both力度/角度、Strength力度、Angle角度。每个受试者分别计算有效baseline/test的MAE，先作Δ_i=post_i−pre_i，再在组内等权取均值。两阶段至少各1个有效分数；缺失配对保留缺失状态，不补零。每人球数不同不会令球数多者权重更高。

## 区间算法
对个人差值向量作BCa非参数bootstrap，默认9999次，随机种子20261108。重抽样单位是受试者差值，已经包含pre/post配对；scipy.bootstrap中的paired=False不代表拆散原始配对，因为输入已经是每人一个Δ。

n<3时返回insufficient_n，估计/区间均为NaN；常数样本返回零宽constant_sample区间；BCa非有限时用同次bootstrap分布的2.5%/97.5%分位数并记录percentile_fallback，不隐瞒退化。不能把fallback都称为BCa。

## 图形语义
2×2、12×8英寸。小空心点为每人变化，抖动只改变显示位置（固定seed42），菱形为组平均变化，线为95%区间，0表示无变化。同一量纲行共享范围；负值表示较小MAE。组颜色沿用Both深蓝、Strength朱红、Angle青绿。

这些是探索性逐项95%区间，没有Tukey或全家族校正；不是Figure3星号的可互换结果。组内区间跨不跨0，不回答两组效果是否不同，应看Figure7直接差值。

## 输出、运行与核验
统一命令python -m plots.supplementary.batch --root D:\experiment\data\participants --resamples 9999 --seed 20261108。输出figure5_paired_effects.png/pdf/_caption.txt、participant_paired_metrics.csv、paired_effect_statistics.csv、run_manifest.json、source_hashes.json、README_RESULTS.md。路径在重构后替换；脚本拒绝在受试者目录写输出。

test_supplementary_analyses.py与verify_supplementary_analyses.py提供公式/来源/产物检查；本页未运行。需要核对配对唯一性、n、标签排除与置信区间method。观测截顶值保留，因此这是实际记录分数的改变量，不能称删失校正后的潜在改善。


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
### plots/supplementary/paired_effects.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/paired_effects.py)

- [`draw_estimation(paired, table, out)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/paired_effects.py#L13)
