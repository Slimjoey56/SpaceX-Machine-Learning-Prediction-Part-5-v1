# SpaceX Falcon 9 Landing Prediction

**An end-to-end data science project that predicts whether a Falcon 9 first stage will land successfully, from raw API and web data through SQL, visual analysis and maps to tuned machine learning models.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?logo=sqlite&logoColor=white)
![Folium](https://img.shields.io/badge/Folium-77B829)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## Why it matters

A Falcon 9 booster that lands can be reused, which is the main reason SpaceX launches cost far less than other providers'. Predicting whether a landing will succeed therefore helps estimate the cost of a launch. This is my capstone for the IBM Data Science Professional Certificate.

## Results at a glance

- **Baseline:** 66.7% of the 90 launches in the dataset landed successfully, so a model has to beat that figure to be useful.
- **Best model:** a tuned **Decision Tree** reached **88.9%** test accuracy and **88.8%** 10-fold cross-validation accuracy. Logistic Regression, SVM and KNN all scored 83.3% on the test set.
- **Honest caveat:** the test set holds only 18 launches, so one prediction moves accuracy by about 5.6 points. The gap between models comes down to a single launch, and the cross-validation scores are the more reliable comparison.
- **What drives success:** landing success rose from 0% before 2013 to 80–90% by 2017–2020, and GTO missions are the hardest at about 50%.

## Project stages

Each stage is a self-contained folder with its own notebook, README and `requirements.txt`.

| # | Stage | What it does |
|:-:|---|---|
| 1 | [Data collection: REST API](01-data-collection-api/) | Pulls launch records from the SpaceX API and enriches them through linked endpoints |
| 2 | [Data collection: web scraping](02-web-scraping/) | Scrapes Falcon 9 launch tables from a fixed Wikipedia snapshot with BeautifulSoup |
| 3 | [Data wrangling](03-data-wrangling/) | Profiles the data and turns eight landing outcomes into a binary `Class` label |
| 4 | [SQL analysis](04-sql-analysis/) | Answers ten business questions with SQL on a SQLite database |
| 5 | [Visual analysis and features](05-eda-visualisation/) | Charts what drives landing success and one-hot encodes the model features |
| 6 | [Launch site maps](06-launch-site-maps/) | Maps launch sites and outcomes with Folium and measures distances to coast, roads and cities |
| 7 | [Machine learning](07-machine-learning/) | Tunes and compares four classifiers with `GridSearchCV` |

## Run it

```bash
git clone https://github.com/Slimjoey56/spacex-falcon9-landing-prediction.git
cd spacex-falcon9-landing-prediction
pip install -r requirements.txt
jupyter notebook
```

Then open any stage's notebook. Each stage can also be installed on its own from its folder's `requirements.txt`.

> GitHub doesn't render the Folium maps in stage 6. Run that notebook locally, or open it on [nbviewer.org](https://nbviewer.org).

## History

The stages were first published as seven separate repositories and were merged here with their full commit history.

## Author

**Jehosaphat Brobbey Impiani**
[GitHub](https://github.com/Slimjoey56) · [LinkedIn](https://www.linkedin.com/in/jehosaphat-brobbey-impiani-9797b8252/)
