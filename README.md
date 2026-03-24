# Mombasa Health & Nutritional Diversity (MDD) Tracker

### Geospatial Dashboard for Public Health Analysis
This project is an interactive R Shiny dashboard designed to visualize and analyze the **Minimum Dietary Diversity (MDD) Scores** across health facilities in Mombasa, Kenya. It serves as a tool for health officials to identify nutritional gaps and monitor dietary diversity trends among vulnerable populations.

<p align="center">
  <img src="https://github.com/Levice085/mombasa_health_tracker/blob/main/dashboard_screenshot.png" alt="Mombasa Health tracker dashboard" width="800">
</p>

**[View the Live Interactive Dashboard](https://levice085.shinyapps.io/mombasa-health-tracker/)**
---

## Project Overview
The dashboard provides a spatial and statistical breakdown of nutritional data, allowing users to:
- **Visualize Clusters:** Identify hotspots of high or low MDD scores using Leaflet map clustering.
- **Analyze Trends:** Compare sub-counties (Mvita, Kisauni, Nyali, etc.) using automated boxplots and bar charts.
- **Export Data:** Filter specific nutritional ranges and export the custom datasets for offline reporting.

---

## Technical Stack
* **Language:** R
* **Framework:** Shiny (UI/Server architecture)
* **Geospatial:** `sf` (Simple Features), `leaflet` (Interactive mapping)
* **Data Visualization:** `ggplot2`, `plotly` (Interactive charts)
* **Data Manipulation:** `dplyr`, `tidyr`
* **Deployment:** Published via `shinyapps.io`

---

## 📋 Execution Steps

### 1. Data Cleaning & Preparation
- Processed raw health facility data containing Latitude, Longitude, and MDD scores.
- Standardized Sub-County naming conventions (e.g., ensuring "Mvita" matches across all records).
- Verified Coordinate Reference Systems (CRS) for accurate spatial buffering.

### 2. UI/UX Design
- Implemented a **Sidebar Layout** with dynamic filters for Sub-Counties and MDD score ranges.
- Used `shinythemes` (Flatly) for a clean, professional "Public Health" aesthetic.
- Developed a **Tabbed Interface** to separate the Map View, Statistical Trends, and the Raw Data Explorer.

### 3. Reactive Programming Logic
- Built a **Reactive Data Pipeline** where the map and charts update instantly as the user moves the MDD slider.
- Automated the dropdown menus: The app reads the CSV and automatically populates the "Sub-County" filter list based on the unique names found in the data.

### 4. Overcoming Deployment Challenges
During the publishing phase, several technical hurdles were resolved:
- **Dependency Optimization:** Initially encountered build errors with the `terra` library on the Linux server. Resolved this by streamlining the app to use only `sf` for vector operations, reducing the app's footprint.
- **Version Control:** Managed `Rcpp` and `units` package version conflicts by updating local dependencies and re-syncing the `renv` environment.
- **Namespace Management:** Fixed a critical "class function" error by ensuring the R `filter()` function was applied to reactive data frames rather than built-in R functions.

---

## 📈 Impact
This dashboard transforms static CSV spreadsheets into a dynamic decision-support tool. By automating the visualization of MDD scores, geospatial engineers and health professionals can spend less time cleaning data and more time directing nutritional resources to the sub-counties that need them most.

---

## 👤 Author
**Levis Kitonge**
*Geospatial Engineering Graduate| Data Scientist*
