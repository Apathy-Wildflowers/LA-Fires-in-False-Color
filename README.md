# LA Fires in False Color and Land Use Statistics

## About
<img width="2464" height="1848" alt="Eaton_Fire_on_2025-1-8_(cropped)" src="https://github.com/user-attachments/assets/57f10999-ca0b-43b8-82e0-f29a68bdec59" />
Image by [Matt Muller](https://www.flickr.com/photos/usforestservice/54263751257/in/photolist-2qF6UJe-2qFbqND-2qFcBqA-EjLHu-2qF5jT6-2qF5p8j-2qF5yYw-2qF5qgS-2qF5p7H-aFPPJe-2qEHFkk-aFPPQH-2qF5p8z-2qF5jTM-2qFde5t-2qFcjvV-sHC6yq-2gWdyKp-nHSWHM-7iSnfe-2qFuDGx-2mcZiaU-2qFuDFR-2qFnXAQ-2qFuDJ6-2qFsvo3-2qFmQLN-2qFuDLa-2qFuDJw-2qFfbZ4-2qESg3m-2qFuDJM-2qFe5Du-2qFfgau-2qFe5De-2jxgrC2-2qFfgae-2kc3bak-9QdSkL-2jBL1Qs-WMWjm1-2qFmQUD-9phMU-2jxjL16-9Q31aA-2jxjKYC-9Q317h-72mYi-ok7VzH-2jxgr8u/) \


This repository creates a map of the 2025 Eaton and Pallisades Fires in LA over infrared false color imagery in LA-Fires-in-False-Color.ipynb, the first notebook, and in the second notebook, LandCoverStatistics.ipynb shows the land cover statistics of the burned areas of the fires in order to show the invisible ways the fires affected the LA landscape.

### Highlights
The most important takeaways of these repository are simple data wrangling of xarrays and raster data, using a mixture of geopandas, matplotlib, and xarray to graph data, and showing how false color imagery can let you see unknown changes in the landscape through other wavelengths. Additionally, this repository also explores how to do catalog searches with pystac_client, clipping geometries, and keeping CRS's consistent throughout spatial analysis.

## Repository Structure
The repository is structured as shown below:
**LA-Fires-in-False-Color**\
-.gitignore\
-LA-Fires-in-False-Color.ipynb\
-LandCoverStatistics.ipynb\
-README.md

## Data
Data in this analysis is not contained within this repository, but was downloaded from CAL FIRE and Landsat Collection 2 Level-2.

## References
Microsoft planetary computer. (2025). Landsat Collection 2 Level-2. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2

California Department of Forestry and Fire Protection's Fire and Resource Assessment Program. (2026). CAL FIRE. https://www.arcgis.com/home/item.html?id=c3c10388e3b24cec8a954ba10458039d#overview

US Census Bureau. (2026). TIGER/Line Shapefiles. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html

Matt Muller, HLCO 509. (2025). USDA Forest Service. https://www.flickr.com/photos/usforestservice/54263751257/in/photolist-2qF6UJe-2qFbqND-2qFcBqA-EjLHu-2qF5jT6-2qF5p8j-2qF5yYw-2qF5qgS-2qF5p7H-aFPPJe-2qEHFkk-aFPPQH-2qF5p8z-2qF5jTM-2qFde5t-2qFcjvV-sHC6yq-2gWdyKp-nHSWHM-7iSnfe-2qFuDGx-2mcZiaU-2qFuDFR-2qFnXAQ-2qFuDJ6-2qFsvo3-2qFmQLN-2qFuDLa-2qFuDJw-2qFfbZ4-2qESg3m-2qFuDJM-2qFe5Du-2qFfgau-2qFe5De-2jxgrC2-2qFfgae-2kc3bak-9QdSkL-2jBL1Qs-WMWjm1-2qFmQUD-9phMU-2jxjL16-9Q31aA-2jxjKYC-9Q317h-72mYi-ok7VzH-2jxgr8u/
