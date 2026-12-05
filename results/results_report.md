# Results report — AI usage and perceived outcomes (V3: Optuna + stacking, repeated nested CV)
Run: 2026-11-27T17:41:36 | seed=42 | dataset file=AI_Usage_and_Impact_on_Students_and_Professionals.csv | FAST_MODE=False

> Cross-sectional, observational, self-reported data. Findings are associations and out-of-sample predictions, **not causal effects**. Exploratory vs confirmatory: no hypothesis was pre-registered; all inferential results are exploratory.

## 1. Executive summary
- **Productivity_Score** (n=272): best individual model by inner CV = **RandomForest**, outer MAE 0.921 vs Dummy 1.473 (37.4% lower; R²=0.613; beats baseline=True). Stacking MAE 0.923.
- **Accuracy_Rating** (n=272): best individual model by inner CV = **ExtraTrees**, outer MAE 0.747 vs Dummy 0.746 (-0.1% lower; R²=-0.062; beats baseline=False). Stacking MAE 0.747.
- **Satisfaction_Score** (n=279): best individual model by inner CV = **Ridge**, outer MAE 1.061 vs Dummy 1.204 (11.9% lower; R²=0.244; beats baseline=True). Stacking MAE 1.063.
- **Time_Saved_Hours_Per_Week** (n=276): best individual model by inner CV = **RandomForest**, outer MAE 1.611 vs Dummy 3.262 (50.6% lower; R²=0.738; beats baseline=True). Stacking MAE 1.605.
- Primary analysis N=286 (full sample 288; 2 records excluded by a post-hoc plausibility rule, reported side by side).

## 2. Dataset and data quality
| step | n |
|---|---|
| Raw records | 300 |
| Exact duplicates removed | -12 |
| Impossible-value exclusions | 0 |
| Full sample (after impossible-value exclusions) | 288 |
| Plausibility-rule exclusions (> 16 h/day AI use or work/study) | -2 |
| PRIMARY analysis dataset | 286 |
|   Students | 150 |
|   Professionals | 136 |
|   Records with >=1 review flag (retained) | 41 |
|   Valid N: Productivity_Score | 272 |
|   Valid N: Accuracy_Rating | 272 |
|   Valid N: Satisfaction_Score | 279 |
|   Valid N: Time_Saved_Hours_Per_Week | 276 |

Variable audit (decisions):
| Variable | Missing N (raw) | Missing % (raw) | Unique Values (raw) | Data Type | Role / Cleaning Decision | Reason |
|---|---|---|---|---|---|---|
| User_ID | 0 | 0.000 | 288 | object | EXCLUDED from models | Identifier with no scientific content. Used only to document duplicates. |
| Age | 23 | 7.670 | 52 | object | PREDICTOR (numeric) | Plausible covariate; median-imputed inside each training fold. Ages <18 (minors) and >80 are flagged, kept in primary analysis, dropped in sensitivity scenarios. |
| Gender | 10 | 3.330 | 11 | object | PREDICTOR (categorical) | Labels harmonised; rare levels pooled inside models. Sparse level (Non-binary) cannot support inference. |
| Country | 10 | 3.330 | 20 | object | SENSITIVITY ONLY | Many levels with small n; adding it risks overfitting. Evaluated in a documented sensitivity scenario. |
| User_Type | 0 | 0.000 | 2 | object | PREDICTOR + grouping factor | Defines the Student/Professional comparison. Confounded with education and purpose (see categorical tests). |
| Education_Level | 13 | 4.330 | 16 | object | PREDICTOR (categorical) | Labels harmonised. Some levels occur in only one group, so group effects cannot be separated from education. |
| Profession | 15 | 5.000 | 126 | object | EXCLUDED from models | High-cardinality and nested within User_Type (redundant); would encode group membership. |
| Monthly_Income | 10 | 3.330 | 233 | object | EXCLUDED from models; descriptive only | Currency/period undocumented, extreme right skew, country-dependent; high missingness risk for modelling. |
| AI_Tool | 11 | 3.670 | 16 | object | PREDICTOR (categorical) | Alias labels merged (e.g., Google Gemini -> Gemini). Rare tools pooled inside models. |
| AI_Purpose | 13 | 4.330 | 8 | object | PREDICTOR (categorical) | Strongly structured by User_Type (some purposes occur in one group only). |
| AI_Usage_Hours_Per_Day | 7 | 2.330 | 89 | object | PRIMARY EXPOSURE / PREDICTOR (numeric) | Text units parsed; >16 h/day excluded by the disclosed post-hoc plausibility rule; full-sample comparison reported. |
| Tasks_Performed | 18 | 6.000 | 270 | object | EXCLUDED from primary models | Free text with near-unique values. A crude engineered task-count feature has no theoretical basis; it is tested only as an exploratory sensitivity scenario. |
| Monthly_AI_Cost | 12 | 4.000 | 12 | object | EXCLUDED from models; descriptive only | Currency undocumented, skewed, and plausibly a consequence of usage (endogenous). |
| Productivity_Score | 16 | 5.330 | 73 | float64 | OUTCOME | Self-rated; analysed on its own valid N. |
| Accuracy_Rating | 15 | 5.000 | 4 | float64 | OUTCOME (ordinal) | Few ordered levels; ordinal analyses accompany regression. |
| Satisfaction_Score | 7 | 2.330 | 8 | float64 | OUTCOME | Self-rated; analysed on its own valid N. |
| Time_Saved_Hours_Per_Week | 10 | 3.330 | 133 | object | OUTCOME | Self-reported hours; evaluated in original units. |
| Work_or_Study_Hours_Per_Day | 9 | 3.000 | 93 | object | PREDICTOR (numeric) | >16 h/day excluded by the plausibility rule; strongly differs by User_Type. |
| Would_Recommend | 5 | 1.670 | 3 | object | EXCLUDED from models | Measured after use and conceptually downstream of satisfaction (circular/leakage risk). |

