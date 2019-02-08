# 1. General introduction

ARIMA stands for Auto-Regressive Integrated Moving Average. The algorithm used in the project is a more advanced version, SARIMAX (Seasonal Auto-Regressive Integrated Moving Average with eXogenous regressors).

## Regression. 
Regression is a set of statistic tools used to analyse the relation between variables.
The best known model is the linear regression. Other models exist:
Multiple linear regression
Polynomial regression
Logistical regression
...  

## ARMA model (Auto-Regressive Moving Average). 
An auto-regressive model is a regression model which predicts upcoming values based upon previous values. The most basic explanation would be to say that it would be warm tomorrow because it has been warn all week. The moving average part means that the regression error can be modeled as a linear combination of errors.

## ARIMA model. 
The I stands for Integrated. This term includes differences between previous values into the regression. This means that tomorrow is likely to be the same temperature as today because the past week hasn’t varied too much.

## SARIMAX model. 
The S stands for Seasonal, it helps to model recurring patterns. The seasonal parameters can model daily, weekly, monthly or yearly patterns. The X stands for eXogenous, this means that the model allows for external variables to be added to the model (the model in this tutorial doesn’t add any exogenous variables).
A SARIMAX model takes the form of three seasonal coefficients (p, d, q) and an integer m. m is the number of seasonal periods before the pattern repeats (if you’re working with monthly data, m will be 12).

# 2. Libraries
We import the following libraries.
    `import warnings

    import itertools

    import pandas as pd

    import statsmodels.api as sm`
# 3. Dataset
We import the CSV dataset with which the algorithm will use to create the prediction model.

![](https://zupimages.net/up/19/06/5kxg.png)

`df = pd.read_csv(data)`

# 4. Data analysis.
A data frame is created with the data from the .csv file:

`y = pd.Series(data=df['valeur'].values, index=df['Date'])`

 Then all seasonal parameter combinations are created:

   `
    # Define the p, d and q parameters to take any value between 0 and 3
    p = d = q = range(0, 3)

    # Generate all different combinations of p, d and q triplets
    pdq = list(itertools.product(p, d, q))

    # Generate all different combinations of seasonal p, d and q triplets
    seasonal_pdq = [(x[0], x[1], x[2], 365) for x in list(itertools.product(p, d, q))]`