# Who Gets Approved? Drivers and Variation of Mortgage Application Outcomes in the United States, 2024

Final project – **Big Data Analysis**, Faculty of Data Science & AI, National Economics University (NEU)
Lecturer: Huan Vu · **Group 13**

| Member | Student ID | Role |
|---|---|---|
| Đàm Đức Kiên | 11230979 | Leader |
| Nguyễn Thị Thanh Tâm | 11231009 | Member |
| Đặng An | 11230923 | Member |

## Project summary

We analyse the **HMDA 2024 One-Year National Loan/Application Register** (4.32 GB CSV, 12,259,199 rows × 99 columns) with **PySpark** and an independent **Pandas** implementation, and compare the two engines on correctness and performance.

Sub-questions:

1. **SQ1** – How do denial rates differ by loan type and loan purpose? (Simpson's paradox and direct standardisation)
2. **SQ2** – How are affordability and leverage (DTI, CLTV, loan-to-income) associated with denial?
3. **SQ3** – How do denial rates vary across states and low/moderate-income tracts after adjusting for mix (observed/expected ratios)?

All results are **associations, not causal effects**: HMDA does not contain credit scores, assets or employment history.

## Repository structure

```
g13-hmda-2024/
├── README.md
├── notebooks/G13_HMDA2024_final.ipynb   # full pipeline, sections A–L, with outputs
├── report/                              # final report (PDF, DOCX, LaTeX source)
├── slides/                              # presentation deck and speaker script
├── figures/                             # Figures 1–8 used in the report
└── proposal/                            # project proposal
```

## Data

The raw data is **not** stored in this repository (file size limits). Download the 2024 one-year national LAR (CSV) from FFIEC:
https://ffiec.cfpb.gov/data-publication/one-year-national-loan-level-dataset/2024

## How to run

1. Open `notebooks/G13_HMDA2024_final.ipynb` in Google Colab.
2. Download the 2024 national LAR CSV and set the data path in section A.
3. Run the sections in order:

| Section | Content | Report |
|---|---|---|
| A | Environment (PySpark 4.0, local[*]) and shared definitions | – |
| B | Data understanding and data quality | §2 |
| C | Cleaning, feature engineering, Parquet storage | §3 |
| D | Independent Pandas implementation (chunked read) | §5 |
| E | Correctness comparison Pandas vs Spark | §7 |
| F | Descriptive analysis, SQ1 and SQ2 | §4.2–4.4 |
| G | SQ3: states, LMI tracts, O/E ratios | §4.5 |
| H | Statistical tests and effect sizes | §4.6 |
| I | Performance benchmark (warm-up + median of 5 runs) | §8 |
| J | Optional predictive model (Spark MLlib) | §9 |
| K | Report figures 1–8 | Figures |
| L | Export results | – |

## Key results

- Overall, conventional loans are denied more than FHA (26.1% vs 21.9%), but on a common purpose mix FHA is denied more (28.8% vs 24.8%): **Simpson's paradox**.
- DTI has the strongest association with denial (Cramér's V = 0.478); denial jumps above a DTI of 50%.
- On a single machine, Pandas was faster than Spark at every data volume tested (25/50/100%); Spark's fixed overheads dominate when data fits in memory.
- Predictive extension: test ROC-AUC 0.838, PR-AUC 0.714.
