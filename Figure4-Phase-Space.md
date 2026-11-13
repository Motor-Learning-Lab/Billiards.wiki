| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Figure 4：二维参与者状态与协方差椭圆
## 状态与实现
方法草案 draft；`plots/publication/phase_space.py` 的ellipse_geometry、draw_phase_space，由publication loader供数。路径待重构映射。不是已确认的解耦机制证据。

## 每个点是什么
只使用Both-task的baseline/test。每阶段先取力度与角度**同一行均有效**的试次，再计算各人的带符号二维均值。输入每人必须一对pre/post，组别一致，有限值；每组至少3人。点不是单次击球，椭圆不是个人动作噪声。

力度与角度量纲不同，分别除以所有受试者baseline阶段个人均值的样本SD：x=angle/s_angle，y=strength/s_strength。没有减去组均值，原点仍为靶心。尺度跨组/阶段相同；原单位坐标同时导出。

## 椭圆算法
对每组/阶段二维个人均值计算样本协方差Σ（ddof=1），特征分解Σ=VΛVᵀ，半轴r_j=√(χ²_2,.95 λ_j)。面积=πr_1r_2，中心=参与者均值。这里是**95%正态参考分布轮廓**，不是组均值95%置信区间；没有除以n，也没有Hotelling有限样本修正。

面积变化率=100×(Area_post/Area_pre−1)，baseline面积0时比例不可定义。中心箭头=post中心−pre中心，并导出各轴中心变化、中心距离、方差比。坐标统一对称且equal aspect，范围包含全部点和旋转椭圆的轴向外沿，额外10%留白。

## 版面与产物
15×5英寸，1×3三组；pre灰色、post组颜色，个体配对细线说明转移，箭头表示组中心变化。输出figure4_phase_space.png/pdf及_coordinates.csv、_summary.csv、_caption.txt。CSV保留原尺度和标准化尺度，便于审查归一化。

## 可以与不可以推断什么
双向/单向收缩是待观察假说，代码不保证它发生。baseline约10球、post约30球，个人均值估计精度不同，椭圆变小可能部分源于后测平均了更多击球。协方差还受参与者差异、测量误差和相关性影响；不能仅靠椭圆形状“证明”独立控制机制。需进一步试次层模型或匹配试次数敏感性分析，不能改图使之符合假说。

## 验证
test_plots/publication/phase_space.py验证几何和输入结构；本页未运行。审查轴单位、共同归一化分母、同人配对、joint-valid规则、面积退化情况。图片上的95%必须带distribution/covariance contour语义，避免误写mean CI。


## Current organization and verification (2026-11-14)

Source data: `data/participants/<ID>/processed_csv`; authoritative training: `data/participants/<ID>/outlier_results/labeled_csv`; configuration: `data/group_assignments.json`. Existing outputs are preserved under `results/`. New verification outputs are under `results/refactor_validation/`. Shared strict loader: `common/publication_data.py`.

59 regression tests pass. Actual publication/supplementary/baseline batches ran for all 30 participants, and the participant app ran for 01. Independent supplementary checks covered 240 stage summaries and 120 paired endpoints; all 211 read-input hashes unchanged. Original 2,523 CSVs and 210 video records remain intact. This is implementation evidence, not researcher scientific acceptance or confirmed understanding.

Historical publication outputs have 62 input-hash mismatches against current data; they are retained as historical artifacts. Pre-refactor and refactored loaders are exactly equal on current inputs. Never use old output dates as evidence of current-data validity. See `docs/maintenance/refactor_validation.json`.

## Pinned source and callable interface

This draft explains [PR #6](https://github.com/ayyyeeeee/Billiards/pull/6), code commit `952ad2831097863cb83951b5bfcb8cf5fdc04d0e`; it is not merged-main documentation.

### plots/publication/phase_space.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/phase_space.py)

- [`ellipse_geometry(points)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/phase_space.py#L24)
- [`draw_phase_space(pairs: pd.DataFrame, out: Path)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/phase_space.py#L50)
