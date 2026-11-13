# Functional guide

**Kind:** guide | **Status:** draft.

The [README](https://github.com/ayyyeeeee/Billiards/blob/maintenance/organize-workspace/README.md) maps each category to its code/output location.

1. Participant folders 01–30: measurements, processed CSVs and labeled training; videos local-only.
2. `process_experiment_csv.py`: preprocessing; `tools/outlier_batch`: historical labeling and robust/censor models.
3. `learning_curve_tool`: desktop learning application; `learning_curves`: current participant outputs.
4. `plot_baseline_vs_transfer.py`: robust group comparisons.
5. `plot_publication_figures.py`: Figures2–4; `plot_supplementary_analyses.py`: Figures5–7.
6. Tests, manifests, and migration records: verification and provenance, not expendable raw data.

## Scientific distinction awaiting review

The robust app fits Student-t mean/scale splines with censor handling. Figure2 instead uses normalized10-shot block summaries and exponential least-squares fits. Supplemental figures summarize observed scores and use participant Bootstrap. Existing selection rules differ between entry points. No statistical unification was performed during repository organization.
