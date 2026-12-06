# Heat of the Games
 Mapping Surface Temperatures at LA28 Venues
 
* **Author:** Amapola Garcia
* **Date:** December 6,2026
* **Course Title:** [EDS 220 - Working with Environmental Datasets](https://bren.ucsb.edu/courses/eds-220)
* **Program:** [UCSB Master of Environmental Data Science](https://bren.ucsb.edu/masters-programs/master-environmental-data-science).
* **Term:** Fall 2026

<<<<<<< HEAD
![The Olympic cauldron is lit at the Los Angeles Memorial Coliseum ](heat-of-the-games/figures/olympics2.png)
=======

![The Olympic cauldron is lit at the Los Angeles Memorial Coliseum ](figures/olympics2.png)
>>>>>>> cc5d7df72e1c3ac054749b037a7470e2c1941c90


## About
This project analyzes how land surface temperatures near LA28 Olympic venues differ from those in the broader Los Angeles urban area. Using Landsat imagery from August 21, 2026, we compare the mean temperature within 500 meters of 19 LA28 facilities to the mean for the Los Angeles–Long Beach–Anaheim urban area on the same date. Measurements include surfaces such as pavement, roofs, and vegetation.

## Highlights of the Analysis
* Searched the Landsat catalog for scenes with minimal cloud cover over Los Angeles.
* Verified that each scene included all 19 LA28 venues.
* Converted Landsat surface temperature data to degrees Celsius.
* Compared the mean surface temperature within 500 meters of each venue to the Los Angeles urban-area average.
* 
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