## 3. Descriptive statistics
| variable | group | n_valid | missing_n | missing_pct | mean | sd | median | iqr | min | max |
|---|---|---|---|---|---|---|---|---|---|---|
| Productivity_Score | Overall | 272 | 14 | 4.90 | 5.24 | 1.83 | 5.00 | 2.60 | 1.60 | 10.00 |
| Productivity_Score | Student | 142 | 8 | 5.33 | 5.19 | 1.85 | 4.90 | 2.80 | 1.80 | 9.70 |
| Productivity_Score | Professional | 130 | 6 | 4.41 | 5.29 | 1.81 | 5.10 | 2.17 | 1.60 | 10.00 |
| Accuracy_Rating | Overall | 272 | 14 | 4.90 | 3.42 | 0.86 | 3.50 | 1.00 | 2.00 | 5.00 |
| Accuracy_Rating | Student | 141 | 9 | 6.00 | 3.36 | 0.83 | 3.00 | 1.00 | 2.00 | 5.00 |
| Accuracy_Rating | Professional | 131 | 5 | 3.68 | 3.47 | 0.89 | 4.00 | 1.00 | 2.00 | 5.00 |
| Satisfaction_Score | Overall | 279 | 7 | 2.45 | 6.13 | 1.52 | 6.00 | 2.00 | 3.00 | 10.00 |
| Satisfaction_Score | Student | 149 | 1 | 0.67 | 6.17 | 1.54 | 6.00 | 2.00 | 3.00 | 10.00 |
| Satisfaction_Score | Professional | 130 | 6 | 4.41 | 6.08 | 1.50 | 6.00 | 2.00 | 3.00 | 10.00 |
| Time_Saved_Hours_Per_Week | Overall | 276 | 10 | 3.50 | 5.82 | 4.13 | 5.00 | 5.00 | 0.00 | 19.40 |
| Time_Saved_Hours_Per_Week | Student | 147 | 3 | 2.00 | 6.04 | 4.41 | 5.00 | 5.60 | 0.00 | 19.40 |
| Time_Saved_Hours_Per_Week | Professional | 129 | 7 | 5.15 | 5.56 | 3.79 | 5.10 | 4.40 | 0.00 | 16.50 |
| Age | Overall | 263 | 23 | 8.04 | 30.06 | 12.33 | 27.00 | 13.00 | 16.00 | 97.00 |
| Age | Student | 136 | 14 | 9.33 | 22.78 | 7.56 | 22.00 | 4.00 | 16.00 | 97.00 |
| Age | Professional | 127 | 9 | 6.62 | 37.85 | 11.68 | 35.00 | 13.50 | 22.00 | 97.00 |
| AI_Usage_Hours_Per_Day | Overall | 279 | 7 | 2.45 | 2.87 | 2.16 | 2.00 | 2.70 | 0.50 | 9.90 |
| AI_Usage_Hours_Per_Day | Student | 145 | 5 | 3.33 | 3.01 | 2.35 | 2.00 | 2.80 | 0.50 | 9.80 |
| AI_Usage_Hours_Per_Day | Professional | 134 | 2 | 1.47 | 2.72 | 1.93 | 2.05 | 2.50 | 0.50 | 9.90 |
| Work_or_Study_Hours_Per_Day | Overall | 277 | 9 | 3.15 | 7.20 | 1.84 | 7.20 | 2.40 | 2.10 | 12.40 |
| Work_or_Study_Hours_Per_Day | Student | 143 | 7 | 4.67 | 6.13 | 1.44 | 6.20 | 1.75 | 2.10 | 9.40 |
| Work_or_Study_Hours_Per_Day | Professional | 134 | 2 | 1.47 | 8.34 | 1.52 | 8.10 | 2.10 | 5.10 | 12.40 |

## 4. Statistical analysis
### Student vs Professional
| variable | n_student | n_professional | mean_diff_S_minus_P | hedges_g | g_boot_CI_low | g_boot_CI_high | welch_p_BH | mannwhitney_p_BH |
|---|---|---|---|---|---|---|---|---|
| Productivity_Score | 142 | 130 | -0.099 | -0.054 | -0.295 | 0.179 | 0.657 | 0.733 |
| Accuracy_Rating | 141 | 131 | -0.112 | -0.130 | -0.368 | 0.115 | 0.646 | 0.733 |
| Satisfaction_Score | 149 | 130 | 0.090 | 0.059 | -0.168 | 0.297 | 0.657 | 0.807 |
| Time_Saved_Hours_Per_Week | 147 | 129 | 0.488 | 0.118 | -0.111 | 0.351 | 0.646 | 0.733 |
| Age | 136 | 127 | -15.071 | -1.538 | -2.056 | -1.123 | 0.000 | 0.000 |
| AI_Usage_Hours_Per_Day | 145 | 134 | 0.285 | 0.132 | -0.097 | 0.362 | 0.268 | 0.760 |
| Work_or_Study_Hours_Per_Day | 143 | 134 | -2.200 | -1.481 | -1.724 | -1.264 | 0.000 | 0.000 |
### AI usage vs outcomes
| outcome | n | spearman_rho | spearman_boot_CI_low | spearman_boot_CI_high | spearman_p_BH | pearson_r | pearson_boot_CI_low | pearson_boot_CI_high |
|---|---|---|---|---|---|---|---|---|
| Productivity_Score | 265 | 0.809 | 0.762 | 0.845 | 0.000 | 0.781 | 0.742 | 0.817 |
| Accuracy_Rating | 265 | 0.052 | -0.073 | 0.178 | 0.396 | 0.073 | -0.064 | 0.204 |
| Satisfaction_Score | 272 | 0.506 | 0.410 | 0.590 | 0.000 | 0.546 | 0.464 | 0.619 |
| Time_Saved_Hours_Per_Week | 269 | 0.828 | 0.776 | 0.867 | 0.000 | 0.898 | 0.871 | 0.920 |
### Adjusted usage association (OLS, HC3)
| outcome | n_model | coef | ci_low | ci_high | p_BH_within_outcome | adj_R2 |
|---|---|---|---|---|---|---|
| Productivity_Score | 198 | 0.668 | 0.563 | 0.772 | 0.000 | 0.597 |
| Accuracy_Rating | 198 | -0.021 | -0.090 | 0.048 | 0.996 | -0.059 |
| Satisfaction_Score | 202 | 0.355 | 0.263 | 0.448 | 0.000 | 0.212 |
| Time_Saved_Hours_Per_Week | 203 | 1.744 | 1.610 | 1.878 | 0.000 | 0.802 |
### Nonlinearity (nested F-test is the curvature test; the Wald column tests all spline terms incl. the linear trend and is NOT used)
| outcome | n | adjR2_linear | adjR2_spline | F_nested | p_F_nested | p_F_nested_BH |
|---|---|---|---|---|---|---|
| Productivity_Score | 234 | 0.612 | 0.665 | 13.124 | 0.000 | 0.000 |
| Accuracy_Rating | 234 | -0.016 | -0.011 | 1.377 | 0.251 | 0.334 |
| Satisfaction_Score | 240 | 0.283 | 0.299 | 2.787 | 0.041 | 0.083 |
| Time_Saved_Hours_Per_Week | 241 | 0.793 | 0.790 | 0.100 | 0.960 | 0.960 |

