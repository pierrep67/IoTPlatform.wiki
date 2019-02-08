# Machine learning

A machine learning algorithm is used to make a prediction. There are 2 types of machine learning, supervised and non-supervised algorithm.
Non-supervised machine learning uses labeled input data to make a classification of these ones.
Supervised machine learning uses labeled input data to learn and create a prediction model.

In our case, we see that supervised machine learning is adapted. Indeed, we have labeled input data. There are different types of supervised machine learning, one of them is the random forest.


# Random forest

![](https://cdn-images-1.medium.com/max/592/1*i0o8mjFfCn-uD79-F1Cqkw.png)

The random forest method uses all the labeled data available to make a prediction of one of these labeled data. For example, in our project, this method uses old data of the "humidity, pressure, luminosity, temperature" to make a prediction on the future temperature. 

The advantage of this method is that it is very stable. If the data changes or if it is needed to add more data, the random forest is easily adaptable.
The disadvantage of this one is that it requires a lot of different data to make a good prediction.

Let's separate this subject into 6 parts:


## 1) Library

We import the needed library


`import pandas as pd  `

`import numpy as np `  


## 2) Dataset

We import the CSV dataset "weather.csv" with which the algorithm will use to create the prediction model. This file contains the data collected of the 


![](https://zupimages.net/up/19/06/skuq.png)


`dataset = pd.read_csv('weather.csv')`


We notices that the 2 last columns are identical. The algorithme require to have 2 identical columns to make the prediction of this one.

If you want to visualize the dataset, you can exexcute the follow code line:


`dataset.head() ` 



## 3) Spliting dataset

To created our model, we use 80% of the dataset to train the algorithme to train the prediction model and 20% of the dataset is used to test the model.
First we have to separate the label named and its data:


`X = dataset.iloc[:, 0:4].values  `

`y = dataset.iloc[:, 4].values`


We use Python's Scikit-Learn library because it is the one with the most module for machine learning. Thus it contains the random forest for regression.

Let's use this library to split the dataset into 80% and 20% :


`from sklearn.model_selection import train_test_split`

`X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=0) `


## 4) Scaling

We scale the dataset to make sure every data is on the same scale:


`from sklearn.preprocessing import StandardScaler`

`sc = StandardScaler()  `

`X_train = sc.fit_transform(X_train)  `

`X_test = sc.transform(X_test) `


## 5) Train the algorithm


`from sklearn.ensemble import RandomForestRegressor`

`regressor = RandomForestRegressor(n_estimators=10, random_state=0)  `

`regressor.fit(X_train, y_train) `

`y_pred = regressor.predict(X_test) `

`solution = 0`

`for i in range (0,len(y_pred)):`

`solution = solution + y_pred[i]`

`solution = solution / 10`

`print("The decision tree prediction gives us an average of")`

`print(solution)`



To train our algorithm with 80% of the dataset, we use the "RandomForestRegressor" of the sklearn.ensemble library to solve the regression problem via random forest. We notice then-estimator. This one is very important because it configures the number of trees to create, thus the number of the cases which leads to the temperature. The more estimators, the better.


## 6) Algorithm performance

It is good to have a prediction. But as we said, the algorithm learns from dataset to make a prediction. But if the dataset is not well prepared, the prediction can be not very reliable.
Thus it is important to evaluate the algorithm.

Use the following code which uses the rmse (root mean square) method to evaluate your algorithm. Rmse calculates the gap between the expected prediction and the prediction result.


`from sklearn import metrics`

`print('Mean Absolute Error:', metrics.mean_absolute_error(y_test, y_pred))  `

`print('Mean Squared Error:', metrics.mean_squared_error(y_test, y_pred))  `

`print('Root Mean Squared Error:', np.sqrt(metrics.mean_squared_error(y_test, y_pred))) `


As we said earlier the more the n_estimator, the more trees it creates and the more the prediction is good.
Let's see the quality of prediction with 1 tree and 100 trees.


![](https://zupimages.net/up/19/06/cwqg.png)




![](https://zupimages.net/up/19/06/7ymx.png)


We can see that with 100 trees, we have a less prediction error than with 1 tree.

# Arima


# Neuronal Prediction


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

