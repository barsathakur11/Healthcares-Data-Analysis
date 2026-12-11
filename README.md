# Healthcare Analytics Dashboard

## Project Overview

This project explores synthetic healthcare records through an
interactive Power BI dashboard. It focuses on hospital admissions,
patient demographics, medical conditions, length of stay, billing
patterns, insurance coverage, and diagnostic test results.

The dashboard is designed to help users explore healthcare data and
understand patterns related to hospital operations and billing.

## Project Objectives

-   Analyse patient demographics and medical conditions.
-   Explore hospital admission patterns and admission types.
-   Examine billing amounts across insurance providers and admission
    categories.
-   Understand length-of-stay patterns.
-   Review diagnostic test results and medication categories.
-   Present key metrics and trends through interactive Power BI visuals.

## Dataset Description

The cleaned dataset contains **54,966 records and 17 columns**.

  -----------------------------------------------------------------------
  Category                            Fields
  ----------------------------------- -----------------------------------
  Patient details                     Name, Age, Gender, Blood Type, Age
                                      Group

  Medical details                     Medical Condition, Medication, Test
                                      Results

  Admission details                   Date of Admission, Discharge Date,
                                      Admission Type, Length of Stay

  Hospital details                    Doctor, Hospital, Room Number

  Billing details                     Insurance Provider, Billing Amount
  -----------------------------------------------------------------------

The dataset is synthetic and is used for learning and portfolio
demonstration. It does not represent actual patient records.

## Tools & Technologies

-   **Power BI** -- Interactive dashboard development and data
    visualisation
-   **Microsoft Excel** -- Data preparation and cleaning
-   **SQL Server** -- Data querying and analysis
-   **CSV** -- Storage of the cleaned dataset

## Dashboard Pages

The Power BI report contains three pages:

### 1. Home Page

Introduces the Healthcare Data Project and provides navigation to the
report sections.

### 2. Healthcare Overview

Presents an overview of patient admissions, demographics, medical
conditions, and length of stay.

### 3. Billing & Diagnostics

Explores insurance billing, billing by admission type, patient
demographics, and medical test results.

## Dataset & Project Files

``` text
Healthcare-Analytics/
│
├── README.md
│
├── Dashboard/
│   └── Healthcare_Analytics.pbix
│
└── Dataset/
    └── healthcare_dataset_cleaned.csv
```

## How to Use

1.  Clone or download this repository.
2.  Open the `.pbix` file using Microsoft Power BI Desktop.
3.  If Power BI asks for the dataset location, point it to the
    downloaded cleaned CSV file.
4.  Refresh the data if required.
5.  Explore the report using its pages, visuals, and available filters.

## Key Focus Areas

-   Patient demographics and medical conditions
-   Hospital admission trends
-   Length-of-stay analysis
-   Insurance provider billing
-   Admission-type billing
-   Diagnostic test result distribution

## Data Disclaimer

This project uses synthetic healthcare data for educational and
portfolio purposes only. The analysis should not be used to make
medical, clinical, insurance, or operational decisions.

## Author

**Barsa Ashok Thakur**

-   GitHub: [barsathakur11](https://github.com/barsathakur11)
-   LinkedIn: [barsathakur](https://www.linkedin.com/in/barsathakur/)

------------------------------------------------------------------------

If you find this project useful, feel free to explore the dashboard and
dataset.