## 5. Machine-learning methodology
- Predictors: Age, AI_Usage_Hours_Per_Day, Work_or_Study_Hours_Per_Day, User_Type, Gender, Education_Level, AI_Tool, AI_Purpose. Targets analysed separately on their own valid N. Preprocessing (median/mode imputation, scaling, one-hot) is inside each pipeline and fitted on training folds only.
- Base models (Level 0): Ridge, RandomForest, ExtraTrees, HistGradientBoosting; baseline: Dummy mean (not one of the four); Level 1: RidgeCV meta-learner on cross-fitted out-of-fold predictions of the outer-training data (alpha chosen on that matrix only); alternative: non-negative least squares.
- Optuna TPE, 20 trials per model per outer fold, objective = inner-CV MAE (3 folds) on outer-training data; outer CV: 5 folds x 5 repeats = 25 outer folds per outcome, stratified by user type x target tercile (accuracy: rating level) where feasible.
- Model selection for display/explanation uses INNER-CV scores. The 'InnerSelected' row evaluates the model chosen by inner CV in each fold, which is the unbiased estimate of 'tune and select'.
- SMOTE was considered and not applied (see smote_decision.csv).
| question | answer |
|---|---|
| Why SMOTE was considered | Accuracy_Rating has few ordered levels with a small top level; imbalance can hurt per-class metrics. |
| What SMOTE/SMOTENC is designed for | Binary or multi-class NOMINAL classification, where it interpolates synthetic minority points in feature space. |
| Continuous outcomes (productivity, satisfaction, time saved) | NOT applicable: there are no classes. Standard SMOTE was not used. |
| Accuracy_Rating (ordinal) | SMOTE ignores level ORDER, interpolates between mostly one-hot/self-reported features, and would create unrealistic respondents. With ~217 training rows and a rare top level it risks leakage of structure into inner-CV and optimistic scores. SMOTE/SMOTENC was therefore NOT applied. |
| Alternatives evaluated (training folds only) | (a) class-balanced weights in every binary split; (b) random oversampling of minority levels INSIDE each training fold (duplicates, no synthetic rows). Both are compared with the unweighted ordinal model and baselines. |
| Validation/test folds | Never resampled or reweighted. |
| Claim policy | No claim that any imbalance method improves performance unless the table above shows a corrected-CI improvement over the median baseline. |

## 6. Predictive performance
| outcome | model | MAE_mean | MAE_sd | MAE_best_fold | MAE_worst_fold | RMSE_mean | R2_mean | bias_mean_pred_minus_obs | generalization_gap_MAE | rel_improvement_pct | dMAE_p_BH | beats_dummy |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Productivity_Score | Dummy | 1.473 | 0.094 | 1.323 | 1.637 | 1.822 | -0.007 | 0.000 | 0.002 |  |  |  |
| Productivity_Score | Ridge | 0.981 | 0.087 | 0.836 | 1.141 | 1.225 | 0.542 | -0.002 | 0.065 | 33.417 | 0.000 | True |
| Productivity_Score | RandomForest | 0.921 | 0.074 | 0.767 | 1.038 | 1.126 | 0.613 | -0.014 | 0.161 | 37.447 | 0.000 | True |
| Productivity_Score | ExtraTrees | 0.928 | 0.075 | 0.807 | 1.042 | 1.147 | 0.599 | -0.008 | 0.117 | 36.988 | 0.000 | True |
| Productivity_Score | HistGradientBoosting | 0.930 | 0.078 | 0.797 | 1.045 | 1.143 | 0.601 | -0.008 | 0.166 | 36.876 | 0.000 | True |
| Productivity_Score | Stacking | 0.923 | 0.078 | 0.760 | 1.052 | 1.132 | 0.609 | -0.007 |  | 37.339 | 0.000 | True |
| Accuracy_Rating | Dummy | 0.746 | 0.008 | 0.738 | 0.757 | 0.858 | -0.002 | 0.000 | 0.000 |  |  |  |
| Accuracy_Rating | Ridge | 0.753 | 0.020 | 0.737 | 0.820 | 0.867 | -0.024 | -0.001 | 0.017 | -0.839 | 0.664 | False |
| Accuracy_Rating | RandomForest | 0.745 | 0.029 | 0.701 | 0.831 | 0.869 | -0.029 | -0.008 | 0.206 | 0.130 | 0.965 | False |
| Accuracy_Rating | ExtraTrees | 0.747 | 0.024 | 0.702 | 0.810 | 0.883 | -0.062 | 0.002 | 0.128 | -0.071 | 0.965 | False |
| Accuracy_Rating | HistGradientBoosting | 0.749 | 0.043 | 0.655 | 0.865 | 0.887 | -0.073 | -0.001 | 0.209 | -0.308 | 0.965 | False |
| Accuracy_Rating | Stacking | 0.747 | 0.014 | 0.715 | 0.783 | 0.863 | -0.014 | 0.003 |  | -0.040 | 0.965 | False |
| Satisfaction_Score | Dummy | 1.204 | 0.091 | 1.018 | 1.364 | 1.517 | -0.005 | 0.000 | 0.001 |  |  |  |
| Satisfaction_Score | Ridge | 1.061 | 0.086 | 0.887 | 1.234 | 1.311 | 0.244 | -0.001 | 0.056 | 11.915 | 0.006 | True |
| Satisfaction_Score | RandomForest | 1.072 | 0.079 | 0.949 | 1.272 | 1.314 | 0.239 | -0.006 | 0.222 | 10.961 | 0.009 | True |
| Satisfaction_Score | ExtraTrees | 1.077 | 0.080 | 0.910 | 1.217 | 1.319 | 0.235 | -0.001 | 0.180 | 10.545 | 0.007 | True |
| Satisfaction_Score | HistGradientBoosting | 1.085 | 0.091 | 0.947 | 1.274 | 1.341 | 0.204 | -0.000 | 0.263 | 9.911 | 0.068 | False |
| Satisfaction_Score | Stacking | 1.063 | 0.080 | 0.918 | 1.232 | 1.304 | 0.252 | 0.000 |  | 11.726 | 0.006 | True |
| Time_Saved_Hours_Per_Week | Dummy | 3.262 | 0.255 | 2.779 | 3.775 | 4.112 | -0.007 | -0.000 | 0.001 |  |  |  |
| Time_Saved_Hours_Per_Week | Ridge | 1.662 | 0.137 | 1.371 | 1.953 | 2.070 | 0.738 | 0.000 | 0.126 | 49.046 | 0.000 | True |
| Time_Saved_Hours_Per_Week | RandomForest | 1.611 | 0.176 | 1.215 | 1.850 | 2.069 | 0.738 | 0.007 | 0.386 | 50.600 | 0.000 | True |
| Time_Saved_Hours_Per_Week | ExtraTrees | 1.609 | 0.156 | 1.277 | 1.906 | 2.042 | 0.745 | 0.002 | 0.332 | 50.662 | 0.000 | True |
| Time_Saved_Hours_Per_Week | HistGradientBoosting | 1.718 | 0.155 | 1.380 | 2.004 | 2.175 | 0.711 | 0.001 | 0.610 | 47.331 | 0.000 | True |
| Time_Saved_Hours_Per_Week | Stacking | 1.605 | 0.164 | 1.294 | 1.924 | 2.030 | 0.747 | 0.010 |  | 50.799 | 0.000 | True |

