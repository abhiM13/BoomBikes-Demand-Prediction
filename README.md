# BoomBikes Demand Prediction — Multiple Linear Regression

> A multiple linear regression model to predict daily shared bike demand for BoomBikes, a US bike-sharing provider, based on meteorological and seasonal factors.

## Table of Contents
* [General Info](#general-information)
* [Technologies Used](#technologies-used)
* [Conclusions](#conclusions)
* [Acknowledgements](#acknowledgements)
* [Contact](#contact)

## General Information

### Background
BoomBikes is a US-based bike-sharing provider that suffered significant revenue losses during the COVID-19 pandemic. As the economy recovers, the company aims to understand the key factors driving bike-sharing demand so it can prepare its business strategy to meet customer needs and stand out from competitors.

### Business Problem
The goal is to model daily bike-sharing demand (`cnt` — total rentals) using various meteorological and calendar features. This allows BoomBikes management to:
- Identify which variables significantly predict bike demand
- Understand how much each factor influences demand
- Make data-driven decisions on fleet management, marketing, and pricing

### Dataset
- **Source:** `day.csv` — Daily bike-sharing records from the American market (2018–2019)
- **Records:** 730 rows (one per day)
- **Target variable:** `cnt` — total number of bike rentals (casual + registered)
- **Features include:** season, year, month, holiday, weekday, working day, weather situation, temperature, humidity, and wind speed

## Conclusions

1. **Temperature is the strongest predictor of bike demand.** Warmer days drive significantly more rentals. BoomBikes should plan for higher supply during warm months.

2. **Year-over-year demand is growing.** The `yr` variable has a strong positive coefficient, confirming that bike-sharing adoption is increasing annually. Fleet expansion is a sound investment.

3. **Weather situation critically impacts demand.** Light rain/snow (`weathersit_light_rain`) has a strong negative effect on rentals — BoomBikes can optimize maintenance scheduling on bad-weather days.

4. **Season matters significantly.** Fall shows the highest demand; spring shows the lowest. Summer and winter fall in between. Seasonal promotions and pricing strategies can leverage this pattern.

## Technologies Used

- Python - 3.10
- pandas - 1.5.3
- numpy - 1.23.5
- matplotlib - 3.6.3
- seaborn - 0.12.2
- scikit-learn - 1.2.1
- statsmodels - 0.13.5

## Acknowledgements

- Dataset provided by Fanaee-T, Hadi, and Gama, Joao — *"Event labeling combining ensemble detectors and background knowledge"*, Progress in Artificial Intelligence (2013), Springer Berlin Heidelberg.
- This project was completed as part of the UpGrad ML & AI program curriculum.
- Reference: [Bike Sharing Dataset — UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/bike+sharing+dataset)

## Contact

Created by [avmsan1803@gmail.com] — feel free to contact me!
