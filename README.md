# Heat of the Games
 Mapping Surface Temperatures at LA28 Venues
 
* **Author:** Amapola Garcia
* **Date:** December 6,2026
* **Course Title:** [EDS 220 - Working with Environmental Datasets](https://bren.ucsb.edu/courses/eds-220)
* **Program:** [UCSB Master of Environmental Data Science](https://bren.ucsb.edu/masters-programs/master-environmental-data-science).
* **Term:** Fall 2026


## Introduction
As Los Angeles prepares to host the 2028 Summer Olympics, extreme summer heat poses a significant risk to the health and safety of athletes, workers, and spectators. This report employs Landsat surface temperature data to compare average temperatures at LA28 facilities with those across the broader Los Angeles urban area. The primary objective is to identify which Olympic venues are located in relatively hotter areas and to evaluate potential heat exposure across the region.

# Purpose
This analysis integrates Landsat surface temperature data, Los Angeles urban area boundaries, and LA28 facility locations to quantify relative heat exposure at Olympic venues. Average surface temperatures are calculated within a 500-meter buffer around each facility and compared to the urban area average. This method identifies venues in hotter or cooler areas and measures the degree of temperature difference.

## Highlights of the Analysis
* Searched the Landsat catalog for scenes with minimal cloud cover over Los Angeles.
* Confirmed each scene included all 19 LA28 venues.
* Converted Landsat surface temperature data to degrees Celsius.
* Compared mean surface temperatures within 500 meters of each venue to the Los Angeles urban area average.

## Instructions
I will be creating a false color image of the Eaton and Palisades Fires using remote sensing data, highlighting the fire scar and exploring how coding and data visualization support enviormental monitoring.

## Data

*The three datasets we will be working with:*

* **Landsat Surface temperature collection 2 level-2 surface temperature landsat-c2-l2**
- The notebook opens the `lwir11` asset from the *landsat-c2-l2 collection* through the Microsoft Planetary Computer STAC catalog. The selected scene is `LC08_L2SP_041036_20260821_02_T1`

* **Los Angeles urban area**
- The notebook selects Los Angeles–Long Beach–Anaheim from the national dataset. Download the `2026 TIGER/Line` Urban Areas shapefile`tl_2026_us_uac20`Los Angeles urban area

* **LA28 Facilities**
* LA28 facilities. Download la28-facilities.csv from the EDS 220 shared data folder and save it in data/. The CSV contains coordinates for 19 venues.
- LA28 facilities:`la28-facilities.csv`


##  Repository Structure
```bash

heat-of-the-game
├──  README.md
├── figures
|   └──
├──notebooks
|  └── LA28.ipynb #Jypter notebook for the analysis
├── .gitignore                    
│    data/                        
│     ├── tl_2026_us_uac20 
│     └── la28-facilities.csv         
└── LICENSE
```

## References
Galaz García, C. (2025). EDS 220: Working with Environmental Datasets. Master of Environmental Data Science, Bren School of Environmental Science & Management, University of California, Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course/

Microsoft. (n.d.). Landsat Collection 2 Level-2. Microsoft Planetary Computer. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2

U.S. Census Bureau. (2026). TIGER/Line shapefiles, 2026. U.S. Department of Commerce. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html
