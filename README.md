# Annual Average PM2.5 Dashboard

**Location:** Birmingham and surrounding Jefferson and Shelby Counties, Alabama  
**Temporal coverage:** 2021–2025 (annual)  
**Version:** 1.0  
**Live dashboard:** [Open interactive dashboard](https://bopendata.github.io/birmingham-PM2.5-dashboard/)  
**B-OPEN:** [Birmingham Open-access Data Repository](https://github.com/bopendata)

## Overview

This interactive dashboard was developed using **QGIS2Web** to visualize model-estimated annual average fine particulate matter (PM2.5) concentrations across Birmingham and the surrounding areas of Jefferson and Shelby Counties.

The nominal 1 km raster products were generated using a Random Forest model with satellite aerosol optical depth (AOD) and meteorological predictors. They provide spatial estimates of ground-level PM2.5, rather than direct measurements at each raster cell. The products support exploratory air-quality and environmental research.

## Project Attribution

This dashboard and its associated datasets were developed as part of the **B-OPEN** project, a research initiative at the School of Engineering, University of Alabama at Birmingham (UAB), by the research teams of Dr. Avinash Unnikrishnan and Dr. Moiz Usmani.

## Repository Contents

```text
index.html       Main interactive dashboard
layers/          Spatial layers and web map data
resources/       Supporting libraries and web resources
styles/          Stylesheets
webfonts/         Font resources
dataset/         Processed and downloadable data products
documentation/   Technical documentation
README.md        This file
```

## Opening the Dashboard

Use the [live dashboard](https://bopendata.github.io/birmingham-PM2.5-dashboard/), or download the repository and open `index.html` in a modern web browser (for example, Chrome, Edge or Firefox). If local browser restrictions prevent the map from displaying, serve the downloaded project using a local web server (for example, VS Code Live Server).

## Dashboard Layers

- Annual estimated average PM2.5 concentration rasters (2021–2025)
- Birmingham study-area boundary
- Supporting basemap layers

## Data Sources

- [U.S. Environmental Protection Agency Air Quality System (AQS)](https://www.epa.gov/outdoor-air-quality-data/download-daily-data) — daily ground monitoring observations used as the model target.
- [MODIS MAIAC AOD Level 2 (MCD19A2)](https://search.earthdata.nasa.gov/search?q=MCD19A2) — satellite AOD at 470 and 550 nm.
- [ERA5-Land](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land) and [ERA5 single levels](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels) (ECMWF/Copernicus) — meteorological predictors, including planetary boundary layer height.

## Processed Datasets

| Product | Coverage / units |
| --- | --- |
| Annual PM2.5 GeoTIFFs | Five annual estimates (2021–2025), µg/m³ |
| Study-area boundary | Shapefile |

The [2021 raster](dataset/PM_2021.tif) is named `PM_2021.tif`; the [2022–2025 rasters](dataset/) use the naming convention `PM25_YYYY.tif`. All five downloaded annual rasters inspected at the audited snapshot are single-band, uncompressed Float32 GeoTIFFs with 112 columns × 94 rows, WGS 84 (EPSG:4326), approximately 0.00898315° cell spacing (nominal 1 km), and a declared NoData value of approximately −3.402823466 × 10³⁸.

## Methodology Summary

The documented workflow matches daily EPA monitoring records to MODIS AOD and meteorological variables by date and station coordinates, over February 2000–December 2025. Missing or invalid training rows were removed. The Random Forest model was developed in Python using the matched station-level data. The documented evaluation procedure uses ten-fold cross-validation with R² and RMSE.

Annual predictor means were prepared using Google Earth Engine, with meteorological rasters resampled and aligned to the AOD reference grid. The trained model was applied to the annual predictors to estimate annual PM2.5 concentrations.

## Documentation

See the [documentation/](documentation/) folder for detailed source information, processing methodology and settings, dataset specifications, data dictionaries, quality assessment and guidance on interpretation. Refer to the documentation corresponding to the version of the data used.

## Data Interpretation and Usage

- Predictions are not measured annual concentrations at every pixel and do not directly establish personal exposure.
- The nominal 1 km output grid does not create fine-scale information from coarser meteorological inputs; cloud-related AOD gaps may affect coverage.
- The documented workflow uses annual predictor means with a model trained on daily records and replaces missing predictor values with zero prior to prediction. These are modeling assumptions, not a definition of the output NoData value.
- Consult the technical documentation for the model-development and evaluation procedure before using predictions in further quantitative research.

For current source information or updated datasets, consult the original data providers.

## Licensing and Reuse

The repository provides public access to B-OPEN datasets and dashboard resources. Follow applicable source-specific reuse and attribution conditions and consult the project team regarding redistribution of derived products.

Acknowledge EPA AQS, MODIS MAIAC and ECMWF/Copernicus ERA5-Land and ERA5 source products and consult their respective data access and attribution conditions prior to redistribution.

## Citation and Versioning

When using B-OPEN, cite the associated research manuscript and the specific dataset or software revision used, along with relevant original data providers.

<<<<<<< HEAD

## Citation

If you use this dashboard, dataset, or any derived analytical products, please cite the associated research publication:

> Jha, S., Devkota, A., Seth, Y., Jabin, A., Unnikrishnan, A., & Usmani, M. (2026). *B-OPEN: Birmingham Open-access Data Repository*. Under Review: AGU GeoHealth.

Please cite the associated publication when using the datasets or analytical outputs from this project.

## Contact

For questions regarding the dashboard, datasets, methodology, or research project, please contact:
=======
> Jha, S., Devkota, A., Seth, Y., Jabin, A., Unnikrishnan, A., & Usmani, M. (2026). *B-OPEN: Birmingham Open-access Data Repository*. Manuscript under review at AGU GeoHealth (publication status as listed in the repository citation; update when a final citation is available).

**Versioning:** For reproducible use, record the Git commit or release associated with the data and software used, and cite the archived release identifier or DOI when applicable.

## Contact

For questions regarding the dashboard, datasets, methodology or research project, please contact:
 (Update PM2.5 dashboard documentation and interface)

**Dr. Avinash Unnikrishnan**  
Fouad H. Fouad Endowed Professor and Chair  
Department of Civil, Construction, and Environmental Engineering  

The University of Alabama at Birmingham  

- **Website:** [http://avinashu.com/](http://avinashu.com/)
- **Email:** [aunnikri@uab.edu](mailto:aunnikri@uab.edu)
- **Phone:** 205-934-1930

The University of Alabama at Birmingham (UAB)

- Website: [avinashu.com](https://avinashu.com/)
- Email: [aunnikri@uab.edu](mailto:aunnikri@uab.edu)
- Phone: 205-934-1930
>>>>>>> d9bd710 (Update PM2.5 dashboard documentation and interface)
