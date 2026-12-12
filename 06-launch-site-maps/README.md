# SpaceX Launch Site Location Analysis with Folium

**Interactive maps of where SpaceX launches from, which sites succeed most, and how close each site is to coastlines, highways, railways and cities.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Folium](https://img.shields.io/badge/Folium-interactive%20maps-77B829)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## What this notebook does

1. **Marks all launch sites** on an interactive map with circles and labels: CCAFS LC-40 and CCAFS SLC-40 (Cape Canaveral), KSC LC-39A (Kennedy Space Center) and VAFB SLC-4E (Vandenberg, California).
2. **Shows each launch outcome** with colour-coded markers (green = landed, red = failed), grouped with `MarkerCluster`, so you can see each site's success rate at a glance.
3. **Measures distances** from a launch site to its nearest coastline, highway, railway and city with the Haversine formula, drawing the lines with `PolyLine` and reading coordinates with `MousePosition`.

## Insights

- All sites are **close to the coast** and close to the **Equator** relative to the rest of the US. Launching east over the ocean reduces risk and uses the Earth's rotation for extra speed.
- Sites are near railways and highways, which are needed for logistics, but are kept **well away from cities** for safety.

> GitHub doesn't render Folium maps inside notebooks. Run the notebook locally, or paste its GitHub link into [nbviewer.org](https://nbviewer.org) to see the interactive maps.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook launch_site_location_analysis.ipynb
```

## Part of the SpaceX Falcon 9 landing prediction project

This repository is one stage of an end-to-end data science project (the IBM Data Science Professional Certificate capstone) that predicts whether a Falcon 9 first stage will land successfully. A successful landing allows the booster to be reused, which is the main reason SpaceX launches cost far less than other providers'.

| # | Stage | Repository |
|:-:|---|---|
| 1 | Data collection from the SpaceX REST API | [SpaceX-Launch-Data-Collection-and-Wrangling](https://github.com/Slimjoey56/SpaceX-Launch-Data-Collection-and-Wrangling) |
| 2 | Data collection by web scraping Wikipedia | [SpaceX-Launch-Data-Web-Scraping](https://github.com/Slimjoey56/SpaceX-Launch-Data-Web-Scraping) |
| 3 | Data wrangling and outcome labelling | [SpaceX-Falcon-9-Data-Wrangling](https://github.com/Slimjoey56/SpaceX-Falcon-9-Data-Wrangling) |
| 4 | Exploratory analysis with SQL | [spacex-launch-data-sql-analysis](https://github.com/Slimjoey56/spacex-launch-data-sql-analysis) |
| 5 | Exploratory analysis with visualisation | [spacex_launch_data_eda](https://github.com/Slimjoey56/spacex_launch_data_eda) |
| **6** | **Launch site mapping with Folium** | **[SpaceX-Launch-Site-Location-Analysis](https://github.com/Slimjoey56/SpaceX-Launch-Site-Location-Analysis)** ← you are here |
| 7 | Machine learning prediction | [SpaceX-Machine-Learning-Prediction-Part-5-v1](https://github.com/Slimjoey56/SpaceX-Machine-Learning-Prediction-Part-5-v1) |

## Author

**Jehosaphat Brobbey Impiani**
[GitHub](https://github.com/Slimjoey56) · [LinkedIn](https://www.linkedin.com/in/jehosaphat-brobbey-impiani-9797b8252/)
