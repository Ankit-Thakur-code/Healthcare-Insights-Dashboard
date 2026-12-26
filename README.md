
# Healthcare Insights Dashboard | Power BI

## Project Overview

An interactive Healthcare Analytics Dashboard developed using Microsoft Power BI to analyse 10,000 patient admission records. The project focuses on patient demographics, medical conditions, admission trends, hospital operations, insurance distribution and financial performance.

The dashboard transforms healthcare data into meaningful visual insights through interactive reports, KPIs and analytical visualizations.

## Project Objectives

- Analyse patient admission patterns and demographic trends.
- Identify the most frequently recorded medical conditions.
- Evaluate medical test results across different patient groups.
- Analyse hospital billing and financial performance.
- Understand admission distribution across insurance providers.
- Present actionable insights through interactive dashboards.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data Visualization
- CSV Dataset

## Dataset Overview

The healthcare dataset contains 10,000 patient admission records, including information related to:

- Patient age and gender
- Blood type
- Medical conditions
- Admission and discharge dates
- Admission types
- Hospitals and doctors
- Insurance providers
- Billing amounts
- Medications and test results

## Key Performance Indicators (KPIs)

| Metric | Value |
|---|---:|
| Total Admissions | 10,000 |
| Average Patient Age | 51.5 years |
| Average Length of Stay | 15.6 days |
| Total Billing | 255M |
| Average Billing | 25.5K |
| Distinct Medical Conditions | 6 |
| Distinct Medications | 5 |
| Insurance Providers | 5 |
| Abnormal Test Rate | 34.56% |

## Dashboard Preview

### 1. Healthcare Overview

Provides an overall summary of patient admissions, healthcare KPIs, quarterly admission trends, medical conditions, admission types and test results.

![Healthcare Overview](Screenshots/Healthcare_Overview.png)

### 2. Patient and Medical Analysis

Focuses on patient demographics, age group distribution, medical conditions, test results and the relationship between average patient age and billing amounts.

![Patient and Medical Analysis](Screenshots/Patient_Medical_Analysis.png)

### 3. Hospital and Financial Analysis

Analyses hospital billing performance, insurance provider distribution, average billing by admission type and billing variations across medical conditions.

![Hospital and Financial Analysis](Screenshots/Hospital_Financial_Analysis.png)

### 4. Key Insights

Summarises the major analytical findings derived from the healthcare dashboard.

![Key Insights](Screenshots/Key_Insights.png)

## Key Analytical Findings

- Asthma recorded the highest number of admissions, with 1,708 records, followed by Cancer with 1,703 records.
- Patients aged 65 and above accounted for the highest number of admissions, with approximately 3,100 records.
- Abnormal test results represented 34.56% of total records, followed by Inconclusive (32.77%) and Normal (32.67%).
- Urgent and Elective admissions had an average billing amount of approximately 26K, compared to 25K for Emergency admissions.
- Smith and Sons recorded the highest total hospital billing of approximately 477.6K.
- Admissions were relatively evenly distributed across all five insurance providers.
- The average length of hospital stay was 15.6 days.

## Technical Skills Demonstrated

- Data preparation and transformation
- DAX measures and calculated columns
- KPI development
- Interactive slicers and filtering
- Time-based trend analysis
- Financial and operational analysis
- Dashboard design and data storytelling
- Business intelligence reporting

## Repository Structure

    Healthcare-Insights-Dashboard/
    |
    |-- Healthcare Anlysis.pbix
    |-- healthcare_dataset.csv
    |-- README.md
    |
    |-- Screenshots/
        |-- Healthcare_Overview.png
        |-- Patient_Medical_Analysis.png
        |-- Hospital_Financial_Analysis.png
        |-- Key_Insights.png

## How to Use

1. Download the Power BI (.pbix) file and healthcare dataset.
2. Open the project using Microsoft Power BI Desktop.
3. Update the dataset source path if required.
4. Refresh the data.
5. Explore the dashboard using interactive slicers and filters.

## Project Limitations

- The dataset does not explicitly specify the billing currency. Therefore, billing amounts should be interpreted as unspecified monetary units.
- The findings are descriptive and do not establish causal relationships.
- The dashboard is intended for analytical and educational purposes, not clinical decision-making.

## Conclusion

This project demonstrates the application of business intelligence and data analytics techniques to healthcare data. It highlights how Power BI can be used to monitor healthcare KPIs, identify patterns, evaluate financial performance and communicate meaningful insights through interactive visualizations.

## Author

**Ankit Thakur**

M.Sc. Mathematics and Data Science | MIT World Peace University, Pune

Aspiring Data Analyst | Data Science Enthusiast

[GitHub Profile](https://github.com/Ankit-Thakur-code)