Alternative/selection rows:
| outcome | model | MAE_mean | MAE_sd | R2_mean | rel_improvement_pct | beats_dummy |
|---|---|---|---|---|---|---|
| Productivity_Score | InnerSelected | 0.934 | 0.074 | 0.599 | 36.549 | True |
| Productivity_Score | Stacking_NNLS | 0.925 | 0.076 | 0.607 | 37.184 | True |
| Accuracy_Rating | InnerSelected | 0.756 | 0.036 | -0.085 | -1.323 | False |
| Accuracy_Rating | Stacking_NNLS | 0.747 | 0.009 | -0.004 | -0.077 | False |
| Satisfaction_Score | InnerSelected | 1.072 | 0.089 | 0.237 | 10.929 | True |
| Satisfaction_Score | Stacking_NNLS | 1.058 | 0.081 | 0.248 | 12.093 | True |
| Time_Saved_Hours_Per_Week | InnerSelected | 1.619 | 0.182 | 0.737 | 50.354 | True |
| Time_Saved_Hours_Per_Week | Stacking_NNLS | 1.607 | 0.167 | 0.747 | 50.744 | True |

### Practical interpretation (original units)
- Productivity_Score: the RandomForest predictions differed from self-reported values by about 0.92 points on the 1-10 scale on average (MAE), versus 1.47 for always predicting the mean.
- Accuracy_Rating: the ExtraTrees predictions differed from self-reported values by about 0.75 rating points on average (MAE), versus 0.75 for always predicting the mean.
- Satisfaction_Score: the Ridge predictions differed from self-reported values by about 1.06 points on the 1-10 scale on average (MAE), versus 1.20 for always predicting the mean.
- Time_Saved_Hours_Per_Week: the RandomForest predictions differed from self-reported values by about 1.61 hours per week on average (MAE), versus 3.26 for always predicting the mean.

### Accuracy_Rating: ordinal track
| model | type | Ordinal_MAE_mean | Weighted_Kappa_mean | Spearman_mean | Exact_accuracy_mean | Within1_accuracy_mean | Macro_F1_mean | dOrdMAE_p_BH | beats_median_baseline |
|---|---|---|---|---|---|---|---|---|---|
| Dummy | baseline | 0.746 | 0.000 |  | 0.335 | 0.919 | 0.125 | 0.999 | False |
| Dummy_median | baseline | 0.754 | 0.000 |  | 0.349 | 0.897 | 0.129 |  | False |
| Ridge | regression (rounded to levels) | 0.760 | -0.023 | -0.004 | 0.329 | 0.911 | 0.133 | 0.999 | False |
| RandomForest | regression (rounded to levels) | 0.754 | 0.012 | 0.034 | 0.343 | 0.904 | 0.186 | 0.999 | False |
| ExtraTrees | regression (rounded to levels) | 0.734 | 0.022 | 0.031 | 0.370 | 0.896 | 0.204 | 0.999 | False |
| HistGradientBoosting | regression (rounded to levels) | 0.734 | 0.055 | 0.063 | 0.363 | 0.904 | 0.207 | 0.999 | False |
| Stacking | regression (rounded to levels) | 0.744 | -0.002 | -0.062 | 0.348 | 0.908 | 0.156 | 0.999 | False |
| InnerSelected | regression (rounded to levels) | 0.759 | -0.004 | 0.000 | 0.346 | 0.896 | 0.184 | 0.999 | False |
| Ordinal_FH | ordinal-aware | 0.776 | -0.030 | -0.036 | 0.352 | 0.872 | 0.186 | 0.999 | False |
| Ordinal_FH_balanced | ordinal-aware | 1.116 | -0.037 | -0.028 | 0.264 | 0.680 | 0.229 | 0.000 | False |
| Ordinal_FH_oversample | ordinal-aware | 0.755 | 0.020 | 0.013 | 0.354 | 0.891 | 0.206 | 0.999 | False |

### Model comparison uncertainty (subject-level clustered bootstrap, BH within outcome)
| outcome | model_A | model_B | mean_diff_MAE_A_minus_B | boot_CI_low | boot_CI_high | rel_gain_A_over_B_pct | p_boot_BH_within_outcome | practically_meaningful | statistically_defensible |
|---|---|---|---|---|---|---|---|---|---|
| Productivity_Score | Stacking | RandomForest | 0.002 | -0.011 | 0.014 | -0.170 | 0.858 | False | False |
| Accuracy_Rating | Stacking | ExtraTrees | -0.000 | -0.020 | 0.019 | 0.042 | 0.990 | False | False |
| Satisfaction_Score | Stacking | Ridge | 0.002 | -0.018 | 0.023 | -0.217 | 0.794 | False | False |
| Time_Saved_Hours_Per_Week | Stacking | RandomForest | -0.007 | -0.044 | 0.030 | 0.407 | 0.819 | False | False |

## 7. Model stability
| outcome | model | MAE_CV_pct | MAE_sd_of_repeat_means | MAE_median |
|---|---|---|---|---|
| Productivity_Score | Dummy | 6.351 | 0.001 | 1.468 |
| Productivity_Score | Ridge | 8.845 | 0.022 | 0.968 |
| Productivity_Score | RandomForest | 8.085 | 0.009 | 0.911 |
| Productivity_Score | ExtraTrees | 8.120 | 0.007 | 0.941 |
| Productivity_Score | HistGradientBoosting | 8.356 | 0.009 | 0.922 |
| Productivity_Score | Stacking | 8.505 | 0.009 | 0.924 |
| Accuracy_Rating | Dummy | 1.114 | 0.000 | 0.741 |
| Accuracy_Rating | Ridge | 2.603 | 0.007 | 0.743 |
| Accuracy_Rating | RandomForest | 3.832 | 0.008 | 0.741 |
| Accuracy_Rating | ExtraTrees | 3.165 | 0.005 | 0.746 |
| Accuracy_Rating | HistGradientBoosting | 5.772 | 0.018 | 0.744 |
| Accuracy_Rating | Stacking | 1.838 | 0.004 | 0.745 |
| Satisfaction_Score | Dummy | 7.581 | 0.001 | 1.199 |
| Satisfaction_Score | Ridge | 8.069 | 0.007 | 1.081 |
| Satisfaction_Score | RandomForest | 7.383 | 0.010 | 1.051 |
| Satisfaction_Score | ExtraTrees | 7.403 | 0.011 | 1.074 |
| Satisfaction_Score | HistGradientBoosting | 8.368 | 0.014 | 1.081 |
| Satisfaction_Score | Stacking | 7.573 | 0.011 | 1.065 |
| Time_Saved_Hours_Per_Week | Dummy | 7.808 | 0.002 | 3.255 |
| Time_Saved_Hours_Per_Week | Ridge | 8.248 | 0.018 | 1.669 |
| Time_Saved_Hours_Per_Week | RandomForest | 10.915 | 0.032 | 1.630 |
| Time_Saved_Hours_Per_Week | ExtraTrees | 9.701 | 0.009 | 1.627 |
| Time_Saved_Hours_Per_Week | HistGradientBoosting | 9.023 | 0.021 | 1.749 |
| Time_Saved_Hours_Per_Week | Stacking | 10.228 | 0.017 | 1.598 |

