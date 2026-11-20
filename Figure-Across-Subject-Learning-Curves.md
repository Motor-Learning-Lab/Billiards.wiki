# Mean error and within-person variance across training trials

[View the figure](https://github.com/Motor-Learning-Lab/Billiards/blob/23445a139ae580bed93eb97a4e82295ea7bcfc25/results/across_subject_learning/learning_curves_across_subjects.png) · [Vector PDF](https://github.com/Motor-Learning-Lab/Billiards/blob/23445a139ae580bed93eb97a4e82295ea7bcfc25/results/across_subject_learning/learning_curves_across_subjects.pdf) · [Figure caption and reproduction details](https://github.com/Motor-Learning-Lab/Billiards/blob/23445a139ae580bed93eb97a4e82295ea7bcfc25/results/across_subject_learning/README.md) · [Review PR #9](https://github.com/Motor-Learning-Lab/Billiards/pull/9)

Thirty participants trained in three groups of ten. The Both group contributed a strength curve and an angle curve. Each single-component group contributed its trained component. Training trials run horizontally. The left column shows strength and the right column shows angle.

- **a–b. Mean signed error.** Each line averages individual fitted means within one training group at each trial. Values close to zero indicate little directional bias at group level. Opposite individual biases may cancel.
- **c–d. Within-person variance.** Each participant's Student-t model estimates the variance of their trial errors at a given training trial. The group curve averages these individual variances with equal weight. Lower values indicate greater within-person consistency.
- **e–f. Contributing participants.** A participant contributes only between their first and last eligible shots. All groups have ten contributors per channel across trials 2–136. The curves break where the set of contributors changes.

Shading shows the middle 50% of the fitted participant curves at a given trial. It describes variation across participants. The separate [[Figure-Hierarchical-Variance-Scatter]] uses a trial-level hierarchical model to estimate population parameters at baseline and post-test.

To reproduce the training figure from the repository root, run `python -m plots.participant_learning.across_subjects`. The command reads the labeled training measurements and the recorded assignments, excludes missing and channel-flagged observations, and fits separate smooth functions of trial for each participant's signed mean and scale.
