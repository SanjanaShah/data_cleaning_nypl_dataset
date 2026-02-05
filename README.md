# NYPL Menu Data Cleaning

## Overview
This repository contains cleaned datasets and project documentation for a data cleaning effort based on the New York Public Library’s *What’s on the Menu?* dataset. The project focuses on improving data quality to enable reliable analysis of dish popularity across events and time.

Only **cleaned data files and written reports** are included. Raw/original datasets and intermediate files are not part of this repository.

---

## Project Goal
The data cleaning process was guided by the following use case:

> **What are the most and least common dishes on menus across events and time?**

All filtering, normalization, and aggregation decisions were made to ensure the dataset is fit for this purpose.

---

## Repository Contents

### Cleaned Data
- **Menu.csv** – cleaned menu-level data with standardized event names and validated dates
- **MenuItem.csv** – cleaned menu–dish relationships with valid prices and years
- **MenuPage.csv** – cleaned page-level menu data with valid menu references and extracted year information
- **Dish.csv** – deduplicated and aggregated dish-level data with appearance counts and time ranges

### Documentation
- **Phase-I Report** – data profiling, use case definition, and initial quality assessment
- **Phase-II Report** – detailed description of data cleaning steps, rationale, integrity constraint validation, and workflow models

> All workflow diagrams, data profiling results, and constraint analyses are documented within the reports.

---

## Data Cleaning Highlights

- Removal of records with missing or invalid dates, prices, and identifiers  
- Standardization of event names across languages and formatting variations  
- Deduplication and normalization of dish names  
- Enforcement of integrity constraints (uniqueness, foreign key, domain, null constraints)  
- Aggregation of dish-level statistics (times appeared, menus appeared, first/last appearance)  

---

## Tools Used
- **Python (pandas)** – filtering, aggregation, deduplication, and consistency checks  
- **OpenRefine (GREL)** – clustering and standardization of event and dish names  
- **SQL / Datalog** – data profiling and integrity constraint analysis  
- **draw.io / YesWorkflow** – workflow modeling (documented in reports)

---

## Notes
- This repository represents a **cleaned, analysis-ready snapshot** of the dataset.
- Data was cleaned specifically for the stated use case; some records were intentionally removed.
- Original NYPL data is not redistributed here.

---

## Authors
- Aadithya Anumala  
- Sanjana Shah  