## 8. Explainable AI
| outcome | model | feature | importance_mean | importance_sd | importance_p2_5 | importance_p97_5 | frac_folds_positive | mean_rank | top3_frequency | final_model_mean_abs_shap | shap_fold_mean_rank | shap_fold_top3_frequency |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Accuracy_Rating | ExtraTrees | AI_Tool | 0.005 | 0.013 | -0.021 | 0.027 | 0.760 | 3.400 | 0.600 | 0.032 | 2.720 | 0.720 |
| Accuracy_Rating | ExtraTrees | Education_Level | 0.004 | 0.013 | -0.023 | 0.029 | 0.680 | 3.520 | 0.600 | 0.052 | 2.000 | 0.880 |
| Accuracy_Rating | ExtraTrees | User_Type | 0.003 | 0.006 | -0.014 | 0.013 | 0.840 | 3.760 | 0.520 | 0.021 | 5.480 | 0.000 |
| Accuracy_Rating | ExtraTrees | Gender | 0.003 | 0.016 | -0.024 | 0.035 | 0.600 | 4.280 | 0.400 | 0.043 | 3.120 | 0.520 |
| Accuracy_Rating | ExtraTrees | Age | 0.002 | 0.005 | -0.008 | 0.012 | 0.760 | 4.400 | 0.320 | 0.003 | 6.720 | 0.000 |
| Accuracy_Rating | ExtraTrees | AI_Usage_Hours_Per_Day | 0.000 | 0.006 | -0.013 | 0.009 | 0.600 | 4.880 | 0.280 | 0.006 | 6.400 | 0.000 |
| Accuracy_Rating | ExtraTrees | Work_or_Study_Hours_Per_Day | 0.001 | 0.004 | -0.008 | 0.007 | 0.720 | 5.000 | 0.240 | 0.002 | 7.200 | 0.000 |
| Accuracy_Rating | ExtraTrees | AI_Purpose | -0.009 | 0.012 | -0.028 | 0.012 | 0.280 | 6.760 | 0.040 | 0.037 | 2.360 | 0.880 |
| Productivity_Score | RandomForest | AI_Usage_Hours_Per_Day | 0.946 | 0.099 | 0.734 | 1.096 | 1.000 | 1.000 | 1.000 | 1.234 | 1.000 | 1.000 |
| Productivity_Score | RandomForest | Work_or_Study_Hours_Per_Day | 0.012 | 0.015 | -0.008 | 0.038 | 0.840 | 3.400 | 0.640 | 0.084 | 2.200 | 0.960 |
| Productivity_Score | RandomForest | AI_Purpose | 0.001 | 0.006 | -0.012 | 0.008 | 0.680 | 4.200 | 0.400 | 0.051 | 3.440 | 0.480 |
| Productivity_Score | RandomForest | Age | -0.001 | 0.013 | -0.030 | 0.014 | 0.480 | 4.960 | 0.400 | 0.040 | 3.760 | 0.440 |
| Productivity_Score | RandomForest | User_Type | -0.000 | 0.003 | -0.007 | 0.003 | 0.600 | 5.080 | 0.160 | 0.032 | 6.760 | 0.000 |
| Productivity_Score | RandomForest | Gender | -0.002 | 0.006 | -0.015 | 0.004 | 0.400 | 5.400 | 0.160 | 0.010 | 6.480 | 0.040 |
| Productivity_Score | RandomForest | Education_Level | -0.002 | 0.003 | -0.007 | 0.002 | 0.280 | 5.560 | 0.160 | 0.020 | 5.880 | 0.040 |
| Productivity_Score | RandomForest | AI_Tool | -0.003 | 0.005 | -0.016 | 0.002 | 0.120 | 6.400 | 0.080 | 0.022 | 6.480 | 0.040 |
| Satisfaction_Score | RandomForest | AI_Usage_Hours_Per_Day | 0.313 | 0.073 | 0.140 | 0.422 | 1.000 | 1.000 | 1.000 | 0.739 | 1.000 | 1.000 |
| Satisfaction_Score | RandomForest | Age | 0.016 | 0.016 | -0.013 | 0.043 | 0.920 | 2.760 | 0.840 | 0.141 | 2.840 | 0.800 |
| Satisfaction_Score | RandomForest | Work_or_Study_Hours_Per_Day | 0.002 | 0.014 | -0.025 | 0.024 | 0.640 | 4.840 | 0.440 | 0.120 | 3.280 | 0.680 |
| Satisfaction_Score | RandomForest | AI_Tool | -0.000 | 0.008 | -0.017 | 0.011 | 0.640 | 5.200 | 0.160 | 0.054 | 5.120 | 0.080 |
| Satisfaction_Score | RandomForest | Gender | 0.001 | 0.008 | -0.012 | 0.014 | 0.560 | 5.200 | 0.320 | 0.045 | 6.080 | 0.000 |
| Satisfaction_Score | RandomForest | User_Type | -0.000 | 0.005 | -0.009 | 0.006 | 0.560 | 5.560 | 0.080 | 0.012 | 7.880 | 0.000 |
| Satisfaction_Score | RandomForest | Education_Level | -0.003 | 0.012 | -0.030 | 0.016 | 0.520 | 5.640 | 0.160 | 0.080 | 4.280 | 0.280 |
| Satisfaction_Score | RandomForest | AI_Purpose | -0.002 | 0.010 | -0.025 | 0.010 | 0.560 | 5.800 | 0.000 | 0.033 | 5.520 | 0.160 |
| Time_Saved_Hours_Per_Week | RandomForest | AI_Usage_Hours_Per_Day | 2.583 | 0.358 | 1.975 | 3.150 | 1.000 | 1.000 | 1.000 | 2.945 | 1.000 | 1.000 |
| Time_Saved_Hours_Per_Week | RandomForest | AI_Purpose | 0.007 | 0.023 | -0.034 | 0.042 | 0.640 | 4.000 | 0.640 | 0.096 | 3.160 | 0.600 |
| Time_Saved_Hours_Per_Week | RandomForest | AI_Tool | 0.003 | 0.014 | -0.024 | 0.031 | 0.720 | 4.080 | 0.480 | 0.073 | 4.160 | 0.400 |
| Time_Saved_Hours_Per_Week | RandomForest | Gender | 0.001 | 0.013 | -0.026 | 0.028 | 0.640 | 4.480 | 0.280 | 0.020 | 6.080 | 0.080 |
| Time_Saved_Hours_Per_Week | RandomForest | User_Type | -0.002 | 0.003 | -0.010 | 0.001 | 0.200 | 5.200 | 0.000 | 0.003 | 7.960 | 0.000 |
| Time_Saved_Hours_Per_Week | RandomForest | Work_or_Study_Hours_Per_Day | -0.014 | 0.039 | -0.104 | 0.023 | 0.400 | 5.560 | 0.320 | 0.068 | 3.480 | 0.640 |
| Time_Saved_Hours_Per_Week | RandomForest | Age | -0.006 | 0.019 | -0.034 | 0.030 | 0.320 | 5.720 | 0.240 | 0.059 | 4.240 | 0.280 |
| Time_Saved_Hours_Per_Week | RandomForest | Education_Level | -0.006 | 0.009 | -0.025 | 0.008 | 0.200 | 5.960 | 0.040 | 0.036 | 5.920 | 0.000 |

