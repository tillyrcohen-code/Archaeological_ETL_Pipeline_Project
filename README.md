# Archaeology
# Kent Heritage ETL Pipeline & Folium Map


## Overview
This project is an automated data pipeline built to clean, store, and map regional archaeological find records across Kent. Drawing on my background in Classical and Archaeological Studies at the University of Kent, the workflow models the types of inconsistent entries found in public heritage databases, such as missing coordinates, mixed text casing, and overlapping material labels, and prepares them for spatial analysis.

## Pipeline Stages
1. **Synthetic Data Generation:** Generates 100 simulated archaeological records (`KENT-PAS-0001` to `KENT-PAS-0100`) using NumPy and Pandas, intentionally introducing common data quality issues including null values, mixed casing, and fragmented material categories.
2. **ETL Cleaning & Standardisation:** 
   * Drops records missing latitude or longitude coordinates that cannot be plotted.
   * Standardises historical period labels (e.g. `ROMAN`, `IRON AGE`, `MEDIEVAL`, `UNKNOWN`).
   * Groups `Bronze` and `Copper Alloy` under a unified `COPPER ALLOY` category to align with Portable Antiquities Scheme (PAS) recording standards and prevent categorical fragmentation.
3. **Database Storage & Querying:** Loads the cleaned dataset into a local SQLite database and runs SQL queries to aggregate find counts by historical period and material type.
4. **Interactive Geospatial Mapping:** Plots the records onto an interactive Folium map (using Esri World Street Map tiles) featuring marker clustering, period-specific pin colours, hover tooltips, and HTML metadata popups. Exports the final output as a standalone file (`kent_archaeological_map.html`).

| Zoomed Out Map | Zoomed In Map |
| :---: | :---: |
| ![Zoomed out map](zoomed_out_map.png) | ![Zoomed in map](zoomed_in_map.png) |

| Hovering Over Artifact | Clicked On Artifact |
| :---: | :---: |
| ![Hovering over artifact](hover_over_artifact.png) | ![Clicked on artifact](clicked_on_artifact.png) |

## Tech Stack
* **Python **
* **Pandas & NumPy** (Data generation, cleaning, and transformation)
* **SQLite** (Relational storage and SQL aggregations)
* **Folium** (Interactive web mapping and HTML popup rendering)

## How to Run
* **In Browser:** Click the **Open in Colab** badge at the top of the prject page and run all cells (`Runtime` > `Run all`). Running the final cell will also automatically download `kent_archaeological_map.html` to your computer.
* **Locally:** Clone the repository, ensure `pandas`, `numpy`, and `folium` are installed, and open `kent_heritage_spatial_pipeline.ipynb` in Jupyter Notebook or VS Code.
