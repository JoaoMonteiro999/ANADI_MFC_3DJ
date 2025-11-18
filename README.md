# Air Pollution Health Impact Analysis

This repository packages the coursework notebooks that investigate how different air pollutants relate to premature deaths and disease outcomes across European regions. The original dataset (`AIRPOL_data.csv`) aggregates indicators such as affected population, populated area, pollution averages, and premature death counts for several pollutants (NO2, PM2.5, O3) and health outcomes (Asthma, COPD, Diabetes, Lung Cancer, and more).

## Repository Contents

| File | Description |
| --- | --- |
| `4.1.ipynb` | Exploratory Data Analysis: loading/cleaning the CSV, descriptive statistics, top countries, pollutant comparisons, and preprocessing routines. |
| `4.2.ipynb` | Advanced feature engineering and visual analytics (clustering, correlation heatmaps, pollutant-outcome splits). |
| `4.3.ipynb` | Predictive modelling notebook (train/test split, baseline regressors/classifiers, model interpretation). |
| `AIRPOL_data.csv` | Raw dataset sourced from the AIRPOL indicators spreadsheet (semicolon-separated, European countries + NUTS codes). |
| `Apresentação.pptx` | Slide deck summarising insights and visualisations. |
| `Enunciado.pdf` | Original assignment brief. |
| `artigo cientifico.docx` | Draft scientific article derived from the analyses. |

> **Note:** The binary documents (`.pptx`, `.pdf`, `.docx`) are included for completeness but are not required to execute the notebooks.

## Getting Started

1. **Create and activate a virtual environment**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
3. **Start Jupyter and explore**
   ```bash
   jupyter notebook
   ```
   Open each notebook in numerical order (`4.1.ipynb` -> `4.3.ipynb`) to follow the workflow from exploratory analysis to modelling.

## Data Notes

- The CSV uses semicolons and decimal commas. Each notebook normalises the numeric fields by removing empty columns and converting `,` to `.` before casting to floats.
- Rows labelled `All Countries` represent aggregated totals and are filtered out for country-level comparisons.
- The `Value` column represents premature deaths tied to each pollutant/outcome combination.

## Reproducing the Results

- `4.1.ipynb` can be run end-to-end to regenerate the cleaned dataset and summary plots.
- `4.2.ipynb` assumes the cleaned dataframe from `4.1.ipynb` is available in-memory; if running separately, re-run the preprocessing cells at the top.
- `4.3.ipynb` uses standard scikit-learn models (train/test split, scaling, baseline regressors). Ensure `scikit-learn` is installed.

## Contributing / Forking

This repo is intended as an academic showcase. Feel free to fork it publicly, propose improvements (issue + PR), or adapt the notebooks for different pollutants/regions. When sharing derivative work, please retain the license notice below.

## License

Distributed under the MIT License. See `LICENSE` for details.
