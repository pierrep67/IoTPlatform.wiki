# The scenario 
The aim of this project is to predict some data about the air quality of a classroom by using linear regression with python. To do so, we consider the following input data: 
-	The time slot of the day
-	The numbers of students in the classroom  
-	The use of computers during the lab session 
-	The external temperature
-	The external humidity 
The data we are able to predict with the previous input data are the following one: 
-	The temperature in the classroom
-	The humidity in the classroom
-	The student’s satisfaction of the air quality 
To do so, we used an organized excel data base to gather all the raw input data. The excel file is able to convert those data into 3 exploitable input data for the python multilinear regression algorithm. It will also take the output of the python code to make predictions with new input data as explained in the following part. 
All the current measures have been done in the classroom 108. 

# Data collection
## The input dataset
To have all the necessary dataset, we need to take the data from internet from two websites: Hyperplanning and a weather forecast website.  
### Hyperplanning 
The data we have to take from hyperplanning are:
-	The date 
-	The time: We always take the data hour by hour. To characterize a one-hour lesson, we take always the integer hour from the end of the lesson (for instance, to characterize a lesson from 9 to 10, the time will be 10)
-	The use of the classroom: this is the answer to the question “Is the classroom used for a lesson during this hour?” that must be answer by “Yes” or “No”.
-	The lesson: name of the lesson during the hour (For instance ERP, Archi, ConMeca…) 
-	Type of course: mainly “TP”, “TD” and “Cours”.   
### Weather forecast website 
The data we have to take from the weather forecast website are:
-	The average temperature of the day in Celsius
-	The average humidity of the day in %
For now, the average temperature of the day is the best precision we could have giving that we worked on passed temperature. It would however be interesting to have more precise data and collect different temperature and humidity during the day. 