SHAP validation:
| outcome | model | n_rows_explained | n_features_transformed | shap_columns_match_features | feature_names_have_expected_prefixes | background | spearman_agreement_shap_vs_permutation |
|---|---|---|---|---|---|---|---|
| Productivity_Score | RandomForest | 272 | 31 | True | True | TreeExplainer tree-path-dependent (no background sample) | 0.905 |
| Accuracy_Rating | ExtraTrees | 272 | 31 | True | True | TreeExplainer tree-path-dependent (no background sample) | 0.381 |
| Satisfaction_Score | RandomForest | 279 | 31 | True | True | TreeExplainer tree-path-dependent (no background sample) | 0.714 |
| Time_Saved_Hours_Per_Week | RandomForest | 276 | 31 | True | True | TreeExplainer tree-path-dependent (no background sample) | 0.548 |

## 9. Subgroup analysis
| outcome | model | group | n_respondents | MAE_mean | R2_mean | bias_mean | rel_gain_vs_Dummy_pct | gain_diff_S_minus_P_pct_points | gain_diff_CI_low | gain_diff_CI_high | gain_diff_p_BH | subgroup_caution |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Accuracy_Rating | Dummy | Student | 141 | 0.723 | -0.007 | 0.054 | 0.000 |  |  |  |  |  |
| Accuracy_Rating | Dummy | Professional | 131 | 0.772 | -0.007 | -0.058 | 0.000 |  |  |  |  |  |
| Accuracy_Rating | ExtraTrees | Student | 141 | 0.728 | -0.079 | 0.012 | -0.774 | -1.366 | -8.455 | 5.723 | 0.772 |  |
| Accuracy_Rating | ExtraTrees | Professional | 131 | 0.767 | -0.059 | -0.009 | 0.592 | -1.366 | -8.455 | 5.723 | 0.772 |  |
| Accuracy_Rating | RandomForest | Student | 141 | 0.726 | -0.039 | -0.002 | -0.457 | -1.190 | -5.462 | 3.083 | 0.714 |  |
| Accuracy_Rating | RandomForest | Professional | 131 | 0.766 | -0.032 | -0.016 | 0.733 | -1.190 | -5.462 | 3.083 | 0.714 |  |
| Accuracy_Rating | Ridge | Student | 141 | 0.730 | -0.031 | 0.035 | -0.944 | -0.214 | -1.351 | 0.922 | 0.772 |  |
| Accuracy_Rating | Ridge | Professional | 131 | 0.777 | -0.028 | -0.040 | -0.730 | -0.214 | -1.351 | 0.922 | 0.772 |  |
| Accuracy_Rating | Stacking | Student | 141 | 0.723 | -0.021 | 0.060 | -0.077 | -0.075 | -2.596 | 2.445 | 0.951 |  |
| Accuracy_Rating | Stacking | Professional | 131 | 0.772 | -0.019 | -0.058 | -0.002 | -0.075 | -2.596 | 2.445 | 0.951 |  |
| Productivity_Score | Dummy | Student | 142 | 1.518 | -0.010 | 0.048 | 0.000 |  |  |  |  |  |
| Productivity_Score | Dummy | Professional | 130 | 1.424 | -0.010 | -0.051 | 0.000 |  |  |  |  |  |
| Productivity_Score | ExtraTrees | Student | 142 | 0.918 | 0.634 | 0.071 | 39.397 | 5.508 | -6.136 | 17.151 | 0.531 |  |
| Productivity_Score | ExtraTrees | Professional | 130 | 0.938 | 0.553 | -0.094 | 33.890 | 5.508 | -6.136 | 17.151 | 0.531 |  |
| Productivity_Score | RandomForest | Student | 142 | 0.908 | 0.649 | 0.043 | 40.010 | 6.230 | -7.125 | 19.585 | 0.531 |  |
| Productivity_Score | RandomForest | Professional | 130 | 0.935 | 0.558 | -0.077 | 33.780 | 6.230 | -7.125 | 19.585 | 0.531 |  |
| Productivity_Score | Ridge | Student | 142 | 0.943 | 0.604 | 0.025 | 37.670 | 9.279 | -1.754 | 20.312 | 0.318 |  |
| Productivity_Score | Ridge | Professional | 130 | 1.021 | 0.469 | -0.030 | 28.391 | 9.279 | -1.754 | 20.312 | 0.318 |  |
| Productivity_Score | Stacking | Student | 142 | 0.907 | 0.648 | 0.043 | 40.075 | 6.445 | -5.588 | 18.479 | 0.531 |  |
| Productivity_Score | Stacking | Professional | 130 | 0.939 | 0.553 | -0.060 | 33.630 | 6.445 | -5.588 | 18.479 | 0.531 |  |
| Satisfaction_Score | Dummy | Student | 149 | 1.191 | -0.008 | -0.042 | 0.000 |  |  |  |  |  |
| Satisfaction_Score | Dummy | Professional | 130 | 1.219 | -0.011 | 0.047 | 0.000 |  |  |  |  |  |
| Satisfaction_Score | ExtraTrees | Student | 149 | 1.039 | 0.295 | -0.008 | 12.705 | 4.792 | -7.376 | 16.961 | 0.599 |  |
| Satisfaction_Score | ExtraTrees | Professional | 130 | 1.122 | 0.157 | 0.007 | 7.913 | 4.792 | -7.376 | 16.961 | 0.599 |  |
| Satisfaction_Score | RandomForest | Student | 149 | 1.026 | 0.312 | -0.024 | 13.706 | 6.204 | -5.770 | 18.177 | 0.531 |  |
| Satisfaction_Score | RandomForest | Professional | 130 | 1.125 | 0.144 | 0.013 | 7.503 | 6.204 | -5.770 | 18.177 | 0.531 |  |
| Satisfaction_Score | Ridge | Student | 149 | 1.020 | 0.308 | -0.004 | 14.170 | 5.139 | -8.659 | 18.937 | 0.599 |  |
| Satisfaction_Score | Ridge | Professional | 130 | 1.107 | 0.159 | 0.001 | 9.031 | 5.139 | -8.659 | 18.937 | 0.599 |  |
| Satisfaction_Score | Stacking | Student | 149 | 1.020 | 0.319 | -0.012 | 14.175 | 5.566 | -6.346 | 17.478 | 0.531 |  |
| Satisfaction_Score | Stacking | Professional | 130 | 1.112 | 0.165 | 0.013 | 8.608 | 5.566 | -6.346 | 17.478 | 0.531 |  |
| Time_Saved_Hours_Per_Week | Dummy | Student | 147 | 3.552 | -0.013 | -0.228 | 0.000 |  |  |  |  |  |
| Time_Saved_Hours_Per_Week | Dummy | Professional | 129 | 2.932 | -0.025 | 0.259 | 0.000 |  |  |  |  |  |
| Time_Saved_Hours_Per_Week | ExtraTrees | Student | 147 | 1.478 | 0.802 | 0.020 | 58.138 | 18.586 | 7.356 | 29.817 | 0.023 |  |
| Time_Saved_Hours_Per_Week | ExtraTrees | Professional | 129 | 1.761 | 0.638 | -0.021 | 39.552 | 18.586 | 7.356 | 29.817 | 0.023 |  |
| Time_Saved_Hours_Per_Week | RandomForest | Student | 147 | 1.521 | 0.792 | 0.063 | 56.878 | 15.927 | 3.177 | 28.676 | 0.066 |  |
| Time_Saved_Hours_Per_Week | RandomForest | Professional | 129 | 1.717 | 0.630 | -0.059 | 40.951 | 15.927 | 3.177 | 28.676 | 0.066 |  |
| Time_Saved_Hours_Per_Week | Ridge | Student | 147 | 1.500 | 0.799 | 0.010 | 57.404 | 20.886 | 8.913 | 32.860 | 0.023 |  |
| Time_Saved_Hours_Per_Week | Ridge | Professional | 129 | 1.847 | 0.620 | -0.012 | 36.518 | 20.886 | 8.913 | 32.860 | 0.023 |  |
| Time_Saved_Hours_Per_Week | Stacking | Student | 147 | 1.470 | 0.804 | 0.053 | 58.252 | 18.812 | 6.080 | 31.545 | 0.037 |  |
| Time_Saved_Hours_Per_Week | Stacking | Professional | 129 | 1.761 | 0.637 | -0.041 | 39.440 | 18.812 | 6.080 | 31.545 | 0.037 |  |

