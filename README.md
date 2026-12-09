# NetThreat

**Linking network anomalies to cyberattacks.** CMPT 455 Data Mining, Fall 2026, final project.
Author: Japdeep Sidhu.

The project applies clustering, outlier detection, feature selection, classification and hyperparameter
tuning to the UNSW-NB15 network-traffic dataset. Each connection is classified as normal traffic or an
attack (`label`), and `attack_cat` (the attack type) is used to interpret the results.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jap-Sidhu/NetThreat/blob/main/notebooks/final/NetThreat_Final.ipynb)

## Where things are

| Path | Contents |
|---|---|
| [`notebooks/final/NetThreat_Final.ipynb`](notebooks/final/NetThreat_Final.ipynb) | **Final delivery:** all of Sections 4.1–4.5, with outputs |
| [`notebooks/Japdeep_EDA.ipynb`](notebooks/Japdeep_EDA.ipynb) | EDA and preprocessing milestone |
| [`dataset/`](dataset/) | UNSW-NB15 training and testing CSV files (unchanged from the official source) |
| [`figures/final/`](figures/final/) | Figures saved by the final notebook, named by section (`4_1_...` to `4_5_...`) |
| [`Project Proposal/`](Project%20Proposal/) | Project proposal and related work |
| [`reports/`](reports/) | Written reports |

## Final notebook: sections

| Notebook section | Course section | Method |
|---|---|---|
| 0. Setup and data loading | – | Loads both official partitions |
| 1. Cluster analysis | 4.1 | K-Means (k chosen by silhouette), evaluated with silhouette, Calinski-Harabasz, Davies-Bouldin, ARI and NMI; PCA and t-SNE plots |
| 2. Outlier detection | 4.2 | Isolation Forest; outliers plotted and analysed; classifier trained with and without them |
| 3. Feature selection | 4.3 | Mutual information (top-K predictors); Random Forest with and without selection |
| 4. Classification | 4.4 | Random Forest; 5-fold cross-validation and official test partition; confusion matrix and ROC curves |
| 5. Hyperparameter tuning | 4.5 | Random search over Random Forest hyperparameters; results before and after tuning |

Data used: the official UNSW-NB15 partitions, `UNSW_NB15_training-set.csv` (175,341 rows) for all
fitting and cross-validation and `UNSW_NB15_testing-set.csv` (82,332 rows) only for final evaluation.

## How to run

The notebook runs top to bottom with **Run all**; no settings need to be changed. All random steps use a
fixed seed (`RANDOM_SEED = 459`), so results are reproducible. A full run takes about **6 minutes** on an
8-core laptop and about **15–25 minutes** on the free Colab tier (2 CPU cores).

**Data loading.** If the notebook finds the repository's `dataset/` folder (when run inside a clone of
this repository), it reads the CSV files from there. Otherwise, as in Colab or Kaggle, it reads the same
files directly from this public GitHub repository. No manual download or upload is needed.

### Google Colab

1. Click the **Open in Colab** badge above (or in Colab: *File → Open notebook → GitHub*, enter
   `Jap-Sidhu/NetThreat`, choose `notebooks/final/NetThreat_Final.ipynb`).
2. *Runtime → Run all*.

All required packages are pre-installed in Colab.

### Kaggle

1. *Create → New Notebook*, then *File → Import Notebook → GitHub* and enter
   `Jap-Sidhu/NetThreat`, choosing `notebooks/final/NetThreat_Final.ipynb`.
2. In the notebook settings panel, turn **Internet on** (needed to read the CSV files from GitHub).
3. *Run All*.

### Locally (VS Code or Jupyter)

Requires Python 3.11 or newer.

```bash
git clone https://github.com/Jap-Sidhu/NetThreat.git
cd NetThreat
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Then open `notebooks/final/NetThreat_Final.ipynb`, select the `.venv` kernel and run all cells. Figures
are written to `figures/final/`.

The saved outputs were produced with Python 3.14, numpy 2.5, pandas 3.1, scikit-learn 1.9,
matplotlib 3.11 and seaborn 0.13.

## Dataset

UNSW-NB15, Moustafa and Slay, UNSW Canberra Cyber Range Lab:
https://research.unsw.edu.au/projects/unsw-nb15-dataset. See [`dataset/README.md`](dataset/README.md).

## Repository history

The project was moved from an earlier repository (first commit, "Transfered from old repo"); the
earlier commit history is not included here. The project was started by a two-person team; the final
delivery was completed by Japdeep Sidhu alone. There were also earlier notebooks, but they had been
written jointly, so I decided to start again from scratch in a single notebook for the final version.