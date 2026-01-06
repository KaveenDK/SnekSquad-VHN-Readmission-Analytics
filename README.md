# 🏥 SnekSquad: VHN Readmission Analytics

**Project:** Strategic Patient Risk Stratification & Readmission Predictive Modeling for Vitality Health Network (VHN)
**Module:** ITS 2122 - Python for Data Science & AI

---

## 📌 Project Overview

The **Vitality Health Network (VHN)** is facing a critical challenge: a **18% readmission rate** among diabetic patients, leading to financial penalties under the CMS Hospital Readmissions Reduction Program (HRRP).

**Our Mission:**
As the Health Informatics Consultant team (**SnekSquad**), we are tasked with:

1.  **Analyzing** the drivers of diabetic readmissions.
2.  **Enriching** internal data with external ICD-9 medical descriptions.
3.  **Developing** the **Vitality Complexity Index (VCI)**, a custom risk scoring algorithm to identify high-risk patients.
4.  **Providing** strategic recommendations to the executive board.

---

## 📂 Project Structure

```text
SnekSquad-VHN-Readmission-Analytics/
│
├── data/
│   ├── raw/                           <-- Original 'diabetic_data.csv' & 'IDs_mapping.csv'
│   └── processed/                     <-- Cleaned data (sanitized by Data Engineer)
│
├── dev_notebooks/                     <-- INDIVIDUAL WORKSPACES
│   ├── phase1_sanitation_asan.ipynb      <-- Data Cleaning & Pre-processing
│   ├── phase2_scraping_manuth.ipynb      <-- Web Scraping (ICD-9 Codes)
│   ├── phase3_eda_clinical_shehan.ipynb  <-- Clinical & Medication Analysis
│   ├── phase3_eda_ops_prasadi.ipynb      <-- Operations & Demographic Analysis
│   └── phase4_vci_logic_kaveen.ipynb     <-- VCI Algorithm & Risk Stratification (Leader)
│
├── figures/                           <-- Exported charts for the Final Report
│
├── final_deliverables/                <-- SUBMISSION FILES
│   ├── Technical_Appendix.ipynb       <-- Merged Master Notebook
│   └── Strategic_Insight_Report.pdf   <-- Executive Business Report
│
├── .gitignore
├── README.md
└── requirements.txt
```
