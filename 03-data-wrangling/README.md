# SpaceX Falcon 9 Data Wrangling and Outcome Labelling

**Exploring the launch dataset and converting landing outcomes into the binary training label used by the machine learning models.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## What this notebook does

- Profiles the dataset: missing values, data types and launch counts per site (**CCAFS SLC-40: 55**, **KSC LC-39A: 22**, **VAFB SLC-4E: 13**).
- Counts launches per orbit type. **GTO (27)** and **ISS (21)** are the most common.
- Breaks down the eight landing outcome types, for example `True ASDS` (drone ship landing, 41), `None None` (no landing attempt, 19) and `True RTLS` (return to launch site, 14).
- Groups the failed or not-attempted outcomes into a set of *bad outcomes* and creates a binary **`Class`** label (1 = landed, 0 = did not land).

## Key result

The overall landing success rate across the 90 launches is **66.7%**. That figure is the baseline the machine learning models need to beat.

## Run it

```bash
cd 03-data-wrangling   # from the repository root
pip install -r requirements.txt
jupyter notebook spacex_data_wrangling.ipynb
```

## Part of the SpaceX Falcon 9 landing prediction project

This folder is one stage of an end-to-end data science project (the IBM Data Science Professional Certificate capstone). See the [project overview](../README.md) for all seven stages and the overall results.

## Author

**Jehosaphat Brobbey Impiani**
[GitHub](https://github.com/Slimjoey56) · [LinkedIn](https://www.linkedin.com/in/jehosaphat-brobbey-impiani-9797b8252/)
