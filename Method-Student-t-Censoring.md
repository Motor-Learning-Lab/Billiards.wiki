| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Student-t 均值—尺度样条与真正删失似然
## 状态与代码
方法草案 draft；`analysis/robust/student_t.py`、`censoring.py`，重构前路径待映射。核心 fit_student_t、observation_loglik、FitResult.predict。尚未合并状态以实际PR为准；研究者理解未确认。

## 模型与参数
令 Y_i ~ t_ν(μ_i, σ_i)，μ_i=B(x_i)β，log σ_i=S(x_i)γ。默认 ν=5、均值基维数5、log尺度基维数3、二阶系数差惩罚λ=1。最小化负对数似然加 λ(||D²β||²+||D²γ||²)。固定ν保证有限方差；**方差=σ²ν/(ν−2)，SD=σ√(ν/(ν−2))，σ不是SD。**

B样条阶数为min(3,维数−1)，内部等距结点。阶段常量模型使用1/1基维数；训练使用5/3。数据先按中位数和MAD/0.67448975稳健标准化，输出再恢复原单位。高比例删失导致MAD为0时，尝试精确观测样本SD。L-BFGS-B 使用解析梯度，maxiter=1500，ftol=1e−10，gtol=1e−6；log尺度系数限制[-7,7]，触及边界不接受拟合。

## 删失不是异常值删除
精确值贡献 log[t_pdf((y−μ)/σ)]−logσ；左删失贡献 logCDF((b−μ)/σ)，右删失贡献 logSF((b−μ)/σ)。censor代码-1/0/+1分别表示潜在值≤边界、精确观测、潜在值≥边界。

censor_codes 要求：值、最大值、uncapped元数据均有限；记录值在允许舍入误差内等于边界；uncapped绝对值确实超过边界。仅有极端值、outlier标记或“可能截顶”均不足以作删失。censor_values把经证明的截顶观测替换为精确带符号边界，不能把uncapped预测值当测量。上游uncapped若源自运动外推，其证据仍依赖该来源假设。

## 缺失、失败与输出
调用者先执行来源/人工标签规则；模块只去除非有限x/y，不自行删除大残差。要求n≥max(5,df_mean+df_scale+2)、至少3个精确观测，样条需要足够不同x。退化尺度、优化失败、尺度触边明确返回success=False，不静默用OLS补图；样条禁止观测x范围外预测。

返回μ、scale、variance、SD、有效掩码、观测/删失数、拟合消息、描述性模型尾概率和权重。尾概率不是经过独立校准的显著性p值，不应再次按它剔除数据。

## 使用与验证
由单受试者图和稳健baseline-transfer模块调用；图阴影若用predict的SD，表示模型逐球离散度，**不是均值95%CI**。测试入口 `tools/outlier_batch/test_robust_model.py`；本页只核对实现，不宣称本次运行通过。模型默认值没有用组间显著性调参；仍需检查残差序列相关、方差可辨识性与删失敏感性，厚尾模型不能证明内部运动噪声减少。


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
