# Reviewer issue -> fix log (main.tex v4)
| Issue | Fix |
|---|---|
| Title too long / overclaims | "AI Use and Perceived Productivity Outcomes: An Explainable ML Comparison of Students and Professionals" |
| Abstract wording | "limited evidence", "perceived/self-reported" repeated, "most of the observed predictive performance", "no evaluated model showed meaningful improvement" for accuracy; "No statistically significant difference was detected" |
| Intro gap overclaim, no objective, result in contributions | Gap scoped to "non-systematic search"; explicit objective + non-causal scope; 3 contributions without results (no new algorithm claimed) |
| Lit review unstructured | 3 strands (objective experiments / perceived surveys / predictive modelling) + "What remains unresolved" |
| Data provenance / ethics / minors / questionnaire | New Sec. III-A with bold fill-in list (YOU must supply); minors: counted, kept, removed in a scenario (result reported) |
| Post-hoc >16 h rule | Justified (<8 h sleep), 2 cases named, N=288 treated as first-class sensitivity, precision loss quantified |
| N inconsistencies | Sample-flow table (300->288->286) + per-result n in captions (265-272, 198-203, 234-241) |
| Missingness / imputation | Per-variable %, 61.9% complete, median/most-frequent, outcomes never imputed |
| BH families, bootstrap, NB, clustered bootstrap | Described in III-C / III-E |
| Proportional-odds | Parallel-lines check shown to be violated for sparse terms -> exploratory only |
| Hyper-parameters / preprocessing / stratification / seeds / stacking | Search-space table, stratification (user type x tercile), seeds (42, 42+split), 3-step cross-fitting |
| 10%/2% thresholds | Labelled operational conventions; continuous gains reported; robustness to cut-offs stated |
| 14 scenarios, 32 checks, "robust" | Scenario-definition table; checks listed by category; analysis-specific robustness criterion over 13 usage-retaining scenarios |
| SHAP rank agreement / XAI causal | Defined (Spearman over 8 predictors); predictive-attribution wording |
| Results overclaims | "no detectable", power/MDE (|g|>=0.33), confounding in group text, exploratory subgroup, ablation = predictive-feature ablation |
| Common-method bias, assoc/prediction/causation | New Discussion paragraphs; accuracy-null hypotheses |
| Limitations / conclusion | Provenance moved to methods; rule impact quantified; framework-specific conclusion; targeted future work |
| Figures/tables | Self-contained captions; scenario labels defined; each tied to a claim |
| References | DOI added for Connell Pensky; Cui (vol/pages 2026), BIS (no DOI) still to verify |
