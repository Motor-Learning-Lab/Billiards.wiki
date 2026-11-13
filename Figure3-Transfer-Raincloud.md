| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Figure 3：迁移特异性 MAE 差值雨云图
## 状态与源码
方法草案 draft；`plots/publication/raincloud.py`，由plot_publication_figures调用。核心participant_deltas、_panel_statistics、draw_raincloud。当前路径待迁移映射；研究者尚未确认。

## 分析单位与输入
输入publication loader的stage_table：participant、group、stage、task、channel、mae等字段。使用严格有限/scored/outlier!=1选择后的baseline/test摘要。按同一受试者配对，ΔMAE=MAE_test−MAE_baseline；负值意味着观测绝对误差减小。不同人数/缺失端点只按实际配对纳入；重复阶段或组别冲突不能静默聚合。

## 六格中只有四格可测
2×3、15×9英寸：行是力度/角度，列是Both/Strength/Angle任务。Angle-only未测力度，Strength-only未测角度，两格明确Not measured，不填0、不作检验。每格三组，半核密度小提琴展示分布形状，箱体为中位数/IQR，散点是一人一个差值；水平0是不变。KDE只是可视化平滑，不是Student-t拟合，n约10时形状不宜作多峰推断。

## 统计检验
对同一端点的三组个人差值做独立组单因素ANOVA，H0是三个组的平均变化相等；不是比较每组pre/post独立样本。df_between=2，df_within=N−3。Levene中位数版本检验方差齐性，导出诊断；**代码不会因Levene显著自动切换Welch或Games–Howell。**

四个可测端点的omnibus p进行Holm校正；Tukey HSD使用statsmodels.pairwise_tukeyhsd，对每格三组两两比较调整。图星号是对应Tukey p：<.05、<.01、<.001，其余n.s.。Tukey只控制格内三比较，不等于跨四端点的全家族校正。导出的Tukey mean_difference方向为group2−group1，不能与自定义A−B混淆。

每组少于2人、无配对数据、总组内变异为0时标unavailable，记录原因；不输出伪造的p=1。

## 输出与验收
figure3_delta_mae_raincloud.png/pdf、figure3_participant_deltas.csv、figure3_statistics.csv、figure3_caption.txt，300DPI，Okabe–Ito颜色。运行统一publication入口，无需单独重读CSV。测试test_plots/publication/raincloud.py；本页未运行。检查个体散点数与n一致、两空格不出现零点、配对差符号正确、多重比较范围写清。

小样本ANOVA假定仍需审查；显著与否不是估计大小，建议结合Figure5/7的效应与区间。观察MAE包含截顶，不是潜在真实误差均值。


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
