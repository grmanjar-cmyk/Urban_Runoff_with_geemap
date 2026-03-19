# Urban Stormwater Runoff Risk Mapping
![Stormwater Runoff Map](urban_runoff_map.jpg)

## Overview
This project identifies potential **Stormwater Hotspots**—areas where significant hydrological drainage intersects with high-density urban surfaces. By isolating areas where pavement and concrete are immediately adjacent to high-volume drainage flows, this tool highlights opportunity zones for structural Best Management Practices (BMPs).

The analysis leverages **Google Earth Engine (GEE)** via the Python `geemap` library to process and visualize large-scale spatial datasets without local computational bottlenecks.

## Skills Demonstrated
* **Spatial Data Science:** Handling resolution mismatches between diverse raster datasets (90m vs 30m).
* **Cloud Computing:** Querying and processing petabyte-scale data using Google Earth Engine API.
* **Geospatial Python:** Utilizing `geemap` for interactive mapping and visualization.
* **Hydrological Modeling:** Applying flow accumulation data to real-world urban infrastructure problems.

## Methodology & Datasets
1. **Visual Context:** Sentinel-2 Surface Reflectance (True Color).
2. **Hydrological Flow:** MERIT Hydro high-resolution water flow data (90m) to map precise drainage networks (>0.5 km² accumulation).
3. **Urban Infrastructure:** USGS National Land Cover Database (NLCD) to isolate highly impervious surfaces (>50% paved).
4. **Intersection & Buffering:** Applied a 150-meter focal maximum buffer (`focal_max`) to the drainage network to account for spatial resolution mismatches before intersecting with the impervious surface mask.

## Installation & Setup
To run this notebook locally or in Google Colab, you need a Google Earth Engine account and project set up. 

1. Clone the repository:
   ```bash
   git clone [https://github.com/yourusername/urban-runoff-mapping.git](https://github.com/yourusername/urban-runoff-mapping.git)
