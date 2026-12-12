# SpaceX Launch Data Web Scraping

**Scraping historical Falcon 9 launch records from Wikipedia's HTML tables with BeautifulSoup and parsing them into a structured DataFrame.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-HTML%20parsing-4B8BBE)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## What this notebook does

- Requests a fixed snapshot of the Wikipedia page *List of Falcon 9 and Falcon Heavy launches*, so the results can be reproduced.
- Parses the page with **BeautifulSoup** and finds the launch tables.
- Extracts the column headers (flight number, date and time, launch site, payload, payload mass, orbit, customer, launch outcome).
- Walks through each table row with helper functions that clean dates, booster versions, payload masses and landing outcomes, including footnotes and irregular cells.
- Builds a pandas DataFrame of launch records for the later analysis stages.

## Skills demonstrated

HTML parsing · handling messy real-world tables · text cleaning with regular expressions and Unicode normalisation · reproducible scraping from a page snapshot

## Run it

```bash
pip install -r requirements.txt
jupyter notebook spacex_launch_web_scraping.ipynb
```

## Part of the SpaceX Falcon 9 landing prediction project

This repository is one stage of an end-to-end data science project (the IBM Data Science Professional Certificate capstone) that predicts whether a Falcon 9 first stage will land successfully. A successful landing allows the booster to be reused, which is the main reason SpaceX launches cost far less than other providers'.

| # | Stage | Repository |
|:-:|---|---|
| 1 | Data collection from the SpaceX REST API | [SpaceX-Launch-Data-Collection-and-Wrangling](https://github.com/Slimjoey56/SpaceX-Launch-Data-Collection-and-Wrangling) |
| **2** | **Data collection by web scraping Wikipedia** | **[SpaceX-Launch-Data-Web-Scraping](https://github.com/Slimjoey56/SpaceX-Launch-Data-Web-Scraping)** ← you are here |
| 3 | Data wrangling and outcome labelling | [SpaceX-Falcon-9-Data-Wrangling](https://github.com/Slimjoey56/SpaceX-Falcon-9-Data-Wrangling) |
| 4 | Exploratory analysis with SQL | [spacex-launch-data-sql-analysis](https://github.com/Slimjoey56/spacex-launch-data-sql-analysis) |
| 5 | Exploratory analysis with visualisation | [spacex_launch_data_eda](https://github.com/Slimjoey56/spacex_launch_data_eda) |
| 6 | Launch site mapping with Folium | [SpaceX-Launch-Site-Location-Analysis](https://github.com/Slimjoey56/SpaceX-Launch-Site-Location-Analysis) |
| 7 | Machine learning prediction | [SpaceX-Machine-Learning-Prediction-Part-5-v1](https://github.com/Slimjoey56/SpaceX-Machine-Learning-Prediction-Part-5-v1) |

## Author

**Jehosaphat Brobbey Impiani**
[GitHub](https://github.com/Slimjoey56) · [LinkedIn](https://www.linkedin.com/in/jehosaphat-brobbey-impiani-9797b8252/)
