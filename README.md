# MetsAge: Plasma metabolomic age prediction in 18,476 individuals

A stacking ensemble framework for predicting chronological age from plasma metabolomic profiles obtained by LDI-MS, and computing the metabolomic age acceleration (mAA) as a biological aging metric.

---

## Notebooks

The four notebooks are intended to be run **in order**, starting from the batch-corrected feature matrix (available on Dryad; see **Data** below). Each step's outputs feed the next.

| # | Notebook | Purpose |
|---|---|---|
| 01 | `01_feature_selection.ipynb` | Three-method feature selection (Random Forest importance, LassoCV, Mutual Information) → consensus 56 m/z features; hierarchical clustering and visualization. |
| 02 | `02_model_training.ipynb` | Stacking ensemble training with 11 base learners (LR, LASSO, Ridge, ElasticNet, SVM, KNN, XGBoost, CatBoost, LightGBM, ExtraTrees, RF) plus an MLP, combined via a Lasso meta-learner under 5-fold cross-validation. |
| 03 | `03_mAA_calculation.ipynb` | GAM-based bias correction of predicted age, computation of mAA, IQR-based categorisation (deceleration / normal / acceleration), and metabolite logistic-regression analyses. |
| 04 | `04_aging_clock_comparison.ipynb` | Benchmark against published aging-clock frameworks and the stacking ensemble. |

---

## Data

The data are deposited in two public repositories (per Science / Metabolomics Workbench / Dryad data-sharing policy):

| Resource | Repository | Identifier |
|---|---|---|
| **Raw mass spectra** (n = 18,476) | Metabolomics Workbench | Study `ST004741`, Project `PR003009` |
| **Batch-corrected feature matrix** (18,476 × 232 m/z, with chronological age) | Dryad | `10.5061/dryad.h44j0zpz0` |

---

## Environment

Tested with **Python 3.9.17** on Linux (Ubuntu 20.04, CentOS 7) and macOS 13.

### Option A — pip + venv

```bash
python3.9 -m venv venv
source venv/bin/activate           # Linux / macOS
pip install --upgrade pip
pip install -r requirements.txt
```

### Option B — conda / mamba

```bash
conda env create -f environment.yml
conda activate metsage
```

The model runs on CPU in roughly 30 minutes for one iteration.

---

## Pre-trained models (optional)

To reproduce downstream notebooks without retraining, download the pre-trained model archive from the GitHub Release:

```bash
mkdir -p analysis_results
wget https://github.com/Alltnl/MetsAge/releases/latest/download/model_training.tar.gz
tar -xzvf model_training.tar.gz -C analysis_results/
```

This places the artefacts under `analysis_results/model_training/`, which is the path expected by `02_model_training.ipynb` (inference cells) and `03_mAA_calculation.ipynb`.

The archive contains:
- `basemodels_cv/iteration_0/`: 11 ML base models × 5 CV folds + MLP × 5 folds
- `metamodels/iteration_0_meta_model.pkl`: Lasso meta-learner
- `stacking_features/`, `final_results/`, `lasso_coefficients/`: stacking-layer outputs
- `figures/`: SHAP summary

Compatibility: `scikit-learn 1.3.0`, `xgboost 2.0.3`, `catboost 1.2.2`, `lightgbm 4.2.0`, `torch 2.2.1`.