# NHANES PCOS & Cardiovascular Risk Analysis

## Overview
This repository contains an epidemiological data analysis pipeline investigating the intersection of hyperandrogenism, Polycystic Ovary Syndrome (PCOS), and cardiovascular disease risk. Utilizing the National Health and Nutrition Examination Survey (NHANES) 2013-2014 database, this project models the relationship between clinical hyperandrogenism, Free Androgen Index (FAI), and the prevalence of Stage 1 Hypertension in different female age strata (reproductive vs. post-menopausal).

## Project Objectives
* **Cohort Identification:** Isolate female patients exhibiting clinical or pharmacological markers of PCOS (ICD-10 code `E28.2`) and hyperandrogenism (Total Testosterone > 40 ng/dL).
* **Cardiovascular Profiling:** Cross-reference the hyperandrogenic cohort with systolic blood pressure readings to identify the prevalence of early-stage hypertension (Systolic BP > 130 mmHg).
* **Endocrinological Analysis:** Calculate the Free Androgen Index (FAI) using Total Testosterone and Sex Hormone-Binding Globulin (SHBG).
* **Demographic Stratification:** Analyze the shift in hormonal profiles (Testosterone and Estradiol) and cardiovascular risk as patients transition from reproductive age ($\le 45$ years) to post-menopause ($> 55$ years).

## Data Sources
Data is programmatically fetched from the CDC servers using the `nhanesA` package. The analysis primarily relies on the **NHANES 2013-2014 cycle** (`_H` suffix):
* `DEMO_H`: Demographics (Age, Gender)
* `RXQ_RX_H`: Prescription Medications (Identifying Metformin, Spironolactone, Oral Contraceptives)
* `TST_H`: Sex Steroid Hormones (Total Testosterone, SHBG, Estradiol)
* `BPX_H`: Blood Pressure Examination

## Methodology
1. **Biomarker Filtering:** Female participants are filtered for biochemical hyperandrogenism.
2. **FAI Calculation:** Calculated to accurately assess biologically active testosterone using the formula:
   $$FAI = \left( \frac{\text{Total Testosterone (ng/dL)} \times 0.0347}{\text{SHBG (nmol/L)}} \right) \times 100$$
3. **Cardiovascular Mapping:** Patients are joined with their first systolic blood pressure reading to evaluate hypertension prevalence within the isolated cohort.
4. **Age Stratification:** The cohort is divided by reproductive and menopausal status to observe variations in cardiovascular load and endocrinological shifts.

## Prerequisites & Installation
This pipeline is written in **R** and optimized for execution in a Jupyter Notebook / Google Colab environment.

### Required R Packages
* `nhanesA` (Data retrieval API)
* `dplyr` / `tidyverse` (Data manipulation and pipeline architecture)
* `igraph` (Network analysis mapping)
* `ggplot2` (Data visualization)

To install the required dependencies, run:
```R
install.packages(c("dplyr", "tidyverse", "igraph", "nhanesA", "ggplot2"))
