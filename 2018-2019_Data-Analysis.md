# Machine learning

A machine learning algorithm is used to make a prediction. There are 2 types of machine learning, supervised and non-supervised algorithm.
Non-supervised machine learning uses labeled input data to make a classification of these ones.
Supervised machine learning uses labeled input data to learn and create a prediction model.

In our case, we see that supervised machine learning is adapted. Indeed, we have labeled input data. There are different types of supervised machine learning, one of them is the random forest.

# Random forest
The random forest method uses all the labeled data available to make a prediction of one of these labeled data. For example, in our project, this method uses old data of the "humidity, pressure, luminosity, temperature" to make a prediction on the future temperature. 

The advantage of this method is that it is very stable. If the data changes or if it is needed to add more data, the random forest is easily adaptable.
The disadvantage of this one is that it requires a lot of different data to make a good prediction.

Let's separate this subject into 6 parts:

## 1) Library

We import the needed library
`import pandas as pd  `

`import numpy as np `  

2) Dataset

We import the CSV dataset "weather.csv" with which the algorithm will use to create the prediction model.


We use Python's Scikit-Learn library because it is the one with the most module for machine learning. Thus it contains the random forest for regression.
