| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Figure 2：组水平标准化学习动力学
## 状态与来源
方法草案 draft；`plots/publication/dynamics.py` 的select_values、load_data、participant_indices、fit_decay、draw_learning。代码路径待目录迁移映射；尚未确认研究者理解。

## 输入与严格选择
group_assignments.json只选01–30，检查三组各10人及训练文件模式一致。baseline/test来自processed_csv，training来自labeled_csv；训练要求对应outlier列。有限值且通道status去空格/小写后等于scored；任何已有outlier列数值1均排除。每种来源必须唯一，缺文件/重复文件不静默取第一个。

训练以原始shot 1–10、11–20…131–140划14块。shot必须唯一整数且在1–140；缺球与废球留洞，不重编号。每块MAE需至少1个有效值，样本SD需至少2个。

## 可比性与计算
对受试者i、通道c，使用同任务baseline的RMS：r_ic=√mean(y_baseline²)。分别计算训练块MAE/r_ic及样本SD/r_ic，分母必须为正。Both组取两分量标准化指标等权平均，任一分量缺失则该指标缺失；其余组使用训练通道。避免将度数和力度原单位直接加总。

每块先得到个人指标，再计算组均值与受试者间SEM=s/√n；参与人数随块导出，不按有效球多寡给人加权。阴影Mean±SEM，不是trial SD或95%CI。

## 指数拟合
非线性最小二乘拟合组块均值 y=A exp(−t/τ)+C，t是block。约束A≥0、0.05≤τ≤200、C≥0，至少5个有限块。只显示可辨识拟合：A>0.05×平均值、0.5≤τ≤实际块跨度、协方差标准误有限、SE(τ)<2τ、R²>0。其余标decay not identifiable，不把优化器边界当学习速度。14块不足以稳妥支持双指数，因此只用单指数。

**这张图使用10球经验摘要和指数拟合，未用Student-t似然或删失模型。** 与单受试者t样条是不同目标。平滑虚线不替代原折线；记录截顶值仍按观测分数统计。

## 输出与解释
12×5英寸，1×2面板，PNG300DPI/PDF；figure2_learning_dynamics及participant_block_indices、group_blocks、decay_fits CSV，另外输出training_channel_blocks、selection_audit、source_hashes、METHODS.md。Both深蓝、Strength朱红、Angle青绿。

这是不同训练模式的“标准化训练任务指标”，不是同端点疗效的直接组间比较。块序列相关，curve_fit协方差SE仅数值诊断，不是有效总体学习率CI。SD降低可能受截顶、有效样本构成和随机波动影响，不能声称内部运动噪声被消除。

## 运行与验证
当前命令：python -m plots.publication.dynamics --root D:\experiment\data\participants（新路径待替换）。测试入口test_publication_figures.py；源哈希前后比较保护CSV。本页核对了实现，未重跑图。


## Current organization and verification (2026-11-14)

Source data: `data/participants/<ID>/processed_csv`; authoritative training: `data/participants/<ID>/outlier_results/labeled_csv`; configuration: `data/group_assignments.json`. Existing outputs are preserved under `results/`. New verification outputs are under `results/refactor_validation/`. Shared strict loader: `common/publication_data.py`.

59 regression tests pass. Actual publication/supplementary/baseline batches ran for all 30 participants, and the participant app ran for 01. Independent supplementary checks covered 240 stage summaries and 120 paired endpoints; all 211 read-input hashes unchanged. Original 2,523 CSVs and 210 video records remain intact. This is implementation evidence, not researcher scientific acceptance or confirmed understanding.

Historical publication outputs have 62 input-hash mismatches against current data; they are retained as historical artifacts. Pre-refactor and refactored loaders are exactly equal on current inputs. Never use old output dates as evidence of current-data validity. See `docs/maintenance/refactor_validation.json`.

## Pinned source and callable interface

This draft explains [PR #6](https://github.com/ayyyeeeee/Billiards/pull/6), code commit `952ad2831097863cb83951b5bfcb8cf5fdc04d0e`; it is not merged-main documentation.

### common/publication_data.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/common/publication_data.py)

- [`select_values(df, channel, training=False)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/common/publication_data.py#L16)
- [`discover(root, participant)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/common/publication_data.py#L30)
- [`load_data(root)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/common/publication_data.py#L50)
### plots/publication/dynamics.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/dynamics.py)

- [`participant_indices(blocks)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/dynamics.py#L24)
- [`decay(t, amplitude, tau, asymptote)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/dynamics.py#L35)
- [`fit_decay(x, y)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/dynamics.py#L39)
- [`draw_learning(blocks, out)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/dynamics.py#L65)
- [`main()`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/publication/dynamics.py#L120)
