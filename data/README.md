# HIV Trends Analysis and Predictive Modelling Using Data Science

**Team:** Data Sparks  
**Domain:** Healthcare and Public Health  
**Academic year:** 2026–2027  
**Dataset source:** UNAIDS

## Project overview
This project explores HIV incidence trends and applies regression models to investigate predictive modelling using data science.

## Google Colab notebook
[Open the project in Google Colab](https://colab.research.google.com/drive/1rHIHWxndiOTiNrokCDUJVeQcOckVp9Mr?usp=sharing)

To include the executable notebook in this repository, open it in Colab and choose **File → Download → Download .ipynb**. Then upload the downloaded `.ipynb` file into `notebooks/`.

## Methods
The reported workflow includes data collection, data understanding, preprocessing, exploratory data analysis, feature selection, model training, evaluation, and interpretation.

Models considered:
- Linear Regression
- Decision Tree Regression
- Random Forest Regression

## Results reported in the project report
| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 0.0283 | 0.0321 | -1.7861 |
| Decision Tree Regression | 0.0614 | 0.0643 | -10.1953 |
| Random Forest Regression | 0.0613 | 0.0643 | -10.1695 |

Linear Regression performed comparatively better among the three reported models. However, all reported R² values are negative, so the models should not be described as reliable predictors.

The report describes a global HIV incidence decrease from 0.473667 in 1990 to 0.154181 in 2025 (approximately 67.5%). For India, only two annual observations were available for the selected “All ages estimate” subgroup (2010 and 2025), which is insufficient for a reliable annual time-series model.

## Repository structure
- `data/` — place the dataset here if redistribution is permitted.
- `docs/` — project report and dataset-source notes.
- `notebooks/` — Google Colab/Jupyter notebook.
- `results/` — exported charts, tables, and evaluation outputs.
- `video/` — project demonstration video link or supporting files.

## Important
This ZIP is a starter repository package. It does **not** contain the raw UNAIDS dataset, the actual `.ipynb` notebook, generated result images, or a demo video. Add those actual project files before final submission. Do not upload private or restricted data. 

