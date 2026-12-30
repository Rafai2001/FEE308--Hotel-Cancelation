# Which hotel bookings will be cancelled? — FEE308 Data Mining Final Project

**Author:** Rafai Rashid Muhumed (24040102046) · **Group:** RafaiRashidMuhumed (individual project, approved by the instructor)
**Course:** Data Mining (FEE308), Dr. Yıldız Karadayı, Istanbul Topkapı University, Fall 2026
**Route:** Classification · **Repository:** https://github.com/Rafai2001/FEE308-HotelCancellation
**Presentation video (YouTube):** https://youtu.be/6sYE_T8ih1U

## Summary
Using 87,228 real hotel bookings (after cleaning), the project predicts whether a booking will be cancelled from the information
available when it is made. Hotel revenue managers can use the predicted risk to decide how much to overbook and which bookings to confirm or ask for a deposit.

Following the course's *Final Project Assessment Criteria*, one shared data foundation and one evaluation protocol are used for every model:
a dummy model, three base models (logistic regression, decision tree, k-NN) and two ensembles (random forest, HistGradientBoosting),
each on the full feature set (186 encoded columns) and on an L1-selected subset (41 columns).

| Result (best model: HistGradientBoosting, full features) | Value |
|---|---|
| CV PR-AUC (primary metric, 5 folds) | 0.771 ± 0.005 |
| Test PR-AUC / ROC-AUC | 0.777 / 0.899 |
| Test F1 (cancelled class, threshold 0.54) | 0.713 (precision 0.650, recall 0.791) |
| Dummy model PR-AUC (floor) | 0.275 |

## Repository contents
| Path | What it is |
|---|---|
| `RafaiRashidMuhumed_24040102046_RafaiRashidMuhumed_FEE308_1.ipynb` | Notebook 1: dataset introduction, data dictionary, data quality, shared split, EDA |
| `RafaiRashidMuhumed_24040102046_RafaiRashidMuhumed_FEE308_2.ipynb` | Notebook 2: feature engineering and selection, dummy → base → ensemble models, comparison table, error analysis |
| `src/hotel_utils.py` | Shared loading, cleaning, feature construction and split functions used by both notebooks |
| `data/hotels.csv` | The dataset (CC BY 4.0, see Data attribution) |
| `data/data_dictionary.csv` | Data dictionary: description, type, unit, % missing and role of every column |
| `data/split_indices.csv` | The shared train/test split (row index → train/test), seed 42 |
| `results/` | CV results, test results, comparison table, subgroup results, permutation importance, sensitivity checks |
| `figures/` | All figures used in the notebooks and the report |
| `RafaiRashidMuhumed_24040102046_RafaiRashidMuhumed_FEE308_ProjectReport.pdf` | Final report |
| `RafaiRashidMuhumed_24040102046_RafaiRashidMuhumed_FEE308_ProjectOutline.pdf` | Project proposal (Week 10) |
| `RafaiRashidMuhumed_24040102046_RafaiRashidMuhumed_FEE308_Presentation.mp4` | Presentation video (also on YouTube: https://youtu.be/6sYE_T8ih1U) |
| `requirements.txt` | Python packages and versions |

## How to reproduce
1. Install Python 3.11 or newer (tested with Python 3.13.18), then the packages:
   ```bash
   pip install -r requirements.txt
   ```
2. Get the data. `data/hotels.csv` is already in the repository. If it is missing, the notebooks download it automatically from
   https://raw.githubusercontent.com/rfordatascience/tidytuesday/master/data/2020/2020-02-11/hotels.csv
3. Run the notebooks **from the repository root, in this order**, top to bottom:
   1. `RafaiRashidMuhumed_24040102046_RafaiRashidMuhumed_FEE308_1.ipynb` (about 10 s; creates `data/split_indices.csv`)
   2. `RafaiRashidMuhumed_24040102046_RafaiRashidMuhumed_FEE308_2.ipynb` (about 25 minutes on a 2-core laptop)

   Or from a terminal:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace RafaiRashidMuhumed_24040102046_RafaiRashidMuhumed_FEE308_1.ipynb
   jupyter nbconvert --to notebook --execute --inplace RafaiRashidMuhumed_24040102046_RafaiRashidMuhumed_FEE308_2.ipynb
   ```
All paths are relative, and every random step uses the seed 42, so the results in `results/` and in the report are reproduced exactly.

## Data attribution
N. Antonio, A. de Almeida, and L. Nunes, "Hotel booking demand datasets," *Data in Brief*, vol. 22, pp. 41–49, 2019,
doi: 10.1016/j.dib.2018.11.126. Licence: CC BY 4.0. The combined CSV is taken from the TidyTuesday project
(R4DS Online Learning Community, 2020): https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-02-11

## Team
| Member | Student number | Contribution |
|---|---|---|
| Rafai Rashid Muhumed | 24040102046 | Everything (individual project): data preparation, EDA, all models, evaluation, report, presentation |
