# Student Dropout Risk Analysis

This individual course project analyzes 100,000 university student records. The `dropout` column records whether a student dropped out (`1`) or did not (`0`). The notebook reports dropout rates as the fraction of students with `dropout = 1` in each group.

## What the notebook covers

- Identify at-risk online students and compare their dropout rates across course types.
- Calculate pass rates and GPA trends, check that passed and failed units add up to enrolled units, and identify the ten largest GPA drops.
- Group students by weekly work hours and summarize dropout rates by the assignment's risk score.
- Clean the GDP per capita data, keep the latest observation per country, and join it to the student records to calculate dropout rates by continent. The continent is based on the student's recorded nationality.

## Run the notebook

1. Download the [student dataset](https://is.gd/zKCukj). If you downloaded the compressed file, extract `student_dropout_risk_2026.csv` into the same folder as [Project.ipynb](Project.ipynb).
2. In your Python environment, install the notebook dependencies with `python -m pip install pandas numpy notebook`.
3. Start Jupyter with `jupyter notebook`. Open `Project.ipynb` and run the cells in order. The GDP step requires internet access.

The final export cell writes `student_dropout_with_gdp.csv`, which contains the student records, the derived columns, and the joined GDP data. The continent-level summary is displayed in the notebook.

## Data sources

- [Student dropout risk dataset](https://is.gd/zKCukj), supplied with the course assignment.
- [GDP per capita](https://ourworldindata.org/grapher/gdp-per-capita-worldbank), published by Our World in Data using data from Eurostat, OECD, IMF, and the World Bank.
