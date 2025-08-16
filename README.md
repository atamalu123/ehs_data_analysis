# Summary

This is meant to show how I approach analyzing EHR datasets given the limited characteristics, along with how I'd present these in report forms for both exploratory analysis and BI software reports/dashboards.

I split the analyses into 2 parts:

  1. Descriptive analysis - gives insight into patients' demographics, financials, clinical profiles. Also describes healthcare usage and quality of care.
  2. Scenarios - how EHR data is typically used: for analyzing hospital readmissions, medication utilization and adherence, and health disparities in preventative care

The original data for this analysis can be found [here](https://www.kaggle.com/datasets/enriquemas/200k-patients-ehr-dataset-demo-10-en-es-ru?select=demo_english.csv).

The data quality wasn't very good (it seems to have been generated with equal groupings across the board for age, sex, ethnicity, insurance type, region, etc.), so I re-generated the data with USA-based response variables and used that instead.

# Navigation

# Descriptive analyses 

Age & diagnoses: older patients show higher rates of hypertension, diabetes, heart disease, etc., and medications are chosen based on diagnosed conditions.

Socioeconomic & insurance: lower-income individuals are more likely to have Medicaid or be uninsured; those over 65 tend to have Medicare.

Comorbidities & follow‑ups: patients with more chronic conditions have more frequent follow‑up visits and higher hospital visit counts.

Lab values: blood pressure, cholesterol and glucose levels are elevated when relevant (e.g., hypertension, heart disease, diabetes).

## Demographics and financials 
    
  * Age distribution
  * Sex distribution 
  * Ethnicity breakdown
  * Geographic spread (country → region → hospital)
  * Between-hospital split
  * Socioeconomic level distribution
  * Insurance type
 
## Clinical profile

Primary/secondary diagnoses, comorbidities, meds, and allergies are critical for care coordination.

  * Prevalence of specific comorbidities
  * Top prescribed medications
  * Allergies
  * BMI distribution and obesity rate
  * % smokers, % alcohol users

## Healthcare usage 

Number of visits, ER visits, follow-up adherence are tracked for cost control, quality improvement, and pay-for-performance programs

  * Average hospital visits past year
  * Frequency of recent care types (e.g., inpatient, outpatient, ER)
  * Annual follow-up frequency distribution

## Quality of care metrics 

These are core to hospital performance metrics and CMS reporting.

  * Average follow-up adherence rates by hospital 
  * % of patients with follow-up visits meeting recommended frequency
  * Delay between diagnosis and treatment initiation
  * Readmission rates within 30 days (if identifiable from hospital_visits_past_year + visit dates)

# Scenarios

## Hospital Readmission Analysis

Objective: Identify trends and factors contributing to patient readmissions within 30 days of discharge.

Example tasks:

  * Calculate readmission rates by age group, diagnosis, hospital, and insurance type.
  * Compare readmission rates between patients with and without certain comorbidities (e.g., diabetes, hypertension).
  * Use chi-square or Fisher’s exact tests to see if readmission rates differ significantly by demographic or clinical factors.
  * Generate visualizations like bar charts for readmission rate by condition and hospital.

## Medication Utilization & Adherence Patterns

Objective: Examine prescription trends and adherence rates across demographics.

  * Determine the most prescribed medications by condition and hospital department.
  * Cross-tabulate medications with age, sex, and ethnicity to see if usage patterns differ.
  * Identify patients with medication changes in the past year and analyze associated diagnoses.
  * Check for seasonal trends in prescription rates (e.g., flu antivirals in winter).

## Health Disparities in Preventive Care

Objective: Evaluate whether preventive care usage (annual follow-ups, lab screenings, etc.) varies across socioeconomic or demographic groups.

Example tasks:

Compare annual follow-up frequency across socioeconomic levels, insurance types, and ethnic groups.

Assess BMI, smoking status, and alcohol use patterns by demographic category.

Use ANOVA or Kruskal-Wallis tests to check if average follow-up frequency differs significantly between groups.

Produce grouped bar charts or heatmaps showing disparities in preventive care.