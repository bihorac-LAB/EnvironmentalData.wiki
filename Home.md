# Exposome Geocoder Tool Wiki

Welcome to the **Exposome Geocoder Tool** documentation. This toolkit enables researchers to geocode patient location data and link it with environmental and social determinant datasets for comprehensive exposure analysis.

> **Note:** This toolkit does **not** require or share any Protected Health Information (PHI).

---

## What is the Exposome Geocoder Tool?

The Exposome Geocoder Tool is a **reproducible workflow** that:
- Converts patient addresses or coordinates into Census Tract (FIPS 11-digit) identifiers
- Links geocoded data with exposome datasets for environmental exposure analysis
- Supports integration with OMOP Common Data Model (CDM)
- Enables GIS-based linkage with social determinants of health (SDoH) indices

---

## Key Features

- **Multiple Input Formats**: Supports addresses, coordinates, and OMOP CDM data
- **Docker-Based**: Uses containerized DeGAUSS toolkit for reproducible geocoding
- **Privacy-First**: All geocoding happens locally - no PHI shared externally
- **Comprehensive**: Links with ADI, SVI, AHRQ, and other SDoH indices
- **Flexible**: Works with CSV files or direct database connections

---

## Getting Started

The geocoding and linkage workflow consists of these main steps:

1. **[Input Preparation](https://github.com/bihorac-LAB/Exposome/wiki/Input-Preparation)**: Prepare your address, coordinate, or OMOP data
2. **[Geocoding Setup](https://github.com/bihorac-LAB/Exposome/wiki/Geocoding-Setup)**: Configure Docker and geocoding environment
3. **[Running the Geocoder](https://github.com/bihorac-LAB/Exposome/wiki/Running-the-Geocoder)**: Execute geocoding to generate FIPS codes
4. **[Understanding Outputs](https://github.com/bihorac-LAB/Exposome/wiki/Understanding-Outputs)**: Interpret geocoded results and FIPS codes
5. **[GIS Linkage](https://github.com/bihorac-LAB/Exposome/wiki/GIS-Linkage)**: Link geocoded data with SDoH indices using PostGIS
6. **[Workflow Integration](https://github.com/bihorac-LAB/Exposome/wiki/Workflow-Integration)**: Integrate with OMOP CDM and data platforms

---

## Demo Resources

- **[Demo Video - FIPS Generation](https://www.loom.com/share/603607c1365342cb9fb2303566f529cc?sid=81cab3db-8189-4ad4-b1fd-baca7a73bf25)**
- **[Demo Video - Exposome Linkage](https://www.loom.com/share/bc4097b0d3db4f8f9132a06a49c17e71?sid=ad9671c1-6535-4bc9-b893-7e917efbcf75)**
- **[Sample Files on GitHub](https://github.com/bihorac-LAB/Exposome/tree/main/Tools/demo)**

---

## Office Hours & Training

Recent sessions covering this workflow:

- **[08-07-25]** Integration of GIS and SDoH data with OMOP ([Video](https://drive.google.com/file/d/1MHx7YWlWIVC2Dggjzw2uczT3MKyppWZ5/view?usp=share_link) | [Transcript](https://docs.google.com/document/d/1v0C3COo1O-KOKpd7haVm5GGmD5gbVR0I/edit?usp=sharing&ouid=104468275537210259794&rtpof=true&sd=true))
- **[09-18-25]** Processing OMOP location_history table ([Video](https://drive.google.com/file/d/1SWovm3vnf0PVbTC_qS6n3nBuf1dI169L/view?usp=share_link) | [Transcript](https://docs.google.com/document/d/1VII2X_NQhM69ZzUDwB6m4hsqDk6E1VCx/edit?usp=share_link&ouid=104468275537210259794&rtpof=true&sd=true))
- **[09-25-25]** End-to-end demo for GIS data with OMOP ([Video](https://drive.google.com/file/d/118fGVQS0ES0SV4Yu6pxLc4SB0Z08Mq9I/view?usp=share_link) | [Transcript](https://docs.google.com/document/d/1-rPcdQp-7TcEF9-Fgwqi12508Mx2seT9/edit?usp=share_link&ouid=104468275537210259794&rtpof=true&sd=true))
- **[10-16-2025]** End-to-end demo with address/latlong ([Video](https://drive.google.com/file/d/1L5OdVWa0AsuLKy-o0Uub8JNb1Wojw7ZO/view?usp=drive_link) | [Transcript](https://drive.google.com/file/d/1-P6edkHBfiAJKSG7ZKlkIj5Ej-u2EZ3G/view?usp=sharing))

---

## Docker Containers

This workflow uses **two Docker containers**:

1. **Exposome Geocoder Container** (`prismaplab/exposome-geocoder:1.0.3`)
   - Converts addresses/coordinates to Census Tract (FIPS) codes
   - Uses DeGAUSS backend for geocoding

2. **Exposome Linkage Container** (`ghcr.io/chorus-ai/chorus-postgis-sdoh:main`)
   - Integrates geocoded outputs with SDoH datasets
   - Produces analysis-ready `EXTERNAL_EXPOSURE.csv` file

---

## Support & Contributing

- **Questions?** Contact: [ic3-center@ufl.edu](mailto:ic3-center@ufl.edu)
- **Repository**: [https://github.com/bihorac-LAB/Exposome](https://github.com/bihorac-LAB/Exposome)
- **License**: MIT License
