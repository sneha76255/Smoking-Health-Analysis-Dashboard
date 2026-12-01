# Smoking and Health Analysis Dashboard

**Sapphire IQ | Healthcare Analytics | Power BI**

## Project Overview

This project focuses on analyzing patient smoking habits, health conditions, demographic patterns, and health indicators such as cholesterol and blood pressure.

The dashboard is designed to help management understand patient-level data and support data-driven healthcare analysis.

This project is developed for educational and exploratory purposes only. It does not provide medical diagnosis or establish causation.

## Project Objectives

- Analyze overall patient KPIs.
- Understand smoking status distribution.
- Analyze average cigarettes consumed per day by smoking status.
- Compare health conditions across different organs.
- Analyze cholesterol levels across blood pressure categories.
- Identify current smokers across different age groups.
- Explore health conditions across estimated smoking exposure levels.

## Dataset Information

- Dataset: Smoking and Health Analysis
- Total Records: 10,000
- Total Columns: 15
- Missing Values: 0
- Patient Identifier: Patient_ID

## Key Performance Indicators (KPIs)

| Metric | Value |
|---|---:|
| Total Patients | 10,000 |
| Current Smokers | 3,015 |
| Patients with Recorded Organ Category | 7,227 |
| Patients with Recorded Health Condition | 5,772 |
| Average Age | 51.3 |
| Average Cholesterol | 196.9 mg/dL |
| Average Cigarettes per Day (Current Smokers) | 17.1 |

## Tools & Technologies

- Microsoft Power BI
- Microsoft Excel
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- DAX

## Data Preparation

- Checked dataset quality and missing values.
- Used Patient_ID as the patient identifier.
- Parsed Diagnosis_Date as a date field.
- Created Age_Group categories.
- Created simplified BP_Risk_Category classifications.
- Calculated Estimated_Pack_Years.
- Created Smoking_Exposure_Level categories.

## Dashboard Features

- Patient KPI Cards
- Smoking Status Distribution
- Current Smokers by Age Group
- Organ-wise Health Condition Analysis
- Average Cholesterol by BP Category
- Smoking Exposure vs Health Conditions
- Gender, Region, Age Group and Smoking Status Filters

## Project Deliverables

1. Smoking_Health_Analysis_Dashboard.xlsx
2. Smoking_Health_Analysis.csv
3. PowerBI_DAX_Measures_and_Columns.txt
4. PowerBI_Build_Guide.txt
5. Smoking_Health_Analysis.ipynb
6. Smoking_Health_Analysis_Report.pdf

## How to Run the Project

1. Download the project files.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Load the CSV dataset.
5. Execute the analysis cells.
6. For Power BI, import the CSV dataset into Power BI Desktop.
7. Follow the Power BI Build Guide and apply the provided DAX measures and calculated columns.
8. Save the completed Power BI report as a PBIX file.

## Important Notes & Limitations

- BP categories and smoking exposure groups are simplified, project-defined descriptive categories.
- Estimated pack-years are calculated using cigarettes per day and years smoking.
- The dataset is observational.
- Association does not prove causation.
- The analysis is not intended for medical diagnosis or individual risk assessment.

## Conclusion

This project demonstrates how Excel, Python, and Power BI can be used to analyze smoking patterns, patient demographics, and health indicators through data visualization and exploratory analytics.

**Project Domain:** Healthcare Analytics

**Organization:** Sapphire IQ
