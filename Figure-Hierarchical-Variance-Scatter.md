# Baseline and post-test variance by training group

[View the figure](https://github.com/Motor-Learning-Lab/Billiards/blob/d373ddf9750f90cdb85cc521d7a5cb2c82b0b022/results/group_inference/hierarchical_variance_scatter.png) · [Vector PDF](https://github.com/Motor-Learning-Lab/Billiards/blob/d373ddf9750f90cdb85cc521d7a5cb2c82b0b022/results/group_inference/hierarchical_variance_scatter.pdf) · [Group coordinates and credible intervals](https://github.com/Motor-Learning-Lab/Billiards/blob/d373ddf9750f90cdb85cc521d7a5cb2c82b0b022/results/group_inference/hierarchical_variance_scatter.csv) · [Review PR #12](https://github.com/Motor-Learning-Lab/Billiards/pull/12)

The figure `results/group_inference/hierarchical_variance_scatter.pdf` combines observed participant-level summaries and hierarchical population estimates. Read the four panels from left to right, then top to bottom: Both task / strength, strength-only task / strength, Both task / angle and angle-only task / angle. Each panel shows all three training groups.

## What each mark represents

A small mark is one participant. Its x-coordinate is the baseline variance and its y-coordinate is the immediate post-test variance. Each comes from a Student-t fit to that person's eligible trials in that task, channel and stage. With five degrees of freedom the variance is the fitted scale squared times 5/3. These coordinates come from `participant_pairs.csv`.

A large mark summarizes a training-group population parameter from the existing trial-level hierarchical model. It estimates the trial-to-trial variance expected within a participant drawn from that group. The model estimates group baseline and change parameters together with individual deviations, allowing participants to share information. At each posterior draw it integrates over the modeled distribution of participant scales. Differences between participants' signed mean errors are excluded from this variance. See [[Method-Group-Estimators-and-Hierarchical-Inference]] for the model specification.

Each group coordinate is the marginal posterior median at its stage. Horizontal and vertical bars span the corresponding 2.5th to 97.5th posterior percentiles. Both axes are logarithmic. The dashed diagonal represents equal baseline and post-test variance. A point below it indicates a lower post-test median, hence greater estimated within-person consistency. Inference about a change uses the paired posterior draws of that change. The separate stage bars describe uncertainty in the two coordinates.

## Worked example

In panel a, the Both training group has a baseline median variance of **0.456** with a 95% credible interval of **0.294–0.707** and a post-test median of **0.182** with interval **0.123–0.290**, in squared strength units. To check the large point, open `bayes/both_strength/group_stages.csv` under `results/group_inference/`, select `group=both` and `metric=within_variance`, and read the `median`, `cri_low` and `cri_high` columns for the two stages. The summary for all 12 large marks is in `hierarchical_variance_scatter.csv`.

The angle-only model has documented posterior predictive discrepancies in its spread and tails. Panel d should be interpreted in light of those checks. The [bivariate scatterplot guide](Figure-Group-Inference-Bivariate-Centers) describes a separate figure family whose diamonds summarize the cloud of paired participant estimates.

## Reproduce the figure

From the repository root, run `python -m plots.group_inference.posterior_figures --variance-only`. This reads the saved participant pairs and the four endpoint posterior summaries, checks source snapshot consistency, and writes the PNG, vector PDF and group-level CSV. It requires no new MCMC sampling.
