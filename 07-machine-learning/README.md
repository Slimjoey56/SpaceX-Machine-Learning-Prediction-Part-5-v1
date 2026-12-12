# SpaceX Falcon 9 Landing Prediction: Machine Learning

**Four classification models tuned and compared to predict whether a Falcon 9 first stage will land successfully.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## Overview

This is the final stage of the SpaceX capstone. Using the cleaned and feature-engineered launch data from earlier stages (flight number, payload mass, orbit, launch site, booster details and reuse history), I trained and tuned four classifiers to predict the landing outcome (`Class`: 1 = landed, 0 = failed).

## Method

1. Standardised the features with `StandardScaler`.
2. Split the data 80/20 into training and test sets (`random_state=2`).
3. Tuned each model with `GridSearchCV` using **10-fold cross-validation**.
4. Compared the tuned models on the held-out test set.

## Results

| Model | Best hyperparameters | CV accuracy | Test accuracy |
|---|---|---:|---:|
| Logistic Regression | `C=0.01, penalty=l2, solver=lbfgs` | 0.846 | 0.833 |
| Support Vector Machine | `kernel=sigmoid, C=1.0, gamma=0.032` | 0.848 | 0.833 |
| **Decision Tree** | `criterion=entropy, max_depth=10, splitter=best` | **0.888** | **0.889** |
| K-Nearest Neighbours | `n_neighbors=10, p=1` | 0.848 | 0.833 |

**Takeaways**

- The **Decision Tree** scored highest on both cross-validation and the test set.
- The test set has only **18 launches**, so one prediction is worth about 5.6 percentage points. The difference between the models comes down to a single launch and is not statistically meaningful. Cross-validation scores are the more reliable comparison.
- Next step: re-evaluate the models with repeated cross-validation, or on more launch data, to get a more stable comparison.

## Run it

```bash
git clone https://github.com/Slimjoey56/SpaceX-Machine-Learning-Prediction-Part-5-v1.git
cd SpaceX-Machine-Learning-Prediction-Part-5-v1
pip install -r requirements.txt
jupyter notebook SpaceX-Machine-Learning-Prediction-Part-5-v1.ipynb
```

The notebook downloads its prepared datasets from IBM's course storage.

## Part of the SpaceX Falcon 9 landing prediction project

This repository is one stage of an end-to-end data science project (the IBM Data Science Professional Certificate capstone) that predicts whether a Falcon 9 first stage will land successfully. A successful landing allows the booster to be reused, which is the main reason SpaceX launches cost far less than other providers'.

| # | Stage | Repository |
|:-:|---|---|
| 1 | Data collection from the SpaceX REST API | [SpaceX-Launch-Data-Collection-and-Wrangling](https://github.com/Slimjoey56/SpaceX-Launch-Data-Collection-and-Wrangling) |
| 2 | Data collection by web scraping Wikipedia | [SpaceX-Launch-Data-Web-Scraping](https://github.com/Slimjoey56/SpaceX-Launch-Data-Web-Scraping) |
| 3 | Data wrangling and outcome labelling | [SpaceX-Falcon-9-Data-Wrangling](https://github.com/Slimjoey56/SpaceX-Falcon-9-Data-Wrangling) |
| 4 | Exploratory analysis with SQL | [spacex-launch-data-sql-analysis](https://github.com/Slimjoey56/spacex-launch-data-sql-analysis) |
| 5 | Exploratory analysis with visualisation | [spacex_launch_data_eda](https://github.com/Slimjoey56/spacex_launch_data_eda) |
| 6 | Launch site mapping with Folium | [SpaceX-Launch-Site-Location-Analysis](https://github.com/Slimjoey56/SpaceX-Launch-Site-Location-Analysis) |
| **7** | **Machine learning prediction** | **[SpaceX-Machine-Learning-Prediction-Part-5-v1](https://github.com/Slimjoey56/SpaceX-Machine-Learning-Prediction-Part-5-v1)** ← you are here |

## Author

**Jehosaphat Brobbey Impiani**
[GitHub](https://github.com/Slimjoey56) · [LinkedIn](https://www.linkedin.com/in/jehosaphat-brobbey-impiani-9797b8252/)
