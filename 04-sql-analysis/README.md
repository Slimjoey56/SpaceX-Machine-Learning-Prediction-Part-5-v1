# SpaceX Launch Analysis with SQL

**Answering ten business questions about SpaceX launches with SQL queries on a SQLite database, run from Jupyter.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-SQLite-003B57?logo=sqlite&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## Questions and findings

| Question | Finding |
|---|---|
| Which launch sites are used? | 4 sites: CCAFS LC-40, CCAFS SLC-40, KSC LC-39A, VAFB SLC-4E |
| Total payload launched for NASA (CRS) | **45,596 kg** |
| Average payload of booster F9 v1.1 | **2,928.4 kg** |
| First successful ground-pad landing | **22 December 2015** |
| Boosters with a drone-ship landing and a 4,000–6,000 kg payload | F9 FT B1022, B1026, B1021.2, B1031.2 |
| Mission outcomes | 100 successful missions; 1 in-flight failure |
| Boosters that carried the maximum payload | 12 Falcon 9 Block 5 boosters (for example B1048.4, B1049.4) |
| Failed drone-ship landings in 2015 | January and April, both F9 v1.1 from CCAFS LC-40 |
| Landing outcomes ranked, 2010-06 to 2017-03 | No attempt (10), drone-ship success (5), drone-ship failure (5), ground-pad success (3), … |

## SQL techniques used

`SELECT DISTINCT` · `LIKE` pattern matching · aggregates (`SUM`, `AVG`, `MIN`, `COUNT`) · `GROUP BY` / `ORDER BY` · subqueries · date handling with `substr` · `BETWEEN` ranges

## Run it

```bash
pip install -r requirements.txt
jupyter notebook spacex-launch-data-sql-analysis.ipynb
```

The notebook loads the launch CSV into a local SQLite database and runs the queries with the `ipython-sql` magic.

## Part of the SpaceX Falcon 9 landing prediction project

This repository is one stage of an end-to-end data science project (the IBM Data Science Professional Certificate capstone) that predicts whether a Falcon 9 first stage will land successfully. A successful landing allows the booster to be reused, which is the main reason SpaceX launches cost far less than other providers'.

| # | Stage | Repository |
|:-:|---|---|
| 1 | Data collection from the SpaceX REST API | [SpaceX-Launch-Data-Collection-and-Wrangling](https://github.com/Slimjoey56/SpaceX-Launch-Data-Collection-and-Wrangling) |
| 2 | Data collection by web scraping Wikipedia | [SpaceX-Launch-Data-Web-Scraping](https://github.com/Slimjoey56/SpaceX-Launch-Data-Web-Scraping) |
| 3 | Data wrangling and outcome labelling | [SpaceX-Falcon-9-Data-Wrangling](https://github.com/Slimjoey56/SpaceX-Falcon-9-Data-Wrangling) |
| **4** | **Exploratory analysis with SQL** | **[spacex-launch-data-sql-analysis](https://github.com/Slimjoey56/spacex-launch-data-sql-analysis)** ← you are here |
| 5 | Exploratory analysis with visualisation | [spacex_launch_data_eda](https://github.com/Slimjoey56/spacex_launch_data_eda) |
| 6 | Launch site mapping with Folium | [SpaceX-Launch-Site-Location-Analysis](https://github.com/Slimjoey56/SpaceX-Launch-Site-Location-Analysis) |
| 7 | Machine learning prediction | [SpaceX-Machine-Learning-Prediction-Part-5-v1](https://github.com/Slimjoey56/SpaceX-Machine-Learning-Prediction-Part-5-v1) |

## Author

**Jehosaphat Brobbey Impiani**
[GitHub](https://github.com/Slimjoey56) · [LinkedIn](https://www.linkedin.com/in/jehosaphat-brobbey-impiani-9797b8252/)
