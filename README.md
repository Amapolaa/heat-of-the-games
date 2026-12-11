# Heat of the Games: Mapping Surface Temperatures at LA28 Venues
---

* **Author:** Amapola Garcia
* **Date:** December 11, 2026
* **Course Title:** [EDS 220 - Working with Environmental Datasets](https://bren.ucsb.edu/courses/eds-220)
* **Program:** [UCSB Master of Environmental Data Science](https://bren.ucsb.edu/masters-programs/master-environmental-data-science)
* **Term:** Fall 2026

![LA28 Olympic Games](figures/LA-Olympics.png)
*Photo: Frederic J. Brown/Getty Images.*

## Introduction
As Los Angeles prepares to host the 2028 Summer Olympics, extreme summer heat poses a significant risk to the health and safety of athletes, workers, and spectators. This report employs Landsat surface temperature data to compare average temperatures at LA28 facilities with those across the broader Los Angeles urban area. The primary objective is to identify which Olympic venues are located in relatively hotter areas and to evaluate potential heat exposure across the region.

## Purpose
This repository contains one notebook, `LA28.ipynb`. It integrates Landsat surface temperature data, Los Angeles urban area boundaries, and LA28 facility locations to quantify relative heat exposure at Olympic venues. Average surface temperatures are calculated within a 500-meter buffer around each facility and compared to the urban area average. This method identifies venues in hotter or cooler areas and measures the degree of temperature difference.

## Highlights of the Analysis
* Searched the Landsat catalog for scenes with minimal cloud cover over Los Angeles.
* Checked which Landsat scenes covered all 19 LA28 venues and chose a Landsat 9 scene from September 30, 2026.
* Converted Landsat surface temperature data to degrees Celsius.
* Compared mean surface temperatures within 500 meters of each venue to the Los Angeles urban area average.
* Created a bar plot and a map showing each venue's difference from the urban average.

## Data
*The three datasets used in this analysis:*

* **Landsat Collection 2 Level-2 surface temperature (`landsat-c2-l2`)**
    * The notebook opens the `lwir11` surface temperature band from the Microsoft Planetary Computer STAC catalog. The selected scene is `LC09_L2SP_041036_20260930_02_T1`, taken by Landsat 9 on September 30, 2026.

* **Los Angeles urban area**
    * The notebook selects the Los Angeles–Long Beach–Anaheim urban area from the U.S. Census `2026 TIGER/Line` Urban Areas shapefile `tl_2026_us_uac20`.

* **LA28 facilities**
    * The LA28 facilities file, `la28-facilities.csv`, from the EDS 220 shared data folder, contains the 19 Olympic venues used to create the 500-meter buffers.

The shapefile and CSV are not stored in this repository. To run the notebook, save them in a `data/` folder as shown below.

## Repository Structure
```bash
heat-of-the-games
├── README.md
├── .gitignore
├── LICENSE
├── figures
│   ├── LA-Olympics.png
│   ├── olympics.jpg
│   └── olympics2.png
├── notebooks
│   └── LA28.ipynb          # Jupyter notebook with the analysis
└── data                    # Not tracked by git
    ├── tl_2026_us_uac20
    └── la28-facilities.csv
```

## References

Brown, F. J. (2026). *[Description of the photo]* [Photograph]. Getty Images. The Athletic. https://static01.nyt.com/athletic/uploads/wp/2026/03/30204514/GettyImages-2255572988-scaled-e1774917948716.jpg

Galaz García, C. (2026). *EDS 220: Working with environmental datasets* [Course materials]. Bren School of Environmental Science & Management, University of California, Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course/

Getty Images. (2026). *LA28 Olympic venue* [Photograph]. The Athletic. https://static01.nyt.com/athletic/uploads/wp/2026/03/30204514/GettyImages-2255572988-scaled-e1774917948716.jpg

Microsoft. (n.d.). *Landsat Collection 2 Level-2* [Data set]. Microsoft Planetary Computer. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2

U.S. Census Bureau. (2026). *TIGER/Line shapefiles, 2026* [Data set]. U.S. Department of Commerce. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html