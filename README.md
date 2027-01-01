# Real Estate Price Analysis

![Python](https://img.shields.io/badge/Python-3-blue) ![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458) ![scikit-learn](https://img.shields.io/badge/scikit--learn-modeling-F7931E) ![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626)

An end-to-end data analysis project on apartment sale listings in Almaty, Kazakhstan, collected from [krisha.kz]: data cleaning, exploratory analysis, visualization and price modeling.

## 📌 Contents
- [Objectives](#-objectives)
- [Dataset](#-dataset)
- [Project structure](#-project-structure)
- [Workflow](#-workflow)
- [Key findings](#-key-findings)
- [Modeling](#-modeling)
- [Getting started](#-getting-started)
- [Limitations](#-limitations)
- [Future work](#-future-work)
- [Author](#-author)

## Objectives
1. Understand how apartment prices differ across Almaty districts and apartment sizes.
2. Predict the price of an apartment from its characteristics.
3. Classify whether a listing is priced above or below the median.

## Dataset
The raw file has 2,603 listings; the cleaned file has 2,325 after removing rows with missing values.

| Column | Description |
|---|---|
| `price_kzt` | Listing price in tenge |
| `rooms` | Number of rooms |
| `area_total` | Total area, m² |
| `floor` | Apartment floor |
| `floors_total` | Floors in the building |
| `district` | City district |
| `price_per_m2` | `price_kzt / area_total` |

## 📁 Project structure
```text
├── Data_collection_cleaning_analysis.ipynb   # cleaning and analysis
├── Visualization_modeling.ipynb              # charts and models
├── krisha_almaty_raw.csv
├── krisha_almaty_cleaned.csv
├── requirements.txt
└── README.md
```

## Workflow
1. **Cleaning:** missing values removed, data types fixed.
2. **Transformation:** min-max scaling, z-score standardization, price binning.
3. **Analysis:** grouping by district and rooms, pivot table, correlation matrix.
4. **Visualization:** histogram, box plots, count and bar plots, scatter plot, line plot, heatmap, treemap.
5. **Additional methods:** sentiment analysis and word cloud; time series decomposition and ETS forecast (on synthetic data).
6. **Modeling:** Linear Regression and K-Nearest Neighbors.

## Key findings
- The median listing price is **42.5 million KZT**.

| District | Listings | Median price, million KZT | Median price per m², thousand KZT |
|---|---|---|---|
| Medeu | 215 | 75.0 | 985 |
| Bostandyk | 491 | 65.0 | 896 |
| Almaly | 317 | 48.0 | 800 |
| Auezov | 369 | 42.0 | 704 |
| Nauryzbai | 297 | 34.5 | 615 |
| Zhetysu | 109 | 31.5 | 591 |
| Alatau | 343 | 32.5 | 581 |
| Turksib | 184 | 30.8 | 570 |

## Modeling
Both models use an 80/20 train/test split (`random_state=42`), one-hot encoded districts and standardized features.

| Model | Target | Metric | Notebook | Without `price_per_m2` |
|---|---|---|---|---|
| Linear Regression | Price | R² | 0.96 | 0.68 |
| Linear Regression | Price | MAE, million KZT | 6.8 | 13.5 |
| KNN (k=3) | Above median price | Accuracy | 90.8% | 86.5% |

> **Note on target leakage:** `price_per_m2` is calculated from the price, so it should not be used as a feature. The last column is the realistic estimate. To reproduce it, also drop `price_per_m2` from `X` in the notebook.

## 🚀 Getting started
```bash
git clone https://github.com/OMukhammed/Real-Estate-DataAnalysis-MachineLearning.git
cd Real-Estate-DataAnalysis-MachineLearning
pip install -r requirements.txt
python -m nltk.downloader stopwords wordnet
jupyter notebook
```
Run the cleaning notebook first, then the visualization and modeling notebook.

## Limitations
- Prices are asking prices from listings, not final sale prices.
- The text reviews and time series prices are synthetic and say nothing about the real market.
- Some identical rows remain and may be duplicate listings.
- K was compared on the test set, so KNN accuracy may be optimistic.

## Future work
- Remove the leaked feature and duplicates in the notebooks.
- Use cross-validation to choose model settings.
- Try Random Forest and gradient boosting.
- Add features such as building year and location.

## 👤 Author
**Otegen Mukhammed Information Systems | SDU University**
