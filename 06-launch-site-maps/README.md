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
cd 06-launch-site-maps   # from the repository root
pip install -r requirements.txt
jupyter notebook launch_site_location_analysis.ipynb
```

## Part of the SpaceX Falcon 9 landing prediction project

This folder is one stage of an end-to-end data science project (the IBM Data Science Professional Certificate capstone). See the [project overview](../README.md) for all seven stages and the overall results.

## Author

**Jehosaphat Brobbey Impiani**
[GitHub](https://github.com/Slimjoey56) · [LinkedIn](https://www.linkedin.com/in/jehosaphat-brobbey-impiani-9797b8252/)
