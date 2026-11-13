| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# 单受试者学习曲线：逐球均值与方差分离
## 状态与入口
方法草案 draft；入口 `plots/participant_learning/app.py`，主要绘图 `plots/participant_learning/components.py:create_component_figure`，坐标辅助 `plots/participant_learning/axis_views.py`。本页指当前分支实现，重构前路径待映射；保留桌面启动器与受试者ID文件名。

## 数据与过滤
baseline/test来自processed_csv；training只来自outlier_results/labeled_csv，不回退无标签训练CSV。三任务和两分量分别识别。训练保留有限测量且标签不是1；**该旧分支训练规则不额外要求scored，与publication Figure2–7严格scored规则不同**。baseline/test按状态/有效性读取，不能假定两套分析的n完全相同。

保留原shot位置与实际记录数，139或136行不补到140；废球排除后留下空位，不压缩时间轴。Both分量独立选择，不能将角度度数与力度原单位混合。

## 面板与图形含义
- a：原始有效点；Student-t位置样条；阴影为μ±模型trial SD，不是均值CI。人工废球用轴外红色rug标出shot，采用轴坐标y=-0.018，无测量y坐标，绝不表示零误差。
- b：独立log尺度样条导出的模型方差σ²ν/(ν−2)，不是10球样本方差折线。
- c：记录截顶率的描述图。没有纳入训练的删失观测时隐藏该面板，将上排空间交给a、b；角度没有删失时不会强行保留全零图。
- d–f：三任务完整baseline与完整test阶段对比；使用阶段常量t位置与模型SD。训练任务与迁移任务明确标注；Both拆分量独立纵轴。

长图注外置为<ID>_caption.md，图本身保留必要轴标/图例。若极端值触发分轴，数据仍参与拟合，不能把显示范围误当剔除规则。

## 输出、运行与故障
批处理输出<ID>.png、<ID>.svg、statistics/<ID>.json、外置图注及batch_report.json，默认learning_curves目录。命令入口支持--root、IDs as positional arguments、--output和--block-size（以实际--help为准），GUI继续调用同一核心。运行要求Tk环境；迁移需保持桌面启动路径有效。

learning_curves.py仍有旧create_figure路径：包含10球均值和y=0红点。因此审查应确认实际调用进入component_figures；不能只检索到旧函数就认定新图仍用旧算法，也不能删除旧函数而不检查兼容调用。

## 验证
相关测试 `learning_curve_tool/test_signed_outliers.py`、`verify_outputs.py`；本页未执行。验收应核对废球不进入拟合、shot不重编号、图注SD含义一致、无删失时布局扩展以及每位实际n。模型拟合失败应见消息，不能以漂亮曲线替代失败证据。


## Current organization and verification (2026-11-14)

Source data: `data/participants/<ID>/processed_csv`; authoritative training: `data/participants/<ID>/outlier_results/labeled_csv`; configuration: `data/group_assignments.json`. Existing outputs are preserved under `results/`. New verification outputs are under `results/refactor_validation/`. Shared strict loader: `common/publication_data.py`.

59 regression tests pass. Actual publication/supplementary/baseline batches ran for all 30 participants, and the participant app ran for 01. Independent supplementary checks covered 240 stage summaries and 120 paired endpoints; all 211 read-input hashes unchanged. Original 2,523 CSVs and 210 video records remain intact. This is implementation evidence, not researcher scientific acceptance or confirmed understanding.

Historical publication outputs have 62 input-hash mismatches against current data; they are retained as historical artifacts. Pre-refactor and refactored loaders are exactly equal on current inputs. Never use old output dates as evidence of current-data validity. See `docs/maintenance/refactor_validation.json`.

Actual invocation: `python -m plots.participant_learning.app 01 --output results/my_participant_run`. PNG output is 240 DPI; statistics JSON is `statistics/01.json`. GUI needs Tk; CLI does not open the GUI.

## Pinned source and callable interface

This draft explains [PR #6](https://github.com/ayyyeeeee/Billiards/pull/6), code commit `952ad2831097863cb83951b5bfcb8cf5fdc04d0e`; it is not merged-main documentation.

### plots/participant_learning/app.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py)

- [`Series()`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L49)
- [`Participant()`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L64)
- [`normalize_id(value: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L72)
- [`parse_ids(value: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L78)
- [`locate_folder(root: Path, identifier: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L99)
- [`csv_folder(folder: Path)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L109)
- [`discover_ids(root: Path)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L120)
- [`load_series(path: Path, stage: str, condition: str, metric: str | None=None, exclude_outliers: bool=True)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L184)
- [`load_participant(root: Path, identifier: str, legacy: bool=False)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L266)
- [`blocks(series: Series, size: int)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L304)
- [`unit_label(series: Series)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L324)
- [`panel(ax, letter: str, title: str)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L330)
- [`bounds(ax, values)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L336)
- [`plain_block(block)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L344)
- [`create_figure(participant: Participant, size: int=10)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L348)
- [`process_one(root: Path, identifier: str, output: Path, size: int=10)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L492)
- [`run_batch(root: Path, identifiers: list[str], output: Path, size: int=10, report: Callable[[str], None]=print)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L513)
- [`launch_gui()`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L532)
- [`main()`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/app.py#L656)
### plots/participant_learning/components.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/components.py)

- [`create_component_figure(p, size, core)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/components.py#L15)
### plots/participant_learning/axis_views.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/axis_views.py)

- [`crosses_box(start, end, box)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/axis_views.py#L7)
- [`acquisition_view(ax, shots, values, means, points, color)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/participant_learning/axis_views.py#L21)
