# Linear Regression

![](https://zupimages.net/up/19/06/g6nl.png)

Linear regression is a case of the general concept of regression analysis, is a statistical technique used to explain an observed dependent variable by one or more independent variables. 

We denote Y the real random variable to be explained (endogenous variable, dependent or response) and X the explanatory variable or fixed effect (exogenous). The model is equivalent to supposing that, on average, E(Y) is an affine function of X. The model's writing implicitly assumes a prior notion of causality in the sense that Y depends on X because the model is not symmetric.

![](https://zupimages.net/up/19/06/nks3.png)

## 1) Library

We have to import the needed library

`import pandas as pd  `

`import numpy as np `  

## 2) Reading data

`data = pd.read_csv('dataset2.csv')`

`print(data.shape)`

`data.head()`

## 3) collecting Data

`X = data['Date'].values`

`Y = data['Temperature'].values`

## 4) Determine the coefficients of the regression line b0 and b1

First, we have to compute the arithmetic mean along the specified axis and returns the average of the elements of the array. 

`mean_x = np.mean(X)`

`mean_y = np.mean(Y)`

After, we should calculate the number of the value in the DataBase

`m = len(X)`

And using the forumla, We calculate b1 and b0 which are the slope of the ligne and the data at the origin

`numer = 0`

`denom = 0`

`for i in range(m):`

    `numer += (X[i] - mean_x) * (Y[i] - mean_y)`

    `denom += (X[i] - mean_x) ** 2`

`b1 = numer / denom`

`b0 = mean_y - (b1 * mean_x)`


therefore, if we have determined the coefficients of the line, we can estimate the value of the temperature in hours and/or days to come.