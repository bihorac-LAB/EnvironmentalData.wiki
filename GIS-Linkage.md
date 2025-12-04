# GIS Linkage with PostGIS

This guide explains how to link your geocoded data with Social Determinants of Health (SDoH) indices using the PostGIS-Exposure tool.

---

## Overview

After geocoding your data to obtain FIPS codes and coordinates, the next step is to spatially join this data with geospatial indices to produce analysis-ready exposure data.

**Purpose:**

- Link geocoded locations with environmental and social determinant datasets
- Generate `EXTERNAL_EXPOSURE.csv` with ADI, SVI, AHRQ, and other SDoH metrics
- Prepare data for clinical research and exposure analysis

---

## What is PostGIS-Exposure?

The [PostGIS-Exposure tool](https://github.com/chorus-ai/chorus-container-apps/tree/main/postgis-exposure) is a Docker-based containerized system that:

1. Runs a PostgreSQL database with PostGIS spatial extension
2. Loads geospatial SDoH datasets
3. Performs spatial joins between your locations and SDoH boundaries
4. Produces enriched exposure tables

**Container Image:** `ghcr.io/chorus-ai/chorus-postgis-sdoh:main`

---

## Prerequisites

### Required Files

1. **LOCATION.csv** - Updated with geocoded latitude/longitude from Step 2
2. **LOCATION_HISTORY.csv** - Entity-location relationships with date ranges
3. **DATA_SRC_SIMPLE.csv** - Data source metadata (centrally managed)
4. **VRBL_SRC_SIMPLE.csv** - Variable metadata (centrally managed)

**Sample file:** [DATA_SRC_SIMPLE.csv](https://github.com/chorus-ai/chorus-container-apps/blob/main/postgis-exposure/csv/DATA_SRC_SIMPLE.csv)
**Sample file:** [VRBL_SRC_SIMPLE.csv](https://github.com/chorus-ai/chorus-container-apps/blob/main/postgis-exposure/csv/VRBL_SRC_SIMPLE.csv)

> **Important:** Do **not** date-shift your `LOCATION`/`LOCATION_HISTORY` files before linkage. Date shifting (if applicable) should occur **after** this step.


### Repository Setup

Clone the postgis-exposure repository:

```bash
cd ~/Documents
git clone https://github.com/chorus-ai/chorus-container-apps.git
cd chorus-container-apps/postgis-exposure
```

---

## Workflow Steps

### Step 1: Identify Required Variables

- Review `VRBL_SRC_SIMPLE.csv` to identify the variables you need.
- Create a comma-separated list of variable IDs you need (e.g., `134,135,136`).

### Step 2: Identify Data Sources

- Review `DATA_SRC_SIMPLE.csv` for data source IDs
- Create a comma-separated list of data source IDs (e.g., `1234,5150,9999`).

### Step 3: Start the PostGIS Container

Run the Docker container with your selected variables and data sources:

```bash
docker run --rm --name postgis-chorus \
  --env POSTGRES_PASSWORD=dummy \
  --env VARIABLES=134,135,136 \
  --env DATA_SOURCES=1234,5150,9999 \
  -v $(pwd)/source:/source \
  -d ghcr.io/chorus-ai/chorus-postgis-sdoh:main
```

### Step 4: Generate External Exposure File

Once the container is ready, execute the exposure generation script:

```bash
docker exec postgis-chorus /app/produce_external_exposure.sh
```

---

## Output: EXTERNAL_EXPOSURE.csv

### File Structure

| Column | Description | Example |
|--------|-------------|---------|
| entity_id | Entity identifier (e.g., person_id) | 3763 |
| location_id | Location identifier | 1 |
| start_date | Exposure period start | 1998-01-01 |
| end_date | Exposure period end | 2020-01-01 |
| latitude | Geocoded latitude | 36.75891146 |
| longitude | Geocoded longitude | -119.7902719 |
| fips | Census tract FIPS code | 06019002902 |
| variable_id | SDoH variable identifier | 134 |
| variable_name | Variable name | ADI_NATRANK |
| value | Variable value | 87 |
| data_source_id | Data source identifier | 9999 |

### Sample Data

```csv
entity_id,location_id,start_date,end_date,latitude,longitude,fips,variable_id,variable_name,value,data_source_id
3763,1,1998-01-01,2020-01-01,36.75891146,-119.7902719,06019002902,134,ADI_NATRANK,87,9999
3763,1,1998-01-01,2020-01-01,36.75891146,-119.7902719,06019002902,135,SVI_OVERALL,0.72,5150
```

---

[Return to Home](https://github.com/bihorac-LAB/EnvironmentalData/wiki/Home)