## 10. Sensitivity analysis
| scenario | Accuracy_Rating | Productivity_Score | Satisfaction_Score | Time_Saved_Hours_Per_Week |
|---|---|---|---|---|
| complete_case_predictors | -3.6 | 32.9 | -5.3 | 48.5 |
| education_labels_merged | -6.2 | 31.6 | 5.2 | 47.0 |
| excl_any_review_flag | -7.2 | 29.3 | -0.1 | 33.6 |
| excl_minors_age_lt18 | -6.4 | 34.4 | 5.8 | 45.8 |
| extended_with_country | 1.5 | 31.8 | 10.2 | 46.5 |
| extended_with_task_count_exploratory | -2.9 | 33.0 | 5.9 | 48.1 |
| full_sample_keep_extremes | -4.0 | 31.3 | 4.3 | 43.3 |
| no_sparse_categoricals | -5.0 | 35.0 | 7.7 | 48.8 |
| no_usage_hours_variable | -3.7 | -7.5 | -10.6 | -15.6 |
| primary | -3.8 | 32.3 | 6.6 | 47.2 |
| professionals_only | -1.9 | 29.9 | -4.5 | 32.1 |
| reduced_usage_plus_usertype | -2.4 | 36.9 | 7.1 | 48.0 |
| students_only | -9.6 | 33.5 | 8.3 | 54.1 |
| usage_hours_only | -1.8 | 38.3 | 8.5 | 50.0 |

Robustness verdicts:
| outcome | finding | share_of_data_scenarios | share_of_seed_cv_configs | verdict |
|---|---|---|---|---|
| Productivity_Score | Predictive gain >= 10% over baseline | 1.00 | 1.00 | Robust |
| Productivity_Score | No practical predictive gain (<= 2%) | 0.00 | 0.00 | Sensitive / not supported |
| Productivity_Score | Positive adjusted usage slope (95% CI above 0) | 1.00 |  | Robust |
| Productivity_Score | Usage slope compatible with zero (95% CI contains 0) | 0.00 |  | Sensitive / not supported |
| Accuracy_Rating | Predictive gain >= 10% over baseline | 0.00 | 0.00 | Sensitive / not supported |
| Accuracy_Rating | No practical predictive gain (<= 2%) | 1.00 | 1.00 | Robust |
| Accuracy_Rating | Positive adjusted usage slope (95% CI above 0) | 0.00 |  | Sensitive / not supported |
| Accuracy_Rating | Usage slope compatible with zero (95% CI contains 0) | 1.00 |  | Robust |
| Satisfaction_Score | Predictive gain >= 10% over baseline | 0.08 | 0.00 | Sensitive / not supported |
| Satisfaction_Score | No practical predictive gain (<= 2%) | 0.23 | 0.00 | Sensitive / not supported |
| Satisfaction_Score | Positive adjusted usage slope (95% CI above 0) | 0.92 |  | Robust |
| Satisfaction_Score | Usage slope compatible with zero (95% CI contains 0) | 0.08 |  | Sensitive / not supported |
| Time_Saved_Hours_Per_Week | Predictive gain >= 10% over baseline | 1.00 | 1.00 | Robust |
| Time_Saved_Hours_Per_Week | No practical predictive gain (<= 2%) | 0.00 | 0.00 | Sensitive / not supported |
| Time_Saved_Hours_Per_Week | Positive adjusted usage slope (95% CI above 0) | 1.00 |  | Robust |
| Time_Saved_Hours_Per_Week | Usage slope compatible with zero (95% CI contains 0) | 0.00 |  | Sensitive / not supported |

Primary vs full sample:
| outcome | usage_coef_primary | usage_CI_primary | usage_coef_full | usage_CI_full | usage_q_primary | usage_q_full | same_usage_conclusion |
|---|---|---|---|---|---|---|---|
| Productivity_Score | 0.683 | +0.589 to +0.777 | 0.467 | +0.041 to +0.893 | 0.000 | 0.063 | False |
| Accuracy_Rating | 0.002 | -0.052 to +0.056 | -0.004 | -0.044 to +0.036 | 0.931 | 0.853 | True |
| Satisfaction_Score | 0.393 | +0.318 to +0.468 | 0.251 | -0.032 to +0.535 | 0.000 | 0.110 | False |
| Time_Saved_Hours_Per_Week | 1.713 | +1.601 to +1.825 | 1.216 | +0.238 to +2.193 | 0.000 | 0.059 | False |

