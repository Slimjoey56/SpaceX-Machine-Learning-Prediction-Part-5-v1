# SpaceX Launch Data Collection with a REST API

**Collecting Falcon 9 launch records from the public SpaceX API and turning nested JSON into a clean, analysis-ready table.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![REST API](https://img.shields.io/badge/REST%20API-requests-2C5BB4)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## What this notebook does

- Sends requests to the **SpaceX REST API** (`/v4/launches/past`) and normalises the JSON response with `pandas.json_normalize`.
- Follows ID references to further API endpoints to fill in **booster version, launch site coordinates, payload mass and orbit, and landing outcome** details (landing pad, grid fins, legs, reuse count, serial number).
- Keeps only single-core, single-payload launches and filters out **Falcon 1** launches, leaving Falcon 9.
- Handles missing values by replacing missing `PayloadMass` with the column mean, while keeping missing `LandingPad` values because they carry meaning (no landing pad was used).
- Produces the clean Falcon 9 dataset used in the wrangling and analysis stages.

## Skills demonstrated

REST API requests · JSON normalisation · data enrichment through linked endpoints · filtering · missing-value strategy

## Run it

```bash
pip install -r requirements.txt
jupyter notebook "SpaceX launch data collection and wrangling project.ipynb"
```

## Part of the SpaceX Falcon 9 landing prediction project

This repository is one stage of an end-to-end data science project (the IBM Data Science Professional Certificate capstone) that predicts whether a Falcon 9 first stage will land successfully. A successful landing allows the booster to be reused, which is the main reason SpaceX launches cost far less than other providers'.

| # | Stage | Repository |
|:-:|---|---|
| **1** | **Data collection from the SpaceX REST API** | **[SpaceX-Launch-Data-Collection-and-Wrangling](https://github.com/Slimjoey56/SpaceX-Launch-Data-Collection-and-Wrangling)** ← you are here |
| 2 | Data collection by web scraping Wikipedia | [SpaceX-Launch-Data-Web-Scraping](https://github.com/Slimjoey56/SpaceX-Launch-Data-Web-Scraping) |
| 3 | Data wrangling and outcome labelling | [SpaceX-Falcon-9-Data-Wrangling](https://github.com/Slimjoey56/SpaceX-Falcon-9-Data-Wrangling) |
| 4 | Exploratory analysis with SQL | [spacex-launch-data-sql-analysis](https://github.com/Slimjoey56/spacex-launch-data-sql-analysis) |
| 5 | Exploratory analysis with visualisation | [spacex_launch_data_eda](https://github.com/Slimjoey56/spacex_launch_data_eda) |
| 6 | Launch site mapping with Folium | [SpaceX-Launch-Site-Location-Analysis](https://github.com/Slimjoey56/SpaceX-Launch-Site-Location-Analysis) |
| 7 | Machine learning prediction | [SpaceX-Machine-Learning-Prediction-Part-5-v1](https://github.com/Slimjoey56/SpaceX-Machine-Learning-Prediction-Part-5-v1) |

## Author

**Jehosaphat Brobbey Impiani**
[GitHub](https://github.com/Slimjoey56) · [LinkedIn](https://www.linkedin.com/in/jehosaphat-brobbey-impiani-9797b8252/)