This is thus the resulting input database template we should have after having collected the data 
![](https://user-images.githubusercontent.com/32448773/34917730-7c3d0b36-f94a-11e7-9290-05f17ca86938.jpg)

The ideal for the continuance of the project would be to achieve to automatize the collection of data from those websites directly into the database. 

## The test dataset
### Temperature and humidity from the sensor 
See the wiki “Sensors and distributed processing ».  The resulting data must be:
-	The date 
-	The time 
-	The temperature in the classroom 
-	The humidity in the classroom
Those data must be taken at least once on hour. 

### Student’s satisfaction of the air quality 
In order to get the data of the student’s air satisfaction, we made a simple application on App Inventor that where the user can select the classroom on the first page and choose between the three level of satisfaction on the second page, as follows:

Photo interfaces !!

This application has been put on a tablet at the exit of the classroom 108 so that the student could choose their level of satisfaction during the hour or at least at the end of the lesson. Every time a student chooses a satisfaction level, we get a message on our mobile phone as shown below. 

Screenshot sms!!

The code on App Inventor for our application is the following one. 

Photo code AppInventor !!

To have more information about the creation of application on App Inventor, see the wiki « Getting started with App Inventor »
Once again, the ideal for the continuance of the project would be to send the data automatically from the application to the Excel database. 

Added to our input dataset, our test dataset should look like this: 
 
In our case, we didn’t manage to take the temperature and humidity of the class at the same time of the student satisfaction but as they will them run in separated algorithms it is not a problem. 

## The excel database 
Our Excel database is composed of four worksheets: 
-	Data 
-	Prediction 
-	BDD
-	Linear regression 

All the VBA code can be find in the excel document.

### Data worksheet 
The Data worksheet is meant to collect the test dataset (see test dataset part) and generate exploitable data for the python algorithm. This is our worksheet is organized: 
 
1.	Test dataset with the raw data we collected previously 
2.	By pushing the “refresh” button, a standardized dataset will be generated
3.	In this dataset we can find:
-	The time slot generated from the input time which is the hour of the end of a one-hour lesson
-	The use of the computer as part of a lab work. Is generated from the “BDD” worksheet. 
-	The number of students in the classroom classified from 1 to 3.  Is generated from the “BDD” worksheet.
-	All the temperature, humidity and satisfaction data from the input dataset. 
4.	These buttons can generate the three CSV files of the datasets with respectively the temperature in the classroom, the humidity in the classroom and the satisfaction as output, that can be put as input for the python algorithms. 
Here is an example of the three generated files: 
-	Data_TempOutput
 
-	Data_HumOutput 
 
-	Data_SatOutput
 
### DBB worksheet
This worksheet, linked with the data worksheet, classified the lesson by the use, or not, of the computer in a lab work and the number of students in the classroom in function of the lesson and the type of the lesson, as follows. 
 
This data is generated automatically thanks to a useform that appears in the Data worksheet when the “Refresh” button is pressed, and some unknown lesson and lesson types are found. When the user selects the appropriate information in the userform and press “OK”, the BDD worksheet is filled in. Bellow we can see the userform. 
 

### Linear regression worksheet
As we will see in the “Multilinear regression” part, the python algorithm that we ran with the previously generated test dataset will give us the coefficients of the linear regression function. We put those coefficient in the linear regression worksheet as follows 
 
### Prediction worksheet
The Data worksheet is meant to collect the input dataset (see input dataset part) and predict the temperature and humidity in the classroom as well as the student’s satisfaction in function of those input data. 
 
1.	Input dataset with the raw data we collected previously 
2.	By pushing the button, a standardized dataset will be generated (as explained in the “Data worksheet”)
3.	Standardized dataset generated by the “refresh” button (as explained in the “Data worksheet”)
4.	By pushing the button, the coefficient put in the “Linear regression” worksheet will be used to predict the temperature, humidity and satisfaction in the classroom for every lesson put in as input data. In the following screenshot we can see an extract of the VBA code representing the linear regression functions. 
 
# Multilinear regression
## Language and library 
### Python
We choose to program our linear regression with Python because it is a general-purpose language, which means it can be used to build just about anything, which will be made easy with the right libraries.
Python was designed to be easy to understand and fun to use. In fact, it handles a lot of complexity for the user, so it is very beginner-friendly in that it allows beginners to focus on learning programming concepts and not have to worry about too much details.
To learn more about python and how to code with it, there are some good tutorials as the following one:  
https://openclassrooms.com/courses/apprenez-a-programmer-en-python/qu-est-ce-que-python
### Anaconda 
To make our linear regression program we used anaconda, which is an open source distribution of Python for large-scale data processing, predictive analytics, and scientific computing, that aims to simplify package management and deployment. 
Anaconda can be download in the following websites, on the tab “Files” as shown in the following screenshot. 
https://anaconda.org/anaconda/python
 
To run our program, we thus used the Anaconda Prompt to run our program. 
 
All the python program has to be saved in the same directory. In out case, we put our programs in the Desktop as shown in the console. 
### The library 
To compute our multilinear regression, we used the Scikit-learn library, which is a machine learning library for Python programming language. It features various classification, regression and clustering algorithms including support vector machines, random forests, gradient boosting, k-means and DBSCAN, and is designed to interoperate with the Python numerical and scientific libraries NumPy and SciPy.
## The algorithms
We made three algorithms to find the multilinear regressions for our three output variables (temperature, humidity a satisfaction). We will detail the first one, the three being very similar. 

### Temperature prediction  
 
1. Import panda library providing data analysis tools for the Python programming language
2. Import regression algorithm from machine learning library (sklearn)
4. Load the desired dataset as a panda data frame  
8. Setting the predictors 
10. Setting the target, which is the dependent variable we want to predict
12. Choose the variables that are good predictors for the dependent variable to fit a linear regression
13. Choose the dependent variables to fit a linear regression
16. and 17. Fit a linear model with the training data (x) and the target values (y) 
19. Prediction made from the generated linear model with the independent variables 
21. Display the whole dataset
22. Display predicted values from the training dataset
24. Display the coefficients of the linear regression equation 
25. Display the constant of the linear regression equation
By running the previous program in the Anaconda Prompt, we got the following results. 

 
1. Input variable of the program (“Data_TempOut.csv”)
2. Predicted values for the same input values using the generated regression function
3. Coefficients of the regression function 
4. Constant of the regression function
The coefficients and constant are the values we put in the prediction worksheet (see “prediction worksheet”). 
By applying the resulting function to the input values we saw, in comparison with the predicted values, we saw that those number were correct. 

## Humidity prediction  

 
 
## Satisfaction prediction  
 
 
### Continuance of the project 
We thus have a functioning program put our dataset are not large and consistent enough. The first thing to improve is thus to gather a larger and more consistent dataset, especially of room temperature and humidity of the classroom, as well as the student’s satisfaction. This would allow to draw coherent conclusion from the data. 
Moreover, find a way to compute the machine learning function directly in the python algorithm would simplify the process.
The last improvement would be to automatize the gathering of the temperature and humidity data from the weather prediction website, as well as the data on the classroom planning on hyperplanning. 

