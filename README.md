# AI Use and Perceived Productivity Outcomes: students vs professionals

Code, aggregate results and manuscript source for a cross-sectional survey study (N = 286; 150 students, 136 professionals)
of four **self-reported** outcomes (productivity, accuracy, satisfaction, weekly time saved), using inferential statistics and a
leakage-controlled predictive protocol (repeated nested CV 5x5, Optuna, cross-fitted stacking, permutation importance, TreeSHAP, 14 sensitivity scenarios).
All findings are associations in self-reported data, **not causal effects**.

## Layout
| Path | Content |
|---|---|
| `paper/` | `main.tex` (IEEEtran conference format) and `figs/` |
| `code/` | Colab notebook (V2.2 Optuna + stacking), earlier notebook, `tost_equivalence.py`, `environment_pip_freeze.txt` |
| `results/V3/` | Aggregate outputs (tables, metrics, robustness, validation checks, figures). No row-level data |
| `data/` | Empty on purpose, see `data/README.md` |
| `docs/` | Reviewer-issue fix log |

## Reproduce
1. Add the original CSV to `data/`.
2. Open `code/AI_Usage_Experiment_V2_2_Optuna_Stacking.ipynb` in Colab (seed 42; Python 3.13, scikit-learn 1.6.1, SHAP 0.54.1).
3. Equivalence test: `python code/tost_equivalence.py <cleaned_dataset.csv>`.
4. Paper: `cd paper && pdflatex main.tex` (needs `IEEEtran`).

## Known gaps (to fill before release)
- Data provenance, consent and ethics statement (paper Sec. III-A).
- The V3 notebook that generated `results/V3/` is not in this repo yet; add it so the results are fully traceable.
- Cui et al. volume/pages and BIS DOI in the references are unverified.

## Licence
Code: MIT (see `LICENSE`), change if you prefer another. Paper text and figures: CC BY 4.0 unless the publisher requires otherwise.
