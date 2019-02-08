# Persistence Model Forecast

## 1 ) Library

`from pandas import read_csv`

`from pandas import datetime`

`from sklearn.metrics import mean_squared_error`

`from math import sqrt`

`from matplotlib import pyplot`


## 2 ) Dataset

We import the CSV dataset "testDat-1.csv" with which the algorithm will use to create the prediction model. This file contains the data collected of the temperature between 1981 and 1991 per days.

## 3 ) Algorithm

### load dataset
def parser(x):
	return datetime.strptime(x, '%Y-%m-%d')
series = read_csv('testDat-1.csv', header=0, parse_dates=[0], index_col=0, squeeze=True, date_parser=parser)
### split data into train and test
X = series.values
train, test = X[0:-365], X[-365:]
### walk-forward validation
history = [x for x in train]
predictions = list()
for i in range(len(test)):
	### make prediction
	predictions.append(history[-1])
	### observation
	history.append(test[i])
### report performance
rmse = sqrt(mean_squared_error(test, predictions))
print('RMSE: %.3f' % rmse)
### line plot of observed vs predicted
pyplot.plot(test)
pyplot.plot(predictions)
pyplot.show()

print predictions
## 4 ) Results

We can have prediction on the next year.

RMSE: 2.582


![](https://zupimages.net/up/19/06/3ndk.png)

The axis of this curve are the temperature (y axis) with the day of the year (x axis).

Here the calculated data.
![](https://zupimages.net/up/19/06/up6q.png)


