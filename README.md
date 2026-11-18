# Data Engineering and Advanced Data Analytics – exercise projects

## Datasets
- Regression: Craigslist used cars -> https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data
  (`vehicles.csv` is too big for GitHub: download it and put it in this folder. The cleaned version `exercise_project_3/vehicles_clean.csv` is included.)
- Classification: HR Analytics – job change of data scientists -> https://www.kaggle.com/datasets/arashnic/hr-analytics-job-change-of-data-scientists (`aug_train.csv`)

## Exercise project 3 – Feature engineering (`exercise_project_3/`)
| Notebook | Content |
|---|---|
| `data_preparation.ipynb` | Cleaning of the vehicles dataset, saves `vehicles_clean.csv` |
| `task1_high_cardinality.ipynb` | Task 1 – High cardinality: target encoding of `model` (18 419 categories) |
| `task2_interaction_features.ipynb` | Task 2 – Interaction features (car_age, miles_per_year, cylinders_x_age) + VIF test |
| `task3_pca.ipynb` | Task 3 – Feature reduction with PCA |

## Exercise project 4 – Noise and outliers (`exercise_project_4/`)
Uses `exercise_project_3/vehicles_clean.csv`.

| Notebook | Content |
|---|---|
| `task1_outliers.ipynb` | Task 1 – Outlier removal with IQR and Isolation Forest (rows before/after) |
| `task2_noise.ipynb` | Task 2 – Noise removal with RANSAC (noise visualized before/after) |
