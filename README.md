# stackoverflow-developer-survey-analysis

#  Stack Overflow Developer Survey — Exploratory Data Analysis (Python)

##  Project Overview & Business Context
This project focuses on executing a comprehensive Exploratory Data Analysis (EDA) on the global Stack Overflow Developer Survey dataset (`df_public`). The analysis aims to uncover macroeconomic trends in the technology sector, dissect global developer demographics, map the evolution of programming ecosystems, and evaluate compensation benchmarks across various dimensions (experience, roles, and geography).

This pipeline simulates the workflow of a Data Analyst investigating market trends to support strategic HR decision-making, recruitment targeting, and tech-stack adoption policies.

---

##  Tech Stack & Analytical Focus
* **Python 3** — Main environment.
* **Pandas** — Advanced data wrangling: filtering multi-input categorical fields, high-cardinality aggregation, slicing survey response cohorts, and statistical summaries.
* **NumPy** — Vectorized data transformations and missing value handling.
* **Matplotlib & Seaborn** — Distribution charts, salary density plots, and technology frequency matrices.

---

##  Core Data Operations & Methodology

### Data Cleaning & Feature Engineering
* **Missing Value Management:** Audited survey response completeness, systematically handling non-responses (`NaN`) in critical vectors such as compensation and country profile.
* **String Parsing & Expansion:** Handled high-cardinality multi-select survey questions (e.g., *LanguageHaveWorkedWith*) by splitting joined strings into distinct arrays to accurately count individual technology frequencies.
* **Outlier Filtering:** Applied statistical trimming techniques to eliminate extreme salary anomalies and unrealistic response data, preserving structural data integrity.

### Strategic Analytical Areas
1. **Demographic Profiling:** Segmentation of the global developer community by country, education, age cohorts, and professional coding experience.
2. **Compensation Architecture:** Cross-analyzing annual compensation values against developer roles, remote work types, and tenure to identify true market benchmarks.
3. **Technology Ecosystem Mapping:** Identifying the most popular programming languages, frameworks, and databases, alongside mapping the highest-paying niche technologies.

---

##  Repository Contents
* `Stack_Overflow_Survey_Analysis.ipynb` — Full Jupyter Notebook containing the executable Pandas data processing pipeline, statistical documentation, and analytical visualizations.
* `README.md` — Project roadmap and high-level brief.

---
*For a full overview of my analytic workflow, interactive reporting dashboards, and case studies, check out my **[Notion Portfolio](https://potent-quotation-9f2.notion.site/37873967d031800abd39c35bda1bdd0d?v=37873967d031802c8215000c98a0e61b&source=copy_link)**.*
