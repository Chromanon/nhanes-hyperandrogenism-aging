# NHANES PCOS & Cardiovascular Risk Analysis: A Lifelong Metabolic Perspective

## Overview
This repository contains an epidemiological data analysis pipeline investigating the intersection of hyperandrogenism, Polycystic Ovary Syndrome (PCOS), and cardiovascular disease (CVD) risk. 

Crucially, this project approaches PCOS not merely as a fertility disorder of reproductive age, but as a **lifelong metabolic syndrome**. Utilizing the National Health and Nutrition Examination Survey (NHANES) 2013-2014 database, this project models the relationship between clinical hyperandrogenism, Free Androgen Index (FAI), and the prevalence of Stage 1 Hypertension across both reproductive and post-menopausal female cohorts.

## Project Objectives
* **Cohort Identification:** Isolate female patients exhibiting clinical or pharmacological markers of PCOS (ICD-10 code `E28.2`) and biochemical hyperandrogenism (Total Testosterone > 40 ng/dL).
* **Cardiovascular Profiling:** Cross-reference the hyperandrogenic cohort with systolic blood pressure readings to identify the prevalence of early-stage hypertension (Systolic BP > 130 mmHg).
* **Endocrinological Analysis:** Calculate the Free Androgen Index (FAI) utilizing Total Testosterone and Sex Hormone-Binding Globulin (SHBG) to map biologically active androgens.
* **Menopausal Stratification:** Analyze the persistence and evolution of hormonal profiles and cardiovascular load as patients transition from reproductive age ($\le 45$ years) into post-menopause ($> 55$ years), challenging the misconception that PCOS cardiometabolic risks resolve after menopause.

## Data Sources
Data is programmatically fetched from the CDC servers via the `nhanesA` API. The analysis relies on the **NHANES 2013-2014 cycle** (`_H` suffix):
* `DEMO_H`: Demographics
* `RXQ_RX_H`: Prescription Medications 
* `TST_H`: Sex Steroid Hormones (Total Testosterone, SHBG, Estradiol)
* `BPX_H`: Blood Pressure Examination

## Clinical Conclusions & Therapeutic Implications
The findings of this cohort analysis demonstrate that women with historical PCOS and an elevated Free Androgen Index (FAI) represent a unique cardiovascular risk group, persisting well into post-menopause. 

Because their hypertension is heavily influenced by endocrine-driven pathways (RAAS up-regulation and direct androgenic vascular resistance), standard monotherapy with first-line agents like ACE inhibitors or Angiotensin II Receptor Blockers (ARBs) may not provide optimal control due to aldosterone escape. The pathophysiological evidence points toward the clinical advantage of **combination therapy involving Spironolactone**. By acting simultaneously as a mineralocorticoid receptor antagonist and a competitive anti-androgen, Spironolactone serves as a highly targeted adjunctive treatment—addressing the root hormonal imbalance while synergistically lowering cardiovascular risk alongside traditional therapies.

## Limitations & Future Research
While this project establishes a strong epidemiological correlation between high FAI and systemic hypertension, it is constrained by the cross-sectional nature of the NHANES dataset. 

To formally prove therapeutic resistance to first-line agents, future research must utilize longitudinal Electronic Health Record (EHR) datasets. Furthermore, to definitively measure the impact of hyperandrogenism on target organ damage, future causal inference models should integrate detailed structural biomarkers, specifically:
1. **Cardiac Remodeling:** Echocardiography data to calculate the Left Ventricular Mass Index (LVMI).
2. **Microvascular Damage:** Retinal fundus examinations to evaluate the severity of hypertensive angiopathy.

## Prerequisites & Installation
This pipeline is written in **R** and optimized for execution in a Jupyter Notebook / Google Colab environment.

### Required R Packages
To install the required dependencies, run:
```R
install.packages(c("dplyr", "tidyverse", "igraph", "nhanesA", "ggplot2"))
