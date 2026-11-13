| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# 稳健基线—迁移散点：位置、方差与绝对误差
## 状态与源码
方法草案 draft；`plots/baseline_transfer/robust_comparison.py`，重点extract_clean_series、compute_stage_metrics、compute_shared_limits、draw_paired_scatter_panel。路径是重构前版本，待映射提交。与后来的publication Figure2–4是两套图，编号不能直接混用。

## 数据与估计量
四个实测端点：Both任务力度/角度、Strength任务力度、Angle任务角度。baseline/test从processed_csv读取有限、scored（无status时可用score_complete）且channel_valid=1的值。这里baseline/test不按历史outlier列硬删除；训练标签统计只排除1且要求有限。publication loader则在任何阶段有outlier1时排除，并严格要求status；这项规则差异应由研究者决定主分析，不能静默统一。

每人每阶段拟合ν=5、df_mean=df_scale=1的t位置—尺度模型，真删失使用尾概率。至少5个观测，失败保留NaN和消息。稳健mean/variance与raw_mean/raw_variance同时导出；MAE直接取有效记录绝对值平均，不是潜在删失模型的E|Y|。

## 排版与坐标
Signed Mean与Variance拆成两张2×2图，避免4×2狭长页；代码采用约180×170mm学术双栏尺寸。签名值坐标共用x/y范围[-1.14M,1.14M]，M为所有有限坐标的最大绝对值，因此保留极值并以零对称。该算法解决不对称，**并不消除极值压缩**；局部放大辅助观察点群，不能截去极值。

非负端点范围从0到最大值加12%余量；方差使用代码定义的显示变换，须以实际轴标签识别，不能把显示log坐标当对原数据先取log拟合。MAE角度点群提供局部放大Inset，主图保留全部范围。均值±SEM十字高于个体散点，SEM代表受试者间摘要不确定性，不是逐球SD。

## 统计与产物
每个点是一名受试者的阶段摘要，x=baseline、y=test，y=x线表示不变。有符号均值靠近零才表示偏差减小；落到线下只表示数值下降。均值与方差分开评估，不强迫结论一致。

图上长统计框移至publication_statistics.csv/md及独立表格。另导出subject_baseline_vs_transfer_metrics.csv、group_summary_statistics.csv、训练标签计数、METHODS.txt等；具体文件名以main的输出定义为准。输出目录baseline_vs_transfer_robust，不修改来源CSV。

## 验证与限制
需要核对每人的有效n、fit_success、删失数以及原始/稳健估计差异；本页未运行批处理。强烈方差极值可能仍影响组间SEM，t稳健均值也不保证所有方差估计稳定。该图是描述性阶段比较，不能单凭均值十字交叠作显著性判断。


## Current organization and verification (2026-11-14)

Source data: `data/participants/<ID>/processed_csv`; authoritative training: `data/participants/<ID>/outlier_results/labeled_csv`; configuration: `data/group_assignments.json`. Existing outputs are preserved under `results/`. New verification outputs are under `results/refactor_validation/`. Shared strict loader: `common/publication_data.py`.

59 regression tests pass. Actual publication/supplementary/baseline batches ran for all 30 participants, and the participant app ran for 01. Independent supplementary checks covered 240 stage summaries and 120 paired endpoints; all 211 read-input hashes unchanged. Original 2,523 CSVs and 210 video records remain intact. This is implementation evidence, not researcher scientific acceptance or confirmed understanding.

Historical publication outputs have 62 input-hash mismatches against current data; they are retained as historical artifacts. Pre-refactor and refactored loaders are exactly equal on current inputs. Never use old output dates as evidence of current-data validity. See `docs/maintenance/refactor_validation.json`.

Variance display uses symlog: strength linthresh=0.01, angle=0.1, linscale=0.6. Angle insets are conditional and use 85th-percentile absolute-value range times 1.12; all points remain in the main panel.

## Pinned source and callable interface

This draft explains [PR #6](https://github.com/ayyyeeeee/Billiards/pull/6), code commit `952ad2831097863cb83951b5bfcb8cf5fdc04d0e`; it is not merged-main documentation.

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
