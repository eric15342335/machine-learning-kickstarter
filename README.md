# Machine Learning template

This repository stores my machine learning kickstarter package lists.

## Usage

Clone this repository and run `uv sync`. It should automatically install suitable Python version, download all packages and set up virtual environment in one shot.

## Machine Learning

Exploratory Data Analysis (EDA):

* `pandas`: Why not?
* `numpy`: Golden duo with `pandas`.
* `pyarrow`: Basically compressed `csv` in binary format.
* `matplotlib`: No need to explain why.
* `seaborn`: Better looking plots than `matplotlib`.
* `plotly`: I sometimes use this with `optuna-dashboard`. But I don't think there is a strong reason to install this.
* `statsmodels`: Useful when calculating KL-divergence (e.g. on parameter weight distributions before/after training).

Speed boost (Data Pipeline):

* `jupyter`: Basically the major reason to use `jupyter` is because it keeps your imports loaded in memory. So you don't need to re-import packages every time you run a cell.
* `notebook`: Probably just install the same set of packages as `jupyter`.
* `ipykernel`: Required to launch Jupyter notebooks in VSCode IDE.
* `pip`: Just in case VSCode wants to install stuff, but it doesn't want to use `uv`.

Baseline models:

* `scikit-learn`: Everyone use this. You could manage data splitting for cross validation (e.g. `StratifiedGroupKFold(...)`), train baseline models (e.g. `LogisticRegressionCV().fit(...)`) or perform data cleaning (e.g. `VarianceThreshold(threshold=0.0)`), etc.

Text corpus data:

* `nltk`: Text data cleaning (stopword removal, lemmatization, steming, etc).
  - You could use `spacy` which supposed to be more modern, but it is slower (since you need to load models instead of if-else rules).
  - I would move on to using pretrained (Modern)-BERT text encoders from huggingface `transformers` if I want greater (not guaranteed, potential) performance.

Quality of life (Training):

* `tqdm`: Progress bar for training loops.
* `rich`: `tqdm` Pro Max with extremely colorful display. Highly recommended for your eyes.

Quality of life (Codebase):

* `ruff`: Linter. You use it by `ruff check . --fix`, `ruff format .`.
* `isort`: Makes your Python imports more organized.
* `pylint`: Stricter linter. Useful to let AI fix his own poorly written code.

Tree-based models:

* `lightgbm`: Extremely fast. You could train this on 1 seconds on small datasets.
  - You could use `xgboost`, but I don't like slow training speed.
* `catboost`: When stacking/ensembling, I found it pretty much improve diversity without degrading `AUROC` performance (competitive with `lightgbm`). It tunes much slower though.

Hyper-parameter optimization:

* `optuna`: Cool library with `TPESampler` and pruners (to speed up optimal hyperparameter searching).
* `optuna-dashboard`: Something like `tensorboard` but for hyper-opt.
* `optuna-integration`

## Deep Learning

```bash
uv add torch torchvision --extra-index-url https://download.pytorch.org/whl/cu130 --index-strategy unsafe-best-match -U
```

This specific command was needed on Windows + `uv` package installer.
We need `--index-strategy unsafe-best-match` because sometimes PyTorch indexes does not have Windows-compatible wheel listing for its dependencies (e.g. `markupsafe`).

I don't think Linux distributions will need this flag.

## Worth to mention

* `autogluon`: Automatic Machine Learning. A good library when you are lazy and just want to use compute to cancel out development time.
