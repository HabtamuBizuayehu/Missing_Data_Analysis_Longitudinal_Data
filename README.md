# 🧩 Missing Data Analysis in Longitudinal Data (R)

[![R](https://img.shields.io/badge/Made%20with-R-276DC3.svg)](https://www.r-project.org/)
[![Quarto](https://img.shields.io/badge/Docs-Quarto-4B8BBE.svg)](https://quarto.org/)
[![MICE](https://img.shields.io/badge/Package-mice-6aa84f.svg)](https://cran.r-project.org/package=mice)

Practical diagnostics and imputation strategies for **longitudinal health datasets**:
identify **MCAR / MAR / MNAR**, run **multiple imputation (MICE)**, compare with
simpler approaches (mean imputation, **LOCF/NOCB**), and report results
transparently with reproducible R/Quarto code.

**Author:** [Habtamu Bizuayehu](https://habtamubizuayehu.com/) ·
[ORCID](https://orcid.org/0000-0002-1360-4909)

---

## 🔗 Quick links

- 📄 **Slides (PDF):**  
  [`Missing Data management and Analysis.pdf`](Missing%20Data%20management%20and%20Analysis.pdf)

- 🌐 **Web guide (GitHub Pages):**  
  `https://HabtamuBizuayehu.github.io/Missing_Data_Analysis_Longitudinal_Data/`  
  *(If not enabled yet, see “Publish as a website” below.)*

- **Quarto source:** [`index_Longitidinal_data.qmd`](index_Longitidinal_data.qmd)  
- **Figure:** [`figure.png`](figure.png)

---

## 📌 Overview

This project demonstrates a workflow for handling missing data in **longitudinal** analyses:

- Diagnose missingness patterns and mechanisms (**MCAR/MAR/MNAR**)  
- Choose a strategy aligned to the mechanism and analysis goal  
- Implement **MICE** with sensible predictors/iterations  
- Compare against naive approaches (mean, **LOCF/NOCB**) for **sensitivity**  
- Report pooled estimates and diagnostics transparently

---

## 📂 Repository structure

