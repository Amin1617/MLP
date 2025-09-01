MLP Using TensorFlow

This project has two parts: Weather Prediction and House Price Prediction. Both use neural networks (MLPs) to solve real-world problems.

1. Weather Prediction 

Goal: Predict daily average temperature using the day of the year as input.

Steps

Converted calendar dates into "day of the year" (e.g., Ordibehesht 2 → Day 33).

Calculated daily averages from 24 hourly temperature records.

Built and trained a neural network model.

Implemented custom functions:

evaluate: calculate loss.

predict: predict daily temperatures.

Tracked training loss over epochs.

Visualization

Table of daily averages and their corresponding day numbers:

<img src="weather_forcast/output.png" width="400">
Results

Training loss curve:

<img src="weather_forcast/loss.png" width="400">

Performance:

Network	Test Loss
MLP	0.74
2. House Price Prediction 

Goal: Predict house sale prices from multiple features.

Steps

Handled missing values, encoded categorical variables, and normalized numbers.

Split data into 80% training and 20% validation.

Trained a neural network model to predict prices.

Evaluated results on the validation set.

Saved the trained model as .h5.

Results

Training loss curve:

<img src="house_price/output.png" width="400">

Performance:

Network	Test Loss
MLP	577
How to Run

Install dependencies:

pip install -r requirements.txt


Run the notebooks:

jupyter notebook house_price.ipynb   # Predict house prices with MLP
jupyter notebook weather.ipynb       # Predict temperatures with MLP