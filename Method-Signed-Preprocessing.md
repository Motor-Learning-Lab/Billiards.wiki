| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# 有符号分数预处理（历史生成过程）
## 页面状态与证据
- 类型：方法草案；状态：draft，等待研究者核对；不是已合并 main 的代码说明。
- 代码：`processing/preprocess/signed_values.py`，重点 `apply_strength_sign_and_fill`、`apply_angle_sign_and_fill`、`process_single_csv`。
- 本页记录重构前路径；发布时应映射新路径和具体提交。2026-11-14 已阅读实现，未重跑数据生成。

## 目的与数据流
从各受试者 `MOLT4_results/csv/*.csv` 读取上游追踪结果，为力度与角度恢复方向，生成 `processed_csv/<原名>.csv`。程序根据文件名/表内模式识别 strength、angle、both，只处理相应测量分量。力度保留原记录单位，角度保留度数；两者不混为同一量纲。

力度符号依据终点相对目标直线的位置：目标线一侧取正，另一侧取负；角度符号依据球位置相对台面中心的位置：左负右正。方向约定取决于实验坐标系，正负不是好坏。接近零的绝对误差才表示更接近目标，负向均值变化不必然是改善。

## 核心算法与缺失值
1. 校准目标平面/直线，估计台面中心横坐标。
2. 对已有幅值取绝对值，再按几何方向赋符号，避免原始方向与新方向重复相乘。
3. 力度缺失时尝试 strength_unconfirmed_estimate、strength_uncapped、uncapped_value，再尝试几何距离；角度缺失时尝试 angle_uncapped、angle_raw_degrees、uncapped_value。
4. 汇总有限分数的均值与样本方差（ddof=1）。默认 SUMMARY_OUTPUT_MODE="columns"：四个汇总字段只在首行填值，不增加试次行。可选 rows/both 会追加 mean、variance 行，因此不符合后续“每行一击球”的默认数据契约。

这些回填有估计性质，不能把回填结果自动解释为实际测量。程序不等价于后续严格 scored 的分析选择器；统计时必须重新检查对应通道状态。

## 输出与运行边界
输出 UTF-8 BOM CSV；更新 strength_value/angle_value，并加入 strength_mean、strength_variance、angle_mean、angle_variance。其余字段随表保留。变量 BACKUP_REL_PATH 实际为 processed_csv，并非另建安全备份。

**当前实验的 processed_csv 已被定义为只读源。本脚本直接写该目录，故只能作为历史来源说明，不能直接重跑当前受试者目录。** 若未来需要重建，应另行设计显式输出目录并核对原始来源、坐标与逐文件哈希，不能以清理任务覆盖现有 CSV。本文没有执行它。

## 验证与研究解释
应检查正负方向与已知左右/远近样例对应，确认未凭文件名重新分组，默认列模式行数不变。后续图表使用单独重算的有效行统计，不依赖首行摘要列。历史补值、截顶与坐标校准误差都属于来源不确定性，不能通过平滑曲线“消除”。


## Current organization and verification (2026-11-14)

Source data: `data/participants/<ID>/processed_csv`; authoritative training: `data/participants/<ID>/outlier_results/labeled_csv`; configuration: `data/group_assignments.json`. Existing outputs are preserved under `results/`. New verification outputs are under `results/refactor_validation/`. Shared strict loader: `common/publication_data.py`.

59 regression tests pass. Actual publication/supplementary/baseline batches ran for all 30 participants, and the participant app ran for 01. Independent supplementary checks covered 240 stage summaries and 120 paired endpoints; all 211 read-input hashes unchanged. Original 2,523 CSVs and 210 video records remain intact. This is implementation evidence, not researcher scientific acceptance or confirmed understanding.

Historical publication outputs have 62 input-hash mismatches against current data; they are retained as historical artifacts. Pre-refactor and refactored loaders are exactly equal on current inputs. Never use old output dates as evidence of current-data validity. See `docs/maintenance/refactor_validation.json`.

## Pinned source and callable interface

This draft explains [PR #6](https://github.com/ayyyeeeee/Billiards/pull/6), code commit `952ad2831097863cb83951b5bfcb8cf5fdc04d0e`; it is not merged-main documentation.

### processing/preprocess/signed_values.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py)

- [`detect_file_mode(filepath: Path, df: pd.DataFrame)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L63)
- [`calibrate_strength_plane(df: pd.DataFrame)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L85)
- [`estimate_center_x(df: pd.DataFrame)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L155)
- [`apply_strength_sign_and_fill(df: pd.DataFrame)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L189)
- [`apply_angle_sign_and_fill(df: pd.DataFrame)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L264)
- [`process_single_csv(src_file: Path, dst_file: Path)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L319)
- [`parse_folder_selection(user_input: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L396)
- [`process_experiment_folders(folder_ids: list[str], base_dir: Path=BASE_DIR)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/processing/preprocess/signed_values.py#L420)
