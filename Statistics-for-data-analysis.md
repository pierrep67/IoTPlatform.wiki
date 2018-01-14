# Introduction

In this part, we will focus on the forecast of time based data. There are two possibilities to forecast this type series. The first one is to search a function which is function of time. The second possibility is to use only old value to predict new one based on the variation of data.


# Linear Regression Algorithm
## Technical background    
   
The linear regression try to find coefficient a and b of the equation y=aX+b .     

## Tutorial   

This algorithm is able to predict the average of the temperature.

### Data Input    

The dataset has to be put in a CSV file with as first column a incremented key and as second column the temperature. 

### Functions   

* RegLin(String dataset, Integer trainingSetLength, Integer testSetLength):   
It shows a chart with the linear equation found and shows the coefficient "a" of the linear equation: y = ax+b. The length of the training dataset and the length of the test dataset can be define by changing the value of trainingSetLength and testSetLength 

### How to use it?     
   
1. Format the CSV with this format:   
![](https://img4.hostingpics.net/pics/299488CSVFormat2.png)     
      
2. Insert the relative link of the CSV file as parameter of RegLin function:     
![](https://img4.hostingpics.net/pics/204353executeReglin.png)      
     
3. Launch the script:   
Result:      
![](https://img4.hostingpics.net/pics/695642reglin.png)
    
### Link to the code     
https://github.com/pierrep67/IoTPlatform/blob/master/DataAnalysis/Linear_Regression.py     
     
   
# ARIMA Algorithm    
## Technical background   
    
ARIMA means autoregressive integrated moving average.      
   
**Autoregressive** supposed that each point can be forecast by the ponderated sum of a set of point and an error term.  
        
**Integrated** supposed that each point has a constant difference with the previous one.     
  
**Moving average** supposed that each point is function of his error and the sum of the error of the previous value.  
       
To use this algorithm, the set needs a stable average and a stable variance. This is the case of the temperature.   

## Tutorial   

The algorithm is able to predict the temperature of the day after the last day of the dataset.

### Data Input   
   
The input dataset must be a CSV file. The CSV file is a coma separated CSV. The file contains a header and two columns. The first column is composed by date and the second column is filled with temperature measurement.   

### Functions    
    
* showDatas() :   
It shows the data in the CSV file and plot them on a graph
   
* splitData() :   
It creates two files with a training dataset and a test dataset. The test dataset is composed by 7 data.

* difference(Double[] dataset, Integer interval) :     
It creates a list with the difference between the data in x position and the data in x+interval position. This function is necessary for the ARIMA algorithm to works.
 
* execute(String dataset) :    
It forecasts the temperature of the next day after the end of the training dataset.

### How to use it?

1. Format a CSV Files like on this picture:      
![](https://img4.hostingpics.net/pics/308860CSVformat.png)   
    
2. Insert the relative link as parameter in function execute     
![](https://img4.hostingpics.net/pics/154078executeArima.png)      
    
3. Launch the script    
Result:   
![](https://img4.hostingpics.net/pics/667793result.png)     
  
###Link to the code     
https://github.com/pierrep67/IoTPlatform/blob/master/DataAnalysis/ARIMA.py

 
# Resources   
    
* Linear & polynomial regression:    
<https://eric.univ-lyon2.fr/~ricco/cours/cours_programmation_python.html>   
<http://www.ritchieng.com/machine-learning-polynomial-regression/>    
<https://www.youtube.com/watch?v=ro5ftxuD6is>    

* ARIMA:    
<https://didierdelignieresblog.files.wordpress.com/2016/03/arimacomplet.pdf>    
<http://avram.perso.univ-pau.fr/sertemp/ser.pdf>     
<https://people.duke.edu/~rnau/411arim.htm>