## 11. Limitations
- Cross-sectional design: no temporal ordering or causal identification.
- All outcomes and exposures are self-reported at one time point (common-method bias is likely).
- Small sample (primary N=286; outcome N between 272 and 279); wide intervals for subgroup/interaction analyses.
- Sampling frame, recruitment, consent and data provenance are undocumented; respondents under 18 are present (ethics/consent must be confirmed). Generalisability beyond this sample is unknown.
- Missing values (up to ~8% per variable) were imputed inside folds, never before cross-validation.
- Accuracy_Rating is ordinal with few levels; regression metrics treat distances as equal. Ordinal results are reported alongside.
- The >16 h/day plausibility rule is post-hoc; results are reported with and without it.
- User type is confounded with education level and AI purpose.
- Feature importance (permutation, SHAP) describes the fitted models, not causal effects.
- Very strong usage-outcome associations are unusual for survey data; verify provenance (real vs synthetic) before drawing substantive conclusions.
- Hyperparameters of the stack's base learners are tuned on the same outer-training rows that generate their cross-fitted predictions; this can slightly overstate the meta-features' quality but never uses outer-test data (verified by the canary test).

## 12. Conclusion (only what the analyses support)
- Outcomes predicted with a practically meaningful (>= 10% MAE) and statistically defensible gain over the baseline: Productivity_Score, Satisfaction_Score, Time_Saved_Hours_Per_Week.
- Outcomes without such a gain: Accuracy_Rating.
- Associations are described as 'associated with', never as effects of AI use.

## 13. Final scientific decision (answers generated from the tables above)
**1-4. Best individual model per outcome (inner-CV selection | lowest outer MAE, descriptive only)**  
Productivity_Score: RandomForest | RandomForest; Accuracy_Rating: ExtraTrees | RandomForest; Satisfaction_Score: Ridge | Ridge; Time_Saved_Hours_Per_Week: RandomForest | ExtraTrees

**5. Does stacking improve over the best individual model?**  
Productivity_Score: ΔMAE (Stacking − RandomForest) = +0.002 [-0.011, +0.014], q=0.858; Accuracy_Rating: ΔMAE (Stacking − ExtraTrees) = -0.000 [-0.020, +0.019], q=0.990; Satisfaction_Score: ΔMAE (Stacking − Ridge) = +0.002 [-0.018, +0.023], q=0.794; Time_Saved_Hours_Per_Week: ΔMAE (Stacking − RandomForest) = -0.007 [-0.044, +0.030], q=0.819

**6. Practically meaningful improvements (>=10% over baseline)?**  
Productivity_Score: 37.4%; Accuracy_Rating: -0.1%; Satisfaction_Score: 11.9%; Time_Saved_Hours_Per_Week: 50.6%

**7. Statistically defensible (corrected CI excludes 0 and BH q<0.05)?**  
Productivity_Score: beats Dummy=True, q=0.000; Accuracy_Rating: beats Dummy=False, q=0.965; Satisfaction_Score: beats Dummy=True, q=0.006; Time_Saved_Hours_Per_Week: beats Dummy=True, q=0.000

**8-9. Predictable / difficult outcomes**  
Predictable: Productivity_Score, Satisfaction_Score, Time_Saved_Hours_Per_Week. Difficult or not predictable: Accuracy_Rating.

**10-11. Consistent predictors and stability**  
Productivity_Score: AI_Usage_Hours_Per_Day (mean rank 1.00, top-3 in 100% of folds, mean importance +0.946); Accuracy_Rating: AI_Tool (mean rank 3.40, top-3 in 60% of folds, mean importance +0.005); Satisfaction_Score: AI_Usage_Hours_Per_Day (mean rank 1.00, top-3 in 100% of folds, mean importance +0.313); Time_Saved_Hours_Per_Week: AI_Usage_Hours_Per_Day (mean rank 1.00, top-3 in 100% of folds, mean importance +2.583). Rankings for outcomes without predictive skill are noise.

**12. Nonlinear relationships?**  
Productivity_Score: nested-F q=0.000 (curvature supported); Accuracy_Rating: nested-F q=0.334 (linear sufficient / not supported); Satisfaction_Score: nested-F q=0.083 (linear sufficient / not supported); Time_Saved_Hours_Per_Week: nested-F q=0.960 (linear sufficient / not supported)

**13. Students vs Professionals?**  
Outcome differences with BH q<0.05: 0 of 4; effect sizes (Hedges g) range -0.13 to +0.12; intervals do not exclude small-to-moderate differences.

**14. Are subgroup findings reliable?**  
Accuracy_Rating: gain difference S−P -1.4 pp [-8.5, +5.7], q=0.772; Accuracy_Rating: gain difference S−P -1.2 pp [-5.5, +3.1], q=0.714; Accuracy_Rating: gain difference S−P -0.2 pp [-1.4, +0.9], q=0.772; Productivity_Score: gain difference S−P +5.5 pp [-6.1, +17.2], q=0.531; Productivity_Score: gain difference S−P +6.2 pp [-7.1, +19.6], q=0.531; Productivity_Score: gain difference S−P +9.3 pp [-1.8, +20.3], q=0.318; Satisfaction_Score: gain difference S−P +4.8 pp [-7.4, +17.0], q=0.599; Satisfaction_Score: gain difference S−P +6.2 pp [-5.8, +18.2], q=0.531; Satisfaction_Score: gain difference S−P +5.1 pp [-8.7, +18.9], q=0.599; Time_Saved_Hours_Per_Week: gain difference S−P +18.6 pp [+7.4, +29.8], q=0.023; Time_Saved_Hours_Per_Week: gain difference S−P +15.9 pp [+3.2, +28.7], q=0.066; Time_Saved_Hours_Per_Week: gain difference S−P +20.9 pp [+8.9, +32.9], q=0.023. Subgroup n is small; treat as exploratory.

**15. Robust under sensitivity analyses?**  
Productivity_Score: Robust; Accuracy_Rating: Sensitive / not supported; Satisfaction_Score: Sensitive / not supported; Time_Saved_Hours_Per_Week: Robust

**16. Reliable enough for scientific interpretation?**  
Only for outcomes listed in 8–9 as predictable, and only as predictive associations in this sample; explanations are model descriptions.

**17. Strongest findings**  
Daily AI-use hours carries the predictive signal for the predictable outcomes; models beat the baseline there; results hold across the data-handling and seed/CV scenarios (see verdicts).

**18. Weakest findings**  
Satisfaction predictability (borderline), accuracy (none), subgroup contrasts and interactions (low power), and any claim that depends on the plausibility rule (post-hoc).

**19. What can legitimately be claimed**  
Associations and predictive performance in this self-reported sample, with CIs; stacking offers no demonstrated advantage unless Q5 shows a defensible gain; accuracy ratings were not predictable from the available variables.

**20. What to avoid**  
Causal language; 'AI improves productivity'; naming a single 'best' model as superior without the uncertainty tables; generalising beyond this sample; interpreting SHAP/permutation importance as effects of changing usage; reporting FAST_MODE numbers.


## Files
See README_output_guide.md for a description of every file in the ZIP.