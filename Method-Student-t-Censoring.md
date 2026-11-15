| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Student-t mean–scale splines and genuine censoring likelihood
## Implementation and model
Draft account of analysis/robust/student_t.py and censoring.py, especially fit_student_t, observation_loglik and FitResult.predict.

Y_i follows t_ν(μ_i,σ_i), with μ_i=B(x_i)β and logσ_i=S(x_i)γ. Defaults are ν=5, mean basis dimension 5, log-scale dimension 3 and second-difference coefficient penalty λ=1. The objective is negative log likelihood plus λ(||D²β||²+||D²γ||²). **Variance=σ²ν/(ν−2); SD=σ√(ν/(ν−2)); scale is not SD.**

The B-spline degree is min(3,dimension−1), with equally spaced interior knots. Stage-constant fits use dimensions 1/1; training uses 5/3. Responses are internally centered by their median and scaled by MAD/0.67448975, then predictions return to original units. When censoring produces zero MAD, exact-observation sample SD is tried. L-BFGS-B uses analytic gradients, maxiter=1500, ftol=1e−10 and gtol=1e−6. Log-scale coefficients have bounds [-7,7]; near-boundary fits are rejected.

## Censoring is not deletion
An exact observation contributes log t_pdf((y−μ)/σ)−logσ. A left-censored observation contributes logCDF((b−μ)/σ), and right censoring contributes logSF((b−μ)/σ). Codes -1/0/+1 mean latent Y≤boundary, exact Y, and latent Y≥boundary.

censor_codes requires finite recorded value, maximum and uncapped metadata; the recorded value must equal the boundary within rounding tolerance and the absolute uncapped value must exceed that boundary. An extreme observation, outlier flag or generic possibility of capping is insufficient evidence. censor_values uses the exact signed boundary for proven censoring. An uncapped prediction is never inserted as an exact measurement; its upstream motion-extrapolation assumptions still matter.

## Missingness, failure and returned information
The caller controls source selection and manual labels. This fitter removes nonfinite x/y but does not hard-delete large residuals. It requires n≥max(5,df_mean+df_scale+2), at least three exact observations, and sufficient distinct x for spline bases. Degenerate scale, optimization failure or a scale boundary yields success=False; no silent OLS substitution. Spline prediction outside the observed x range is prohibited.

Outputs include mean, scale, variance, SD, used mask, observation/censor counts, messages, descriptive model-tail probabilities and weights. Tail probabilities are not independently calibrated significance p-values and should not become another deletion rule.

## Interpretation and verification
Used by participant curves and robust baseline–transfer plots. Shading from predict()['sd'] is model trial dispersion, not a 95% confidence interval for the mean. The migrated test_robust_model.py covers model behavior. Prespecified parameters were not tuned for group significance. Serial dependence, variance identification and censoring sensitivity still need scientific review; a heavy-tailed model alone cannot prove reduced internal motor noise.


## Current organization and verification (2026-11-14)

Source data: `data/participants/<ID>/processed_csv`; authoritative training: `data/participants/<ID>/outlier_results/labeled_csv`; configuration: `data/group_assignments.json`. Existing outputs are preserved under `results/`. New verification outputs are under `results/refactor_validation/`. Shared strict loader: `common/publication_data.py`.

59 regression tests pass. Actual publication/supplementary/baseline batches ran for all 30 participants, and the participant app ran for 01. Independent supplementary checks covered 240 stage summaries and 120 paired endpoints; all 211 read-input hashes unchanged. Original 2,523 CSVs and 210 video records remain intact. This is implementation evidence, not researcher scientific acceptance or confirmed understanding.

Historical publication outputs have 62 input-hash mismatches against current data; they are retained as historical artifacts. Pre-refactor and refactored loaders are exactly equal on current inputs. Never use old output dates as evidence of current-data validity. See `docs/maintenance/refactor_validation.json`.

## Pinned source and callable interface

This draft explains [PR #6](https://github.com/ayyyeeeee/Billiards/pull/6), code commit `952ad2831097863cb83951b5bfcb8cf5fdc04d0e`; it is not merged-main documentation.

### analysis/robust/student_t.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/analysis/robust/student_t.py)

- [`observation_loglik(y, mean, scale, censor, nu=5)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/analysis/robust/student_t.py#L20)
- [`FitResult()`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/analysis/robust/student_t.py#L42)
- [`fit_student_t(x, y, censor=None, df_mean=5, df_scale=3, nu=5.0, penalty=1.0)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/analysis/robust/student_t.py#L77)
### analysis/robust/censoring.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/analysis/robust/censoring.py)

- [`censor_codes(df, channel)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/analysis/robust/censoring.py#L17)
- [`censor_values(df, channel)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/analysis/robust/censoring.py#L38)
