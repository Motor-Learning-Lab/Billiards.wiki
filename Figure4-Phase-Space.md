| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Figure 4: participant phase space and covariance ellipses
## Input and meaning of a point
Draft account of plots/publication/phase_space.py: ellipse_geometry and draw_phase_space. Only Both-task baseline/test is used. Within each stage, a participant's two signed means are computed from trials jointly valid for strength and angle. Input requires exactly one finite pre/post pair per participant in a consistent group, and at least three participants per group.

Each point is a participant mean, not an individual trial. Coordinates are divided by the pooled baseline SD of participant means for their respective channel: x=angle/s_angle,y=strength/s_strength. No mean is subtracted, so zero remains the target. Common denominators span all groups and both stages; raw-unit coordinates are also exported.

## Ellipse construction
For each group/stage, sample covariance Σ (ddof=1) is decomposed into eigenvalues λ_j and eigenvectors. Semi-axes are r_j=√(χ²_2,.95 λ_j); area=πr_1r_2; center is the participant mean.

This is a **95% normal-reference distribution contour**, not a95%CI for the group mean and not within-person trial noise. There is no division by n or finite-sample Hotelling correction. ΔArea%=100(Area_post/Area_pre−1); a zero baseline area leaves the ratio undefined. Arrows show actual post-minus-pre centroid drift; center distances, axis variance ratios and changes are exported.

## Display and outputs
15×5 inches,1×3 groups, gray pre and group-colored post, individual connecting lines and group centroid arrows. Equal aspect and common symmetric limits contain all points and exact rotated-ellipse coordinate extrema plus10% margin. Outputs: figure4_phase_space.png/pdf, _coordinates.csv, _summary.csv and _caption.txt.

## Interpretation and verification
Group-specific one-axis or two-axis contraction is a hypothesis, not a programmed outcome. Baseline averages roughly10 trials and post roughly30, so participant means have different measurement precision. Apparent contraction can partly reflect that difference. Between-person heterogeneity, measurement error and correlation also shape ellipses; they do not prove motor-control decoupling.

Test_publication_phase_space.py checks geometry and input structure. Review common normalization, paired participants, joint-valid selection and degeneracy. Captions must say covariance/distribution contour rather than mean CI.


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
