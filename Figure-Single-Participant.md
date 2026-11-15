| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Single-participant learning curves: separate mean and variance
## Entry points and data
Draft account of plots/participant_learning/app.py, components.py:create_component_figure and axis_views.py. The original learning_curve_tool/learning_curves.py remains a compatibility entry; desktop launching and participant-ID filenames are retained.

Baseline/test come from processed_csv; training comes exclusively from outlier_results/labeled_csv, without fallback to unlabeled training files. Training retains finite values with outlier!=1, **without an extra scored requirement** in this historical pipeline. Baseline/test use status/validity checks. This differs from the strict publication Figure2–7 selector, so counts need not agree.

Original shot positions and actual row counts are preserved: 139 or 136 rows are not padded to 140, and removed trials leave gaps rather than compressing time. Both components are independently selected and use separate units.

## Panels and marks
- a: valid individual trials, Student-t location spline and μ±model trial SD shading. Shading is not a mean CI. Excluded trials are red rug marks below the axis at axes-coordinate y=-0.018; they have no measurement y-coordinate and do not indicate perfect accuracy.
- b: model variance σ²ν/(ν−2) from the separately fitted log-scale spline, not a ten-shot sample-variance line.
- c: descriptive recorded cap rate. When no included training observations are censored, the panel is omitted and a/b occupy the full upper row.
- d–f: complete baseline versus complete immediate-test stages for three tasks, using constant Student-t location and model SD. Both components remain separate; trained versus transfer conditions are labeled.

Long a–f captions are external. If display splitting or symlog is needed, all eligible values still enter statistics; display ranges do not define exclusions.

## Outputs and commands
Under results/learning_curves: <ID>.png (240 DPI), <ID>.svg, statistics/<ID>.json, <ID>_caption.md and batch_report.json. For example: python learning_curve_tool/learning_curves.py 01-30 --root D:\experiment. IDs are positional; --all, --gui, --output and --block-size are also supported. Tk and the retained local runtime are needed for the GUI.

app.py still contains a legacy create_figure fallback with block averages and red y=0 marks. Component-aware data route to components.py; inspect the actual call path rather than assuming any matched legacy text describes current output.

## Verification
Migrated test_signed_outliers.py and verify_outputs.py are relevant. Check excluded shots do not enter fits, x positions remain original, shading/captions agree, empty censor panels disappear, and actual n is reported. Failed fits must remain explicit rather than being replaced by an attractive curve.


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
