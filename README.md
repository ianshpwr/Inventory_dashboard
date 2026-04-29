# Rossmann Store Sales Analysis and Forecasting

## 1. Overview

This repository contains the data and analysis for the Rossmann store sales forecasting project. The primary goal is to clean, preprocess, and analyze the sales data to build a model for predicting future sales.

---

## 2. Dataset Description

The project utilizes the Rossmann stores dataset, which includes daily sales data for 1,115 stores. The data is organized into the following directories:

- **`RawDataset/`**: Contains the original, unprocessed dataset (`RawDataset.csv`). This data has several inconsistencies, including mixed date formats, missing values, and varied data types.

- **`Cleaned Dataset/`**: Contains the cleaned and preprocessed dataset (`CleanedDataset.csv`). This version of the data is ready for analysis and modeling. This directory also includes documentation on the cleaning process in `SALES.md` and `STORES.md`.

- **`Calculation & Pivot Tables/`**: Contains pivot tables (`Pivot Tables.csv`) with aggregated sales and customer data. These tables provide a summary of the data by store and day of the week.

---

## 3. Data Cleaning and Preprocessing

A significant part of this project involved cleaning and preprocessing the raw data to make it suitable for analysis. The detailed cleaning process is documented in `Cleaned Dataset/SALES.md` and `Cleaned Dataset/STORES.md`.

Key cleaning steps included:

- **Standardizing Date Formats:** Converted multiple date formats (`24/05/15`, `2013-03-26`, `13.07.23`) into a consistent `YYYY-MM-DD` format.
- **Handling Missing Values:** Addressed missing values in `Sales`, `Customers`, and `CompetitionDistance` columns.
- **Correcting Data Types:** Ensured that each column has the correct data type (e.g., converting `Sales` to float, `DayOfWeek` to integer).
- **Removing Inconsistencies:** Removed currency symbols, comma separators, and extraneous text from numerical columns.
- **Feature Engineering:** Created new features like `CompetitionDuration` from existing columns.

---

## 4. Analysis

The cleaned data was used to perform exploratory data analysis. The `Calculation & Pivot Tables/` directory contains pivot tables that summarize the data in various ways:

- **Sales and Customers by Store:** Aggregated total and average sales and customers for each store.
- **Sales and Customers by Day of the Week:** Calculated average sales and customers for each day of the week to analyze weekly patterns.

These analyses help in understanding the key factors that influence sales and provide a basis for feature selection in a forecasting model.

---

## 5. File Structure

```
.
├── Calculation & Pivot Tables/
│   └── Pivot Tables.csv
├── Cleaned Dataset/
│   ├── CleanedDataset.csv
│   ├── RawDataset.csv
│   ├── SALES.md
│   └── STORES.md
├── Dashboards/
├── Documnetation/
├── README.md
└── RawDataset/
    └── RawDataset.csv
```

---

## 6. How to Use

1.  **Explore the Raw Data:** Start by examining the `RawDataset/RawDataset.csv` to understand the initial state of the data.
2.  **Understand the Cleaning Process:** Review the documentation in `Cleaned Dataset/SALES.md` and `Cleaned Dataset/STORES.md` to see how the data was cleaned.
3.  **Analyze the Cleaned Data:** Use the `Cleaned Dataset/CleanedDataset.csv` for any analysis or modeling tasks.
4.  **Review the Pivot Tables:** Check the `Calculation & Pivot Tables/Pivot Tables.csv` for a quick overview of the aggregated data.
