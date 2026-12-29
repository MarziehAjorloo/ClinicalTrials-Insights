# ClinicalTrials Insights

**Healthcare Data Analytics | AI Research in Clinical Trials**

## About the Project

ClinicalTrials Insights is a healthcare data analytics project focused on exploring artificial intelligence (AI)-related research in clinical studies registered on ClinicalTrials.gov.

The project transforms large-scale clinical trial records into interactive Power BI dashboards to explore research trends, study characteristics, medical areas, and global research distribution.

## Data Source

- **Source:** [ClinicalTrials.gov](https://clinicaltrials.gov/)
- **API:** ClinicalTrials.gov API v2
- **Total Studies Retrieved:** 617,293
- **AI-Related Studies Identified:** 5,761
- **Unique Study Identifier:** NCT ID

## Dashboard Overview

The Power BI dashboard consists of six pages:

1. **Clinical Trials Overview** – Overview of clinical study records and key statistics.
2. **AI Research Landscape** – Analysis of AI-related studies by type, status, and medical conditions.
3. **Pulmonary & Lung AI Research** – Exploration of AI-related studies in pulmonary and lung research.
4. **Trends & Insights** – Analysis of research trends over time and study characteristics.
5. **Global AI Research Distribution** – Geographic exploration of AI-related clinical research.
6. **About & Methodology** – Data sources, processing workflow, identification approach, and limitations.

## Dashboard Preview

### 1. Clinical Trials Overview
![Clinical Trials Overview](Dashboard/01-Clinical-Trials-Overview.png)

### 2. AI Research Landscape
![AI Research Landscape](Dashboard/02-AI-Research-Landscape.png)

### 3. Pulmonary & Lung AI Research
![Pulmonary & Lung AI Research](Dashboard/03-Pulmonary-Lung-AI-Research.png)

### 4. Trends & Insights
![Trends & Insights](Dashboard/04-Trends-Insights.png)

### 5. Global AI Research Distribution
![Global AI Research Distribution](Dashboard/05-Global-AI-Research-Distribution.png)

### 6. About & Methodology
![About & Methodology](Dashboard/06-About-Methodology.png)

## Methodology

The workflow includes:

- Retrieving clinical study records through the ClinicalTrials.gov API v2.
- Extracting and processing relevant study information.
- Removing duplicate records using NCT IDs.
- Identifying AI-related studies through keyword-based and text-based screening.
- Organizing related study information into structured tables.
- Building interactive visualizations and analytical measures in Power BI.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Python
- ClinicalTrials.gov API v2

## Limitations

AI-related study identification relies on selected keywords and textual information. Missing data and overlapping geographic records may affect some analyses. The dashboard provides descriptive and exploratory insights rather than clinical effectiveness assessments or causal conclusions.

## Project Purpose

This project demonstrates the application of data analytics, data modeling, and business intelligence techniques to large-scale healthcare research data.

## Download Dashboard

The complete Power BI dashboard is available for download:

[Download ClinicalTrials Insights (.pbix)](https://healthtechailab.ir/downloads/ClinicalTrials_Insights.pbix)

**File format:** Power BI Desktop (.pbix)
