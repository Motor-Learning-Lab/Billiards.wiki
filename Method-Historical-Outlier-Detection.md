| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# 历史异常值标记：样条回归的外部学生化残差
## 状态与来源
方法草案 draft；代码 `processing/outlier_labeling/batch.py`，重构前路径待映射。尚未代表研究者确认。2026-11-14 读取实现；本次未重新生成标记。
## 输入与选择
自动发现各受试者 processed_csv 中训练文件，识别三种训练模式。每个分量独立判断：有限值、scored 状态，以及存在时的 score_complete、channel_valid 条件；历史 needs-review 字段不再用来排除人工已复核的数据。源 CSV 只读，原始行与字段不删除。

## 算法
至少15个合格观测才拟合。以 shot 为自变量，三次 B 样条（初始自由度6，小样本时限制维数）进行普通最小二乘回归。计算外部学生化残差，即用删除该观测后的残差方差标准化该观测残差，再使用相应 t 尾概率作双侧检验。对同一分量合格观测的 p 值做 Bonferroni 校正，校正 p<0.05 标记1。

**这是OLS回归后的 t 残差检验，不是 Student-t 观测似然。** 蓝色趋势线也不等于新的稳健位置—尺度模型。不能因图例出现 spline/t 就认为采用了导师要求的厚尾似然。

## 标记语义
strength_outlier 与 angle_outlier 紧邻对应 value 列插入，只写整数0或1。1表示检测标记；0表示未标记，包含未检验/样本不足/检验未定义的行，并不等于数据通过全部质量检查。两通道分别标记，不能因一通道1就删除另一通道有效值。历史 needs-review 第三类被取消，不再产生空白或字符串 nan 标记。

## 输出与风险
输出到 outlier_results/labeled_csv/*_outlier_labeled.csv；报告在 reports，诊断图在 plots，日志单独保存。源数据哈希用于确认输入未改变。标签CSV保留源表行数和字符串内容，编码 utf-8-sig。

当前这些标签已经过人工处理，并作为训练排除依据。重新运行旧检测器可能覆盖人工标签，因此此页提供可追溯解释，不推荐自动重跑。新稳健模型不会重新定义人工废球，也不会为了使效应显著而增加剔除。

## 验证入口
`tools/outlier_batch/test_outlier_batch.py` 覆盖输出与资格选择；本页未运行测试。需要区分代码验证、当前输入哈希验证、研究者接受检测策略三个状态。该策略假设残差模型合理，序列相关、异方差和边界截顶均可能影响外部学生化检验的校准；因此后来的位置—尺度模型另设独立模块。


## Current organization and verification (2026-11-14)

Source data: `data/participants/<ID>/processed_csv`; authoritative training: `data/participants/<ID>/outlier_results/labeled_csv`; configuration: `data/group_assignments.json`. Existing outputs are preserved under `results/`. New verification outputs are under `results/refactor_validation/`. Shared strict loader: `common/publication_data.py`.

59 regression tests pass. Actual publication/supplementary/baseline batches ran for all 30 participants, and the participant app ran for 01. Independent supplementary checks covered 240 stage summaries and 120 paired endpoints; all 211 read-input hashes unchanged. Original 2,523 CSVs and 210 video records remain intact. This is implementation evidence, not researcher scientific acceptance or confirmed understanding.

Historical publication outputs have 62 input-hash mismatches against current data; they are retained as historical artifacts. Pre-refactor and refactored loaders are exactly equal on current inputs. Never use old output dates as evidence of current-data validity. See `docs/maintenance/refactor_validation.json`.

## Pinned source and callable interface

This draft explains [PR #6](https://github.com/ayyyeeeee/Billiards/pull/6), code commit `952ad2831097863cb83951b5bfcb8cf5fdc04d0e`; it is not merged-main documentation.

### processing/outlier_labeling/batch.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py)

- [`sha256_of_file(path: Path)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L84)
- [`parse_participant_ids(raw: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L95)
- [`find_training_csvs(pid: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L123)
- [`detect_training_mode(filename: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L134)
- [`build_eligibility_mask(df: pd.DataFrame, channel: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L191)
- [`OutlierResult()`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L201)
- [`insert_outlier_columns(df: pd.DataFrame, angle_result: OutlierResult, strength_result: OutlierResult)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L405)
- [`write_report(report_dir: Path, csv_name: str, pid: str, mode: str, n_total: int, angle_res: OutlierResult, strength_res: OutlierResult)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L457)
- [`write_summary(report_dir: Path, pid: str, file_results: list[dict])`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L522)
- [`plot_channel(df: pd.DataFrame, res: OutlierResult, plot_dir: Path, csv_stem: str, pid: str, mode: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L565)
- [`process_csv(csv_path: Path, pid: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L656)
- [`process_participant(pid: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L726)
- [`main()`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/outlier_labeling/batch.py#L773)
