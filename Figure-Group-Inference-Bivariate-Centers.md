# How to read the group-inference scatterplots

An open diamond marks the fitted center of one training group's paired baseline and immediate post-test estimates. The horizontal coordinate is baseline and the vertical coordinate is post-test. The diagonal marks equal values at the two stages. This guide describes [draft PR #11](https://github.com/Motor-Learning-Lab/Billiards/pull/11).

## Choose a figure

| Outcome | Population centers only | Corresponding focused figures |
|---|---|---|
| Signed error | [Open the signed-error PDF](https://github.com/Motor-Learning-Lab/Billiards/blob/6b3f13d785d18dce028aed39245f8b29e3a0d16f/results/group_inference/bivariate_t_location.pdf) | `focused_location_*` |
| Within-person variance | [Open the variance PDF](https://github.com/Motor-Learning-Lab/Billiards/blob/6b3f13d785d18dce028aed39245f8b29e3a0d16f/results/group_inference/bivariate_t_variance.pdf) | `focused_variance_*` |
| Mean absolute error | [Open the MAE PDF](https://github.com/Motor-Learning-Lab/Billiards/blob/6b3f13d785d18dce028aed39245f8b29e3a0d16f/results/group_inference/bivariate_t_mae.pdf) | `focused_mae_*` |

In each center-only figure, panel **a** is the Both task / strength, **b** the strength-only task / strength, **c** the Both task / angle, and **d** the angle-only task / angle. Each panel has three group centers. Task identifies what was tested; color identifies what the group trained. These panels use linear scales.

The nine focused files combine each outcome with one comparison estimator. A filename ending in `mean` shows the arithmetic mean, `median` the median, and `trimmed_mean_20pct` the 20% trimmed mean. Small dots show individual paired summaries. The filled estimator marker has pointwise 95% paired-bootstrap crosshairs. The open diamond shows the separate two-dimensional Student-t location. An inset with a wider view repeats the same fitted centers. The overview `group_estimator_sensitivity` arranges the three outcomes in rows and the four endpoints in columns. The hierarchical posterior figures have their own [method guide](Method-Group-Estimators-and-Hierarchical-Inference).

## From trials to a pair

1. Read the processed baseline and immediate post-test trials for each task and channel. Use the original training assignment. Include a finite, scored channel measurement, require a valid flag of 1 when present, and exclude a channel outlier flag of 1 when present. Each included stage requires at least five observations. The project records the source and counts in `selection_audit.csv`. [Selection code](https://github.com/Motor-Learning-Lab/Billiards/blob/6b3f13d785d18dce028aed39245f8b29e3a0d16f/common/group_inference_data.py)
2. Estimate **signed error** using the stage's constant-location Student-t fit with five degrees of freedom. Estimate **within-person variance** as its fitted scale squared times 5/3. Stage fits account for documented censoring using the corresponding tail likelihood. Calculate **MAE** by averaging the absolute recorded errors in that stage. Strength and angle retain their original units, and variance uses the squared units.
3. Join the baseline and post-test estimates by participant, training group, task and channel. The 240 stage rows in `stage_estimates.csv` yield 120 paired rows in `participant_pairs.csv`. This procedure uses the eligibility rules and full-precision inputs of the group-inference analysis.

## From pairs to a diamond

For one task, channel, metric and training group, fit a bivariate Student-t distribution to the ten complete paired observations. The degrees of freedom are fixed at five. The fit jointly estimates a two-coordinate location and a full scatter matrix. The off-diagonal entry allows baseline and post-test to be correlated. Fitting uses original physical units, including in the focused panels that use a symmetric-log display for variance.

For each iteration let $d_i^2$ denote the squared Mahalanobis distance of the participant pair from the current location, using the current scatter matrix. Its weight is $w_i=7/(5+d_i^2)$. Normalize the weights to sum to one and take the weighted mean of the baseline coordinates and of the post-test coordinates with the same weights. Update the scatter with the weighted residual outer products about the new location, divided by the number of pairs. Repeat to convergence. The fitted location is the diamond. A distant pair receives less weight along both axes. The algorithm conditions on the estimated stage coordinates. The diamonds show point estimates. [Fitting code](https://github.com/Motor-Learning-Lab/Billiards/blob/6b3f13d785d18dce028aed39245f8b29e3a0d16f/analysis/robust/bivariate_t.py)

## Worked example: Both task, strength MAE

Open panel **a** in the MAE figure. All three groups took the Both task at baseline and at post-test. Their population centers, in strength units, are:

| Training group | Paired participants | Baseline center | Post-test center |
|---|---:|---:|---:|
| Angle | 10 | 0.576670 | 0.418820 |
| Both | 10 | 0.520969 | 0.303691 |
| Strength | 10 | 0.663474 | 0.308710 |

For the Both training group the open diamond is **(0.520969, 0.303691)**. Its position below the diagonal shows a lower fitted MAE at post-test. The ordinary mean of the same group's paired coordinates is **(0.565744, 0.367392)**. The two center estimates differ because the bivariate fit accounts for a pair's distance relative to the orientation and spread of the group. A comparison of training effects needs a direct group contrast and its uncertainty.

To reproduce the diamond locally, filter `bivariate_t_participant_weights.csv` to `task=both`, `channel=strength`, `metric=mae` and `group=both`. Sum `normalized_weight × baseline`, then sum `normalized_weight × post`. Compare the two totals with `baseline` and `post` in the matching row of `bivariate_t_group_points.csv`. The procedure applies to all 36 fits.

## Rebuild

Run the following from the repository root at revision `6b3f13d`.

```powershell
python -m plots.group_inference.bivariate_figures
```

The command reads the saved participant pairs and the existing comparison-estimator table in `results/group_inference/`. It produces the 13 PNG/PDF pairs, the fitted group table, and the weights used to reconstruct the group points. The participant-pair input SHA-256 is `2eae0fb82359da979ec8d619ca7c7759df0a0480357b56e16c75fd8f4f79364c`. [Plotting code](https://github.com/Motor-Learning-Lab/Billiards/blob/6b3f13d785d18dce028aed39245f8b29e3a0d16f/plots/group_inference/bivariate_figures.py)
