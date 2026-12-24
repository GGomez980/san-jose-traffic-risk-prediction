# San Jose Traffic Risk Prediction

## Project Overview

An independent data analytics and data science project investigating historical traffic collision patterns in San Jose, California. The long-term objective is to develop a statistical and machine learning model capable of forecasting daily collision frequency.

## Project Status

In Progress — Initial Exploratory Data Analysis Completed

## Dataset

- Source: City of San Jose Open Data Portal — Crash Locations Last Five Years
- Study Period: January 2021 – December 2025
- Records: 24,648
- Original Variables: 63
- Selected Variables: 14

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub

## Methodology

- Data collection and initial exploration
- Missing value assessment and duplicate detection
- Variable selection and preprocessing
- Timestamp conversion and time zone validation
- Temporal aggregation and normalization
- Exploratory data visualization
- Multivariate analysis using heatmaps

## Key Findings

| Metric | Result |
|---|---|
| Average daily collisions | 13.50 |
| Highest-frequency weekday | Friday (14.65 per day) |
| Lowest-frequency weekday | Monday (12.32 per day) |
| Peak collision hour | 5–6 PM |
| Peak weekday-hour combination | Wednesday, 5–6 PM |
| Highest-frequency month | June (14.46 per day) |
| Lowest-frequency month | December (12.55 per day) |

## Project Notebook

[Exploratory Data Analysis](01_exploratory_data_analysis.ipynb)

## Reproducing the Analysis

Download the Crash Locations Last Five Years CSV from the City of San Jose Open Data Portal. Upload it to Google Colab under /content/ using the filename Crash_Locations_Last_Five_Years.csv, then run the notebook from top to bottom. The original analysis used a snapshot covering 2021–2025; newer downloads may contain different records.

## Limitations

- The dataset represents reported collisions rather than all traffic incidents.
- Traffic exposure data is not currently included.
- Some variables contain substantial missing information.
- Historical collision frequency does not establish individual driving risk or causation.
- Predictive performance has not yet been evaluated.

## Project Roadmap

- [x] Data collection and quality assessment
- [x] Data cleaning and preprocessing
- [x] Temporal exploratory data analysis
- [x] Data visualization
- [ ] SQL database development
- [ ] Geospatial collision analysis
- [ ] Weather and holiday data integration
- [ ] Statistical hypothesis testing
- [ ] Predictive modeling and evaluation
- [ ] Interactive forecasting dashboard

## Author

Gustavo Gomez Reyes

Independent portfolio project focused on applied mathematics, data analytics, and data science.
