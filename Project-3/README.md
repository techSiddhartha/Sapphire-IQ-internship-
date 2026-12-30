# Smoking and Health Analysis Dashboard

**Healthcare Analytics | Microsoft Power BI | DAX**

## Project Overview

The Smoking and Health Analysis Dashboard is an interactive healthcare analytics project developed using Microsoft Power BI as part of the Sapphire IQ project.

The objective is to analyze patient-level data to understand smoking patterns, health conditions, blood pressure categories, cholesterol levels, and demographic trends.

The dashboard provides interactive visualizations and key performance indicators (KPIs) to help users explore patient health information and identify patterns in the dataset.

This project is intended for educational and exploratory analysis. It does not provide medical diagnoses or establish that smoking causes specific health conditions.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset
- Data Visualization and Exploratory Data Analysis

## Dataset Overview

The project uses a patient-level dataset containing 10,000 records.

The dataset includes information related to:

- Patient age and demographics
- Smoking status
- Cigarettes consumed per day
- Years of smoking
- Diagnosed organ categories
- Health conditions
- Systolic and diastolic blood pressure
- Total cholesterol levels

**Data validation:**
- Total records: 10,000
- Patient ID distinct count: 10,000
- Patient ID unique count: 10,000
- Power Query validation: 100% valid for the checked fields
- Errors and empty values: 0% in the validation checks performed

## Project Objectives

### 1. Patient Health KPIs

Created four KPI measures:

- Total Patients
- Total Current Smokers
- Patients with Recorded Organ
- Patients with Recorded Health Condition

### 2. DAX Calculated Columns

Created calculated columns to support analysis:

- Age Group
- BP Risk Category
- Estimated Smoking Exposure

### 3. Smoking Patterns and Health Indicators

Developed visualizations to analyze:

- Average cigarettes consumed per day by smoking status
- Organ-wise health condition distribution
- Smoking status distribution among patients
- Average cholesterol levels across BP risk categories

### 4. Demographic and Exposure Analysis

Analyzed:

- Current smokers across different age groups
- Recorded health conditions across estimated smoking exposure categories

## KPI Calculations

The following DAX measures were used:

**Total Patients**
```dax
Total Patients =
COUNTROWS('Smoking_Health_Analysis')
```

**Total Current Smokers**
```dax
Total Current Smokers =
CALCULATE(
    COUNTROWS('Smoking_Health_Analysis'),
    'Smoking_Health_Analysis'[Smoking_Status] = "Current Smoker"
)
```

**Patients with Recorded Organ**
```dax
Patients with Recorded Organ =
CALCULATE(
    COUNTROWS('Smoking_Health_Analysis'),
    'Smoking_Health_Analysis'[Diagnosed_Organ]
        <> "No Recorded Organ Condition"
)
```

**Patients with Recorded Health Condition**
```dax
Patients with Recorded Health Condition =
CALCULATE(
    COUNTROWS('Smoking_Health_Analysis'),
    'Smoking_Health_Analysis'[Health_Condition]
        <> "No Diagnosed Condition"
)
```

## Dashboard Features

The dashboard includes:

- Four interactive KPI cards
- Six analytical charts
- Smoking Behaviour slicer
- Patient Age Group slicer
- Blood Pressure Risk slicer
- Interactive filtering across dashboard visuals

## Dashboard Preview

![Smoking and Health Analysis Dashboard](screenshots/dashboard.png)

## Key Findings

The dashboard enables exploration of:

1. Smoking status distribution among patients.
2. Differences in average cholesterol across BP risk categories.
3. Current smoker distribution across age groups.
4. Distribution of recorded health conditions across estimated smoking exposure categories.

Specific numerical findings should be interpreted from the dashboard and verified against the underlying dataset.

## Analytical Limitations

- BP Risk Category uses simplified analytical thresholds and is not a clinical diagnosis.
- Estimated Smoking Exposure is a proxy based on cigarettes per day and years of smoking.
- Former smokers may be classified as having no recorded exposure when their current cigarettes-per-day value is zero, even if they smoked in the past.
- Average cigarettes per day represents the recorded current daily consumption, not historical consumption among former smokers.
- Observed patterns do not establish causation.

## How to Use the Dashboard

1. Open the `.pbix` file using Microsoft Power BI Desktop.
2. Use the Smoking Behaviour slicer to filter smoking categories.
3. Use the Patient Age Group slicer to explore different age ranges.
4. Use the Blood Pressure Risk slicer to examine BP categories.
5. Observe how KPI cards and charts respond to the selected filters.

## Project Files

- `data/` – Original dataset, if permitted for sharing.
- `dashboard/` – Power BI dashboard file.
- `screenshots/` – Dashboard screenshot and PDF export.
- `README.md` – Project documentation.

## Conclusion

This project demonstrates the application of Power BI, Power Query, DAX, and data visualization techniques to explore patient-level healthcare data.

It provides an interactive way to examine smoking patterns, patient demographics, and selected health indicators through a structured analytical dashboard.
