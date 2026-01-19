# UIDAI Data Hackathon 2026 – Aadhaar Stress Index (ASI)

## Project Summary
This project analyzes UIDAI-provided datasets to identify regions where Aadhaar reliability may be under stress due to:
1) Low enrolment access
2) High demographic update churn
3) High biometric update activity

A composite metric called **Aadhaar Stress Index (ASI)** is computed at district level to highlight high-risk districts.

**UIDAI needs a data-driven method to identify districts under stress due to low enrolment and high update churn**

---

## Datasets Used
1. **Aadhaar Enrolment Dataset**
   - Files: 3 CSV chunks
   - Key columns used: `date`, `state`, `district`, `pincode`, `age_0_5`, `age_5_17`, `age_18_greater`

2. **Demographic Update Dataset**
   - Files: 5 CSV chunks
   - Key columns used: `date`, `state`, `district`, `pincode`, update-related columns, and `total_updates`

3. **Biometric Update Dataset**
   - Files: 4 CSV chunks
   - Key columns used: `date`, `state`, `district`, `pincode`, biometric update columns, and `total_bio_updates`

---

## Folder Structure
ACT-AI_UIDAI_HACKATHON/
├── data/
│ ├── api_data_aadhar_enrolment_.csv
│ ├── api_data_aadhar_demographic_.csv
│ ├── api_data_aadhar_biometric_*.csv
│ ├── combined_enrollment.csv
│ ├── combined_demographic.csv
│ ├── combined_biometric.csv
│ └── final_outputs/
│ └── final_asi_scores.csv
├── notebooks/
│ ├── 01_enrollment_analysis.ipynb
│ ├── 03_demographic_analysis.ipynb
│ ├── 05_biometric_analysis.ipynb
│ └── ACT_AI_Analysis.ipynb
├── visuals/
│ ├── 00_data_quality/
│ ├── 01_enrolment/
│ ├── 02_demographic/
│ ├── 03_biometric/
│ └── 04_asi_final/
├── reports/
├── requirements.txt
└── README.md


---

## Notebooks Overview
- **01_enrollment_analysis.ipynb**
  - Enrolment dataset analysis and key insights
  - Creates `combined_enrollment.csv`

- **03_demographic_analysis.ipynb**
  - Demographic update dataset analysis and key insights
  - Creates `combined_demographic.csv`

- **05_biometric_analysis.ipynb**
  - Biometric update dataset analysis and key insights
  - Creates `combined_biometric.csv`

- **ACT_AI_Analysis.ipynb**
  - Loads merged datasets
  - Standardizes geographic names (state/district)
  - Computes **Aadhaar Stress Index (ASI)**
  - Generates final visuals in `visuals/`
  - Exports final ASI scores to `data/final_outputs/final_asi_scores.csv`





### Methodology:
- cleaning
- merging
- feature engineering
- normalization
- ASI computation

### Reproducibility order
1. `01_enrollment_analysis.ipynb`
2. `03_demographic_analysis.ipynb`
3. `05_biometric_analysis.ipynb`
4. `ACT_AI_Analysis.ipynb`

---

## Aadhaar Stress Index (ASI)
ASI is computed as:

ASI = 0.4 × (1 − Enrolment_norm) + 0.3 × Demographic_norm + 0.3 × Biometric_norm

Where each component is Min-Max normalized at district level.

---

## How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt


2. Run notebooks in this order:
   1) `notebooks/01_enrollment_analysis.ipynb`
   2) `notebooks/03_demographic_analysis.ipynb`
   3) `notebooks/05_biometric_analysis.ipynb`
   4) `notebooks/ACT_AI_Analysis.ipynb`

---

## Outputs
After running the notebooks, the following outputs are generated:



### Final tables
- `data/final_outputs/final_asi_scores.csv` (State + District ASI ranking)
- `data/final_outputs/district_daily_trends.csv` (Date-wise State + District trends for dashboard)



### Visualisations
Saved in `visuals/`:
- `visuals/00_data_quality/` (data cleaning proof)
- `visuals/01_enrolment/`
- `visuals/02_demographic/`
- `visuals/03_biometric/`
- `visuals/04_asi_final/`




---


### Dashboards

An interactive dashboard was created to support ASI monitoring and drill-down analysis.

## Dashboard File

dashboards/ASI_Dashboard.html

## Dashboard Screenshots

dashboards/screenshots/page1_national_summary.png

dashboards/screenshots/page2_district_trends.png

## Data Sources Used in Dashboard

# The dashboard is built using these output files generated from the notebooks:

data/final_outputs/final_asi_scores.csv (State + District ASI ranking)

data/final_outputs/district_daily_trends.csv (Date-wise trends for State → District drilldown)

## Dashboard Pages

# ASI National Summary

KPI cards (enrolment, updates, avg ASI, high-risk districts)

Top 10 high ASI districts

Risk level distribution

Average ASI by state

# District Drilldown + Trends

State → District selection

Date-wise trends:

total enrolment

demographic updates

biometric updates


