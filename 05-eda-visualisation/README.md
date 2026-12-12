# SpaceX Launch Data: Exploratory Analysis and Feature Engineering

**Visual exploration of how flight number, payload, orbit and launch site relate to landing success, followed by feature engineering for the model.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## Key findings

<p align="center">
  <img src="images/success_rate_by_orbit.png" width="48%" alt="Success rate by orbit">
  <img src="images/success_rate_by_year.png" width="48%" alt="Success rate by year">
</p>

- **Experience matters:** the landing success rate rose from 0% before 2013 to around 80–90% by 2017–2020. Later flights at every site are more likely to land.
- **Orbit matters:** ES-L1, GEO, HEO and SSO had 100% success in this data (but few launches each), while **GTO** is the hardest at about 50%.
- **Payload:** heavy payloads succeed more often for LEO, ISS and Polar orbits. For GTO the outcome is mixed whatever the payload.
- **Launch site:** VAFB SLC-4E never launched payloads heavier than 10,000 kg.

![Flight number vs launch site](images/flight_number_vs_launch_site.png)

## Feature engineering

- Chose the predictive features: flight number, payload mass, orbit, launch site, flights, grid fins, reused, legs, landing pad, block, reused count and serial.
- **One-hot encoded** the categorical features (`Orbit`, `LaunchSite`, `LandingPad`, `Serial`) with `pd.get_dummies`.
- Cast every feature to `float64`, ready for scikit-learn.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook spacex_launch_data_eda.ipynb
```

## Part of the SpaceX Falcon 9 landing prediction project

This repository is one stage of an end-to-end data science project (the IBM Data Science Professional Certificate capstone) that predicts whether a Falcon 9 first stage will land successfully. A successful landing allows the booster to be reused, which is the main reason SpaceX launches cost far less than other providers'.

| # | Stage | Repository |
|:-:|---|---|
| 1 | Data collection from the SpaceX REST API | [SpaceX-Launch-Data-Collection-and-Wrangling](https://github.com/Slimjoey56/SpaceX-Launch-Data-Collection-and-Wrangling) |
| 2 | Data collection by web scraping Wikipedia | [SpaceX-Launch-Data-Web-Scraping](https://github.com/Slimjoey56/SpaceX-Launch-Data-Web-Scraping) |
| 3 | Data wrangling and outcome labelling | [SpaceX-Falcon-9-Data-Wrangling](https://github.com/Slimjoey56/SpaceX-Falcon-9-Data-Wrangling) |
| 4 | Exploratory analysis with SQL | [spacex-launch-data-sql-analysis](https://github.com/Slimjoey56/spacex-launch-data-sql-analysis) |
| **5** | **Exploratory analysis with visualisation** | **[spacex_launch_data_eda](https://github.com/Slimjoey56/spacex_launch_data_eda)** ← you are here |
| 6 | Launch site mapping with Folium | [SpaceX-Launch-Site-Location-Analysis](https://github.com/Slimjoey56/SpaceX-Launch-Site-Location-Analysis) |
| 7 | Machine learning prediction | [SpaceX-Machine-Learning-Prediction-Part-5-v1](https://github.com/Slimjoey56/SpaceX-Machine-Learning-Prediction-Part-5-v1) |

## Author

**Jehosaphat Brobbey Impiani**
[GitHub](https://github.com/Slimjoey56) · [LinkedIn](https://www.linkedin.com/in/jehosaphat-brobbey-impiani-9797b8252/)
