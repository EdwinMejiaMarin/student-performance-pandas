# Student Performance: Exploratory Analysis with pandas

**English** | [Español](README.es.md)

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-EDA-150458?logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-Hypothesis%20Tests-8CAAE6?logo=scipy&logoColor=white)

![Average scores by test preparation course](images/03_curso_preparacion.png)

Exploratory analysis of **1,000 students' math, reading and writing scores** and the factors associated with them: test preparation course, lunch type, parental education, gender and group. The goal is to show a clear, reproducible pandas workflow — data quality checks, feature creation, group comparisons with effect sizes and statistical tests, and cautious, actionable conclusions.

---

## Business question & KPIs

**Question:** which student and programme factors are associated with lower exam performance, and where should support be targeted?

| KPI | Why it matters |
|---|---|
| Average score by subject | Overall performance level |
| % of students below 60 | Early-warning / remediation rate |
| Gap between groups | Size and practical relevance of disparities |
| Welch t-test + Cohen's d | Statistical significance and magnitude of gaps |

The data is **observational**: findings describe associations, not the causal effect of any programme.

---

## Results at a glance

| Factor | Finding |
|---|---|
| **Test preparation course** | Completed **72.7** vs none **65.0** (+7.6 points, moderate effect). Largest gain in writing (+9.9), smallest in math (+5.6). |
| **Lunch type** | Standard **70.8** vs free/reduced **62.2** (+8.6 points, largest gap, d = 0.63), concentrated in **math (+11.1)**. |
| **Parental education** | Averages rise from **63.1** (high school) to **73.6** (master's), but not strictly monotonic: "some high school" (65.1) is above "high school" (63.1). |
| **Gender** | Women score higher in reading (+7.1) and writing (+9.2); men score higher in math (+5.1). Overall average: women +3.7 (small effect, d = 0.26). |
| **Group** | Averages range from **63.0** (group A) to **72.8** (group E); group sizes 89–319. |
| **Combined risk** | Free/reduced lunch + no course = **58.9** average; standard lunch + completed course = **75.5**. Free lunch + course (67.8) is nearly equal to standard lunch + no course (68.3). |
| **Below 60** | **35.0%** without course vs **16.8%** with course; **43.7%** free/reduced lunch vs **20.2%** standard; **33.4%** men vs **23.9%** women. |
| **Top vs bottom 10%** | Top decile: 56.9% took the course, 87.3% standard lunch, 34.3% parents with bachelor's+. Bottom decile: 18.0%, 40.0%, 9.0%. |
| **Correlations** | Reading–writing **0.95**; math correlates 0.80–0.82 with both. |
| **Outliers** | 5–8 low-score outliers per subject, including one math score of 0; retained because they could not be confirmed as errors. |

All course, lunch and gender differences have **p < 0.001** (Welch's t-test) with **Cohen's d from 0.26 (gender) to 0.63 (lunch)**. Data quality: 1,000 rows × 8 columns, **no missing values or duplicate rows**.

---

## Recommendations

1. **Expand access to test preparation**, prioritising students on free/reduced lunch — they have both the lowest average and the largest gain potential. A pilot with randomised enrolment would confirm the causal effect.
2. **Target math support** for free/reduced-lunch students (largest subject gap, +11.1 points) and monitor reading/writing for students with lower preparation access.
3. **Use subject-level gaps, not labels:** women average higher in reading/writing and men in math, with small-to-moderate average gaps; offer subject-specific support without lowering expectations for any group.
4. **Track “% below 60” as an early-warning KPI** and combine lunch status + course participation to find the highest-risk students (58.9 average when both risk factors are present).
5. **Engage parents/families** where parental education is lower, while remembering that "some high school" outperformed "high school" — the relationship is not deterministic.

---

## Limitations & next steps

- **Observational, single snapshot:** 1,000 students, no attendance, teacher, school or family-income data; course participation may be self-selected, so associations are not causal effects.
- **Public Kaggle dataset** (“Student Performance in Exams”); results may not generalise to other schools or countries.
- **Outliers retained** and no adjustment for multiple comparisons; p-values are small partly because of the sample size, so effect sizes matter more.
- **Next steps:** multiple regression / ANOVA controlling for factors simultaneously, confidence intervals, a randomised prep-course pilot, and longitudinal tracking of the same students.

---

## Repository structure

```text
student-performance-pandas/
├── analisis_rendimiento_estudiantil.ipynb
├── StudentsPerformance.csv
├── requirements.txt
├── images/
│   ├── 01_distribucion_notas.png
│   ├── 02_categorias.png
│   ├── 03_curso_preparacion.png
│   ├── 04_almuerzo.png
│   ├── 05_educacion_padres.png
│   ├── 06_genero.png
│   ├── 07_grupos.png
│   ├── 08_almuerzo_y_curso.png
│   ├── 09_reprobacion.png
│   └── 10_correlacion.png
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook analisis_rendimiento_estudiantil.ipynb
```

Run the notebook from the repository root. It reads `StudentsPerformance.csv` from the root and saves charts to `images/`. Notebook content is in Spanish; this README summarises the findings in English.

| | |
|---|---|
| ![Lunch](images/04_almuerzo.png) | ![Below 60](images/09_reprobacion.png) |
| ![Lunch and course](images/08_almuerzo_y_curso.png) | ![Correlation](images/10_correlacion.png) |

## Stack

Python 3 · pandas · NumPy · matplotlib · seaborn · SciPy (Welch t-test, Cohen's d) · Jupyter Notebook / VS Code

## Author

**Edwin Mejía** — [@EdwinMejiaMarin](https://github.com/EdwinMejiaMarin) · [LinkedIn](https://www.linkedin.com/in/edwin-andres-mejia-marin-6a3646368/) · edwinandresmejiamarin@gmail.com
