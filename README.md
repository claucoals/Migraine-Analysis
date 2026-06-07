# 🏥 Migraine Treatment Efficacy: A Survival Analysis

--------

## 📝 Short introduction on the project
Hi, I'm Claudia! This medical data analysis project focuses on evaluating the efficacy of a treatment based on CGRP monoclonal antibodies over a 36-month period. The overall goal was to analyze a real-world clinical dataset of 179 patients suffering from severe migraines (often refractory to other therapies).

The project was divided into four main parts, done in a team with my classmates. **I was entirely in charge of Task 0 (Descriptive Analysis & Data Quality) and Task 1 (Missing Data Assessment & Imputation), and I collaborated on Task 4: Survival Analysis.** I explored the clinical dataset, screened for confounding factors, assessed and imputed missing data, and then helped translate those cleaned trajectories into the time-to-event framework used to model when patients reached at least a 50% reduction in Monthly Migraine Days (MMDs).

--------

## 🛠️ Technologies/tools used
* **Python 3** - The main language for the analysis.
* **Jupyter Notebook** - To write the code and display graphs interactively.
* **Pandas & NumPy** - For handling and cleaning the clinical dataset.
* **Missingno & Scikit-learn (MICE/IterativeImputer)** - To visualize and impute missing data.
* **SciPy / Statsmodels** - For confounder screening (Kruskal-Wallis, Chi-Square, FDR correction).
* **Matplotlib & Seaborn** - To plot distributions, longitudinal trends, and Kaplan-Meier curves.
* **Lifelines** - Used in the Survival Analysis (Task 4) I collaborated on.

--------

## ✨ Features
* **Data Quality & Outlier Detection (Task 0):** I screened 179 patient records for anomalies, catching biologically implausible values (e.g., ages of 3 and 123 years) and characterizing the cohort's demographics, diagnoses, and comorbidity profile.
* **Confounder Analysis (Task 0):** I ran a systematic screening of 17 baseline characteristics against treatment assignment, combining statistical tests (Kruskal-Wallis, Chi-Square), effect sizes, power analysis, and FDR correction to flag imbalances that needed to be controlled for downstream.
* **Missing Data Assessment & Imputation (Task 1):** I compared imputation strategies for both static data (MICE vs. mean/median, RMSE 10.3 vs 11.3) and longitudinal MMD trajectories (Linear Interpolation vs. LOCF), recovering over 1,600 data points while preserving biological relationships between variables.
* **Sensitivity Analysis (Task 1):** I stress-tested the main efficacy results against a "worst-case" imputed scenario to confirm that the observed treatment benefit was robust and not an artifact of missing data/dropouts.
* **Survival Analysis Collaboration (Task 4):** I contributed to framing therapeutic success as a time-to-event problem and to the competing-risk perspective (treatment discontinuation vs. recovery) built on top of the cleaned, imputed dataset from Tasks 0/1.

--------

## 🚀 Process
For my part (Tasks 0 and 1), I started by loading and cleaning the baseline and longitudinal datasets, fixing column-name typos and standardizing patient IDs so the two could be merged reliably. I then explored the cohort's demographics, diagnoses, and comorbidities, and screened for confounding factors that could bias the treatment comparison.
From there I focused on missing data: mapping out the missingness patterns, comparing imputation methods for both static (MICE) and longitudinal (Linear Interpolation) variables, and validating that the treatment's effect held up even under a conservative, worst-case sensitivity analysis. This cleaned and imputed dataset became the foundation that the rest of the team — including the Survival Analysis in Task 4, where I collaborated — built on.

--------

## 🧠 What I learned
This task taught me how much groundwork goes into making a clinical dataset analysis-ready before any modeling can happen. I learned to systematically detect data quality issues (like impossible ages) and to reason about *why* data is missing, not just *that* it's missing — which imputation method to trust depends heavily on whether the data is static or longitudinal.

I also learned to think critically about confounding before jumping to conclusions: an apparent treatment effect can be misleading if the groups weren't balanced to begin with. Finally, working through the sensitivity analysis showed me how to build trust in a result by deliberately trying to break it under the most pessimistic, plausible assumptions.

--------

## ▶️ How to run the project

1. **Clone the repository:**
   Open your terminal and run:
   ```bash
   git clone https://github.com/claucoals/Migraine-Analysis.git
   cd Migraine-Analysis

2. Make sure to download the attached datasets (baseline and longitudinal) and place them in the main project folder. The notebook needs both files to load the data correctly.
3. Open the Notebook:
Launch Jupyter to view the whole project (or GooggleColab):

   ```bash
   jupyter notebook Migraine_Analysis.ipynb
---------

Read the attached Medical application.pdf file to get all the context on the patients and discover the detailed conclusions drawn.
