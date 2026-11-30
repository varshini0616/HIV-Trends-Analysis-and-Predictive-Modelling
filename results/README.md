# HIV Trends Analysis and Predictive Modelling Using Data Science

**Team:** Data Sparks  
**Project domain:** Healthcare and Public Health  
**Academic year:** 2026–2027  
**Dataset source:** UNAIDS

## 1. Project overview

This project analyses historical HIV-related estimates from UNAIDS to examine global and India-specific HIV incidence patterns. It uses Python-based data preparation, exploratory analysis, visualisation and machine-learning experiments to investigate whether historical global HIV incidence observations can support estimation.

The analysis separates records for **All countries** and **India**, retains the source measurement units and population subgroups, and focuses on the overall **All ages estimate** when reporting the incidence values below.

## 2. Team

| No. | Team member |
|---:|---|
| 1 | Gade Vaishnavi |
| 2 | G. Varshini |
| 3 | Kacham Rohan |
| 4 | Pabba Aashrai |

## 3. Repository contents

```text
HIV-Trends-Analysis-and-Predictive-Modelling/
├── README.md
├── requirements.txt
├── .gitignore
├── docs/
│   ├── Final_Project_Report.pdf
│   └── DATASET_SOURCE.md
├── notebooks/
│   └── NOTEBOOK_LINK.txt
├── data/
│   └── README.md
├── results/
│   └── README.md
└── video/
    └── PROJECT_DEMO_VIDEO_LINK.txt
```

The PDF report is included in `docs/`. The notebook, raw dataset, exported result images and demonstration video were not present as separate uploaded files when this package was prepared. Add the actual files when available; do not rename a placeholder as if it were a real result.

## 4. Dataset

The report identifies the **UNAIDS Global HIV Estimates Dataset (2026)** as the primary source. It describes 14 variables, including indicator, unit, subgroup, area, area level, time period, source and data value.

- Dataset publisher: UNAIDS
- Official website: https://www.unaids.org/
- Dataset download/page: **[ADD THE EXACT UNAIDS DATASET PAGE OR DOWNLOAD URL USED]**

See [`docs/DATASET_SOURCE.md`](docs/DATASET_SOURCE.md) for source and attribution notes. Do not upload a copy of the dataset unless its terms permit redistribution. If it cannot be redistributed, provide the official download link and instructions instead.

## 5. Methodology

The workflow described in the report is:

1. Data collection from UNAIDS.
2. Data understanding and inspection of indicators, geography, subgroups and years.
3. Data preprocessing, including missing-value and duplicate checks and data-type review.
4. Extraction of separate `All countries` and `India` records.
5. Exploratory analysis and visualisation of HIV-related indicators.
6. Modelling global HIV incidence with three regression algorithms.
7. Evaluation using MAE, RMSE and R².
8. Interpretation of findings and limitations.

### Models evaluated

- Linear Regression
- Decision Tree Regression
- Random Forest Regression

The report describes the machine-learning experiments as using global HIV incidence observations from 1990–2025. It does not provide separate model scores for an independently trained India prediction model.

## 6. Reported trend findings

All incidence rates below are reported **per 1,000 population** and refer to the overall “All ages estimate” subgroup.

| Analysis | First reported value | Later reported value | Reported change |
|---|---:|---:|---:|
| Global HIV incidence, 1990–2025 | 0.473667 (1990) | 0.154181 (2025) | Approx. 67.5% decrease |
| India HIV incidence, 2010–2025 | 0.10743 (2010) | 0.04331 (2025) | Approx. 59.7% decrease |
| Global comparison, 2010–2025 | 0.311138 (2010) | 0.154181 (2025) | Approx. 50.4% decrease |

**Interpretation and caveat:** The report states that the global dataset contains 36 consecutive annual observations from 1990 to 2025. For India, 54 non-missing incidence records covered different age groups, sex categories and estimate types; after selecting the overall “All ages estimate”, only two observations remained (2010 and 2025). Therefore, the India values are a two-year comparison, not a continuous annual series, and are insufficient for a reliable India-specific time-series prediction.

## 7. Model evaluation results

The following values are transcribed from the report's experimental-results table (pages 10–11).

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 0.0283 | 0.0321 | -1.7861 |
| Decision Tree | 0.0614 | 0.0643 | -10.1953 |
| Random Forest | 0.0613 | 0.0643 | -10.1695 |

Linear Regression had the lowest MAE and RMSE and the highest R² among these three tested models. However, **all three R² values are negative**, so none of the tested models provided reliable predictive performance on the test data. “Best among the tested models” should not be presented as “a reliable model”.

The report does not provide numerical results for a separate baseline model; do not add baseline scores unless they are computed and documented from the project notebook.

## 8. Limitations noted in the report

- India has only two overall annual observations for the selected incidence indicator.
- Some dataset values are missing.
- The available India observations are insufficient for reliable India-specific prediction.
- All three evaluated machine-learning models show poor predictive performance.
- The analysis is limited to the indicators and observations available in the UNAIDS dataset.

## 9. Running the project

The report identifies Google Colab and Python as the implementation environment. The notebook link supplied in the report is:

[Open the Google Colab notebook](https://colab.research.google.com/drive/1rHIHWxndiOTiNrokCDUJVeQcOckVp9Mr?usp=sharing)

Before submission, verify that this link opens for people outside the team and that the notebook contains the code and outputs being demonstrated. The exported `.ipynb` notebook should also be added to `notebooks/` when available.

Suggested local setup, once the notebook or source code is added:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

The requirements file lists the Python libraries identified in the project workflow. Exact package versions were not specified in the report.

## 10. Project demonstration video

**Video link:** [ADD THE PUBLIC OR UNLISTED VIDEO URL HERE]

The video is mandatory for the project submission. It should explain the problem statement, dataset, methodology, implementation, results and key findings, and demonstrate the working notebook/system. The video URL must be accessible to the evaluators and should also be submitted as a direct link.

See [`video/PROJECT_DEMO_VIDEO_LINK.txt`](video/PROJECT_DEMO_VIDEO_LINK.txt).

## 11. Project report

The submitted report is available at [`docs/Final_Project_Report.pdf`](docs/Final_Project_Report.pdf).

## 12. References

1. UNAIDS. (2026). *Global HIV Estimates Dataset*. UNAIDS.
2. UNAIDS. *Global HIV and AIDS Statistics*. https://www.unaids.org/
3. Scikit-learn documentation. https://scikit-learn.org/
4. Pandas documentation. https://pandas.pydata.org/
5. Matplotlib documentation. https://matplotlib.org/

---

## Before publishing

- Replace every `[ADD ...]` placeholder with the correct source or video URL.
- Add the actual exported notebook (`.ipynb`) if available.
- Add only genuine output images/files generated by the project.
- Check that the Colab notebook and video are accessible to evaluators.
- Keep the repository visibility set to **Public**, as required by the submission instructions.
