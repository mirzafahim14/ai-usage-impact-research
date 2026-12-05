# V3 Output Guide (Optuna + stacking, repeated nested CV)
**Start with** `results_report.md` (or `results_report.docx`) — it answers the 20 final scientific questions from the tables. PDF not generated here (LibreOffice not available): open results_report.docx in Word/Google Docs and export to PDF.

| Folder / file | What it is |
|---|---|
| `tables/table01..table12*.csv` | The 12 required publication tables (T7 = Optuna best parameters, T8 = nested-CV performance, T9 = comparison uncertainty, T10 = explainability, T11 = subgroup performance, T12a-d = sensitivity). |
| `model_comparison.csv`, `repeated_nested_cv_metrics.csv` | Per-model summaries and every outer-fold metric (incl. train MAE, bias). |
| `pairwise_model_comparisons.csv`, `bootstrap_model_comparisons.csv` | Corrected resampled t and subject-level clustered bootstrap comparisons (BH within outcome). |
| `oof_predictions.csv`, `cv_test_row_assignments.csv` | Out-of-fold predictions and which rows were test rows in each split. |
| `optuna_*` | All Optuna trials, search spaces, parameter importance. |
| `stacking_*` | Cross-fitted meta-training matrices, meta-coefficients, shuffled-meta-feature importance. |
| `ordinal_prediction_comparison.csv`, `smote_decision.csv` | Ordinal accuracy track and the SMOTE decision. |
| `permutation_importance.csv`, `importance_stability.csv`, `shap_*` | Held-out permutation importance, TreeSHAP, fold-level stability and validation. |
| `sensitivity_*`, `robustness_summary.csv`, `primary_vs_full_sample.csv` | Sensitivity analyses and verdicts. |
| `*_figures/` | Every figure as PNG (200 dpi) and PDF (vector). |
| `validation_checks.csv`, `run_metadata.json`, `environment_pip_freeze.txt` | Automated checks and reproducibility information. |

Interpret everything as associations/predictions in a cross-sectional self-reported sample, not causal effects. Never report FAST_MODE output.
