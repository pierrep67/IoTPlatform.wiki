* Resources on Machine learning for data analysis
* Tutorial

### Prerequisite:
It is strongly advised to install Ubuntu directly by partitioning your hard drive or your SSD. The entire project was tested on Ubuntu 16.04. Some issues were seen on Linux in a virtual machine. The number of Go to dedicate to Linux on your computer is 200 Go. 


##  Introduction : 

At the beginning, we will start with the theoretical part, the principles of TensorFlow and of the machine's learning theory. Then, we will install TensorFlow. After this, we will train several models with TensorFlow. 

# Chapter 1 : The theory of machine learning and the principles of TensorFow
	
Let’s introduce the star of the show : Mr Tensorflow. Tensorflow is a library programmed by Google. It is a scable library, which can do heavy lifting with only a few modification. It is possible to run the code on the google cloud computing plateform. Moreover, it is possible to use the software on device like smartphones, since Android is an os designed by Google. So, it is good thing to learn tensorflow now, since it will probably be around for a long time.


 <<<<<a compléter>>>>>
 


# Chapter 2 : The installation of TensorFlow



Material requirement :

You will need a computer to train your models. It would be best, if you have a Nvidia graphical cards with a [compute capability](https://developer.nvidia.com/cuda-gpus) of 3.0. 

![](https://www.tensorflow.org/_static/images/tensorflow/logo.png)




To install tensorflow, it is better to use a disk partitioning to run linux on your computer. You can install linux by simply following this tutorial : 

https://openclassrooms.com/courses/reprenez-le-controle-a-l-aide-de-linux/tester-et-installer-ubuntu

 ![](https://www.famouslogos.us/images/linux-logo.jpg)	 ![](https://upload.wikimedia.org/wikipedia/commons/d/d5/Virtualbox_logo.png)

There is two ways to install TensorFlow, on the CPU or on the GPU. It is about 4 times faster on the GPU than the CPU. The CPU installation is much faster than the installation of Tensorflow with GPU support. All the setup was done with python3, so it is recommended to do the same. 

https://www.tensorflow.org/install/install_linux

### Installation of Tensorflow without GPU support : 

If you have python 3 install, type this in the consol :
pip3 install tensoflow 

In the other case install python 3 first. 

### Installation of Tensorflow with GPU support : 

Step 1 : The libraries needed by GPU installation of TensorFlow

* [CUDA Toolkit 8.0](http://docs.nvidia.com/cuda/cuda-installation-guide-linux/#axzz4VZnqTJ2A) 
* [cuDNN v6.0](https://developer.nvidia.com/cudnn)
* libcupti-dev library

CUDA Toolkit 8.0 : 

To install the CUDA Toolkit 8.0, you will need to download a .deb file from the Nvidia servers : 

https://developer.nvidia.com/cuda-80-ga2-download-archive

One you have access to the download click on the following buttons: 
Linux
x86_64
16.04
deb(local)
Download(1.9GB)

Go to the Terminal. Then go to the download directory in the terminal for example on my computer, it is something like this : 

`cd Téléchargement/`

Then, type : 
`sudo dpkg -i cuda-repo-ubuntu1604-8-0-local-ga2_8.0.61-1_amd64.deb `

It use the file, which you just downloaded. All the number on that file indicate the distro, the version and the architecture of the file like this (for informative purposes) :  $ sudo dpkg -i cuda-repo-<distro>_<version>_<architecture>.deb

Then, the CUDA public GPG key need to be installed. It is installed in the local repo. You can type the following command line in the terminal

`sudo apt-key add /var/cuda-repo-8-0-local-ga2/7fa2af80.pub`

The number in the command lines indicates the version  : $ sudo apt-key add /var/cuda-repo-<version>/7fa2af80.pub

Then the Apt repository cache requires to be updated : 

`sudo apt-get update`

Then, install CUDA : 

`sudo apt-get install cuda`


Install the CUDA compiler : 

`nvcc --version`
Then an error message will appear in the terminal, implement the advice of the error message. 

Now, you successfully installed the CUDA Tookit 8.0. 

The next step is to install cuDNN v6.0. Go to the Nvidia website : 

[https://developer.nvidia.com/rdp/cudnn-download](https://developer.nvidia.com/rdp/cudnn-download)

If you do not have a Nvidia developer account, you will need to create one before the download. It is easy.

Click on "I Agree To Terms of the cuDNN Software License Agreement", if you want to download the cuDNN v6.0.

Then, click on the button named "Download cuDNN v6.0 (April 27, 2017), for CUDA 8.0". Click on the title "cuDNN v6.0 Developer Library for Ubuntu16.04 (Deb)". The software is downloading now.

Go to the Downloads repository in the terminal. Then install the downloaded .deb file. 

`sudo dpkg -i libcudnn6-dev_6.0.21-1+cuda8.0_amd64.deb`




Installation of libcupti-dev library :

Type in the terminal the following command line: 

`sudo apt-get install libcupti-dev`


Then second step is to install virtualenv. It isolates whatever is running within the virtual environment of the rest of the computer. The installation of TensorFlow will take place in the virtual environment. So, it will only be accessible from the virtual environment. 

Install virtualenv. It is the software, which makes it possible to create virtual environments. 

`sudo apt-get install python3-pip python3-dev python-virtualenv # for Python 3.n`

Go in the repository in the terminal, where you want to create a virtual environment, for example : 

`cd Documents/`

Create a folder named ENV_TENSORFLOW, which will contain the virtual environment.  

`mkdir ENV_TENSORFLOW`
 
Create a virtual environment with the name ENV_TENSORFLOW : 

` virtualenv -m python3 ENV_TENSORFLOW# for Python 3.n`

Activate the environment : 

source ENV_TENSORFLOW/bin/activate

The environment is running. You should see this preceding the source command : 
(ENV_TENSORFLOW)$ 

Install pip, which will install TensorFlow : 

`easy_install -U pip`

Install TensorFlow with GPU support : 

`pip3 install --upgrade tensorflow-gpu # for Python 3.n and GPU`

Now, you have successfully installed TensorFlow with GPU support. 

# Chapter 3 : Make your first model

Now, we will build an image recognition software. It will tell, if a picture of a digit is a one, a two, etc.  

If your virtual environment is not launch in the terminal, we will need to activate it. First you need to open the terminal and selected the folder in which you have already created your virtual environment. For example it can be : 

cd Documents/ENV_TENSORFLOW/

Then you can activate by typing : 

source bin/activate

### Step 1 : Load the dataset :


The dataset used is call MNIST. It is picture in gray of a digit per picture. Each picture is 28 pixels by 28 pixels. The dataset is split in three part : the training data (55,000 data points), the test data (10,000 data points) and the validation data ( 5000 data points). 

The data of a picture will be flattened to get a vector 784. 

				28*28 = 784

This will make the data processing much simpler. Each picture is linked to a vector, which contains the label. This label is a 10 by one vector. It indicates, if it is a number seven or a number three for example. 

The following code contains the dataset to feed your model :


`from tensorflow.examples.tutorials.mnist import input_data`
`mnist = input_data.read_data_sets("MNIST_data/", one_hot=True)`


### Step 2 : Make the model :


First, the TensorFlow library needs to be imported in the python program:

`import tensorflow as tf`


Then the model will be trained by using a tf.placeholder, which will contain all the training data :

`x = tf.placeholder(tf.float32, [None, 784])`








The actual variables of our model, which will be learning, will be based on the Variable tensorflow object. It will be modify after each training batch. 

`W = tf.Variable(tf.zeros([784, 10]))`
`b = tf.Variable(tf.zeros([10]))`


The next step is to add a mathematical layer to retrieve probabilities. It is a vector of 10 dimension. Each dimension is for a digit. The sum of coordinates in a vector is one, since it is a probability. It is the softmax regressions: 

`y = tf.nn.softmax(tf.matmul(x, W) + b)`


### Step 3 : Learning :



Our results will need to be compared to the right answer given by the labels. So, our model can learn. 

`y_ = tf.placeholder(tf.float32, [None, 10])`


The function cross entropy will compare the actual number and the model predicted number. 


`cross_entropy = tf.reduce_mean(-tf.reduce_sum(y_ * tf.log(y), reduction_indices=[1]))`




The gradient descent will guide the model by modifying the value of the variables, W and b, the two variable of our model.



`train_step = tf.train.GradientDescentOptimizer(0.5).minimize(cross_entropy)`



### Step 4 : Launch :


The model is launch by creating a session in TensorFlow. An interactive session will be launch. 


`sess = tf.InteractiveSession()`

`tf.global_variables_initializer().run()`







The training will proceed batch by batch. 

`for _ in range(1000):`
  `batch_xs, batch_ys = mnist.train.next_batch(100)`
  `sess.run(train_step, feed_dict={x: batch_xs, y_: batch_ys})`




### Step 5 : Evaluation :




The principle of the evaluation is to check, if our model has properly generalized. It avoids the trap of over fitting the training data. Over fitting a training dataset means that the model memorizes the dataset. In the case of over fitting the underlying pattern of the data is not learned by the model.

`correct_prediction = tf.equal(tf.argmax(y,1), tf.argmax(y_,1))`

`accuracy = tf.reduce_mean(tf.cast(correct_prediction, tf.float32))`

`print(sess.run(accuracy, feed_dict={x: mnist.test.images, y_: mnist.test.labels}))`


The accuracy of your model should be around 90 %, which is quite good.


























You just successfully finished the first part of this tutorial. Congratulations. 


# Chapter 4 : Linear regression

In the previous chapter we saw how to build a classification model. It means, that the output classifies an object into several categories. The linear regression model gives a real value as an output (e.g. a number like 9.46). 

We will make a model with the date as input and the result can be the temperature depending on the training set, which will be used to train the model. 


First, we will have to use a dataset to train a model to predict the next temperature. The training dataset is called features.csv since a dimension is a called a feature in machine learning. The training dataset is a CSV file containing a 6 columns repeated a large number of times:
- The year
- The month
- The day 
- the hour
- the minute
- the temperature
The total number of column is 784. If you want to modify this array, it is best to use Open Office Calc on Linux instead of Excel. It deals better with large array. 


A training dataset with the label is also required. It is a CSV file too. The label dataset is called labels.csv. 

## Part 1 : Produce the appropriate 

The two training datasets need to converted to a format compatible with TensorFlow. The two csv files are converted to two numpy arrays. The numpy arrays are saved under the zip numpy format to then be open by TensorFlow. The file saved is called data.npz. Numpy is a well-known python library.

You need to make a python code file just to convert the CSV file to the data.npz file. So, create an empty file on Linux. It is left click, then empty file. 

Let's call this python file "make_numpy_array.py" to be really clear. 

At the beginning you need to call the numpy library :

`from numpy import genfromtxt`
`import numpy`

The CSV files can be easily read by numpy:

`my_features = genfromtxt('features.csv', delimiter=',')`
`my_labels = genfromtxt('labels.csv', delimiter=',')`

You can print the results of the conversion from csv files to numpy array: 


`print("my_labels ",my_labels,"\n")`
`print("my_features ",my_features,"\n")`


Now, we can save the numpy arrays under the name data.npz, which is the zip format of numpy:


`numpy.savez('data.npz', my_features=my_features, my_labels=my_labels)`


To test the quality of the archive, you can open again the archives and display it. 


`print('\n\n\n')`
`my_data = numpy.load('data.npz') # loads your saved array into a variable `
`print(my_data['my_features'])`
`print(my_data['my_labels'])`



## Part 2 : Build our TensorFlow model.

We will build a TensorFlow program in Python. We can call it codeori.py.
At first we will open the data.npz format to retrieve the numpy arrays. 


`import tensorflow as tf`
`import numpy as np`


`with np.load("data.npz") as data:`
  `features = data["my_features"]`
  `labels = data["my_labels"]`


Now, we print the numpy arrays to check them:

`print(labels)
print(features)
`
We have some pretty arrays, which be feed to the TensorFlow. We will create two placeholder to convert the numpy arrays into a TensorFlow arrays. The datatype and the shape are asked to (e.g. the array of two dimensions of 5 columns and 4 rows for example).

`
features_placeholder = tf.placeholder(features.dtype, features.shape)
labels_placeholder = tf.placeholder(labels.dtype, labels.shape)
`

The next big step is to build the actual dataset. The two placeholders are used as arguments to create the dataset: 

`
dataset = tf.data.Dataset.from_tensor_slices((features_placeholder, labels_placeholder))
`

The following code line code is used to tell to the code that the database can used a unlimited number of time. It means that when all the rows will have been used all one time, the code will be able to use all the rows again and for an unlimited number of times. 

`
dataset = dataset.repeat() 
`

An iterator need to be implemented to prepare the feeding process to the TensorFlow model. An iterator is a TensorFlow object. This object is created with the dataset object. 


`
iterator = dataset.make_initializable_iterator()
`


The following object will be the objet, which will directly get a line of data from the dataset to give to train the model. 

`
next_element = iterator.get_next()
`

Now, we can build the placeholders, which contains the input to the model. The placeholder x will contain the features of the model. The placeholder y_ will contain the value of the label, which is the targeted value.

`
x = tf.placeholder(tf.float32, [5])
y_ = tf.placeholder(tf.float32)

`

The variables W and b will be the actual linear regression model. They will be changed at each step by the optimiser. 

`
W = tf.get_variable("W", initializer=tf.constant([1.0, 1.0, 1.0, 1.0, 1.0]))
b = tf.get_variable("b", initializer=tf.constant([1.0]))
`

The following code line is the actual mathematical model. It is linear regression model. It is a regression, because the final output is a real-value number. 

`
y=tf.reduce_sum(tf.multiply(x, W)) + b

`

The calculation of an error function is needed, otherwise how could the code know what is a good result or a bad result. It is a key component of the code. It is a quadratic error, since the difference between the predicted value and the actual value is calculated with a square. 

`
cost = tf.reduce_sum(tf.pow(y-y_, 2))/(2)
`


The error function is the argument to the optimization function. The optimization function will change the variables W and b to reduce the error. The kind of optimization is an adam' optimizer. 

`
train_step = tf.train.AdamOptimizer(1e-4).minimize(cost)
`



A session is the object, which will launch the C++ shell of TensorFlow. The TensorFlow code launch a C++ shell to run faster than in Python. The code will actually start to run. 

`

sess=tf.Session()

`


Since the session is launched, it is possible to initialize the different TensorFlow objects. Let's start with the variables W and b. 

`
sess.run(tf.global_variables_initializer())
`


The following code line initialize the feeding process. 

`
sess.run(iterator.initializer, feed_dict={features_placeholder: features,labels_placeholder: labels})
`


The next step is to train the model. The number time of the model is trained can be defined in the for loop. It is possible to increase the number of time as much as you want, since the dataset can be reused an unlimited number of time. However, you will notice that the it will take too much time and tend to overfitting. 

`

for i in range(200001):
    batch_xs, batch_ys = sess.run(next_element)
    sess.run(train_step, feed_dict={x: batch_xs, y_: batch_ys})

`


But in the current state of the code there is a problem. Do you have an idea what it is ?? The problem is that we don't know what is happening in the model, since nothing is printed in the terminal. So, let's display some values. Every 20000 step the content of the variables W and b. The cost is also printed. It indicates the quadratic error of the prediction. 

`
    if(i%20000)==0:
        print("step=", i, "   cost :", sess.run(cost, feed_dict={x: batch_xs, y_: batch_ys}), "   b : " , sess.run(b))
        print("W : ", sess.run(W) )
        print("\n")
`


Now, we want to save to model we just trained, because it would be a shame, if it was not saved. We need to add the two following lines (the exact location of those of code lines in the program will be indicated later): 


`
saver = tf.train.Saver()
`


You need to define your own folder path in the next line:

`
    save_path = saver.save(sess, "/home/louis/Bureau/essais/essaitemp15/model.ckpt")
`


The place of these two code will can be seen in the following codes:

------

import tensorflow as tf
import numpy as np

with np.load("data.npz") as data:
  features = data["my_features"]
  labels = data["my_labels"]

print(labels)
print(features)

assert features.shape[0] == labels.shape[0]

features_placeholder = tf.placeholder(features.dtype, features.shape)
labels_placeholder = tf.placeholder(labels.dtype, labels.shape)

dataset = tf.data.Dataset.from_tensor_slices((features_placeholder, labels_placeholder))
dataset = dataset.repeat() 

iterator = dataset.make_initializable_iterator()

next_element = iterator.get_next()

print("features.shape :",features.shape)
print("labels.shape :",labels.shape)


x = tf.placeholder(tf.float32, [5])

W = tf.get_variable("W", initializer=tf.constant([1.0, 1.0, 1.0, 1.0, 1.0]))
b = tf.get_variable("b", initializer=tf.constant([1.0]))


y=tf.reduce_sum(tf.multiply(x, W)) + b

y_ = tf.placeholder(tf.float32)

cost = tf.reduce_sum(tf.pow(y-y_, 2))/(2)


train_step = tf.train.AdamOptimizer(1e-4).minimize(cost)


sess=tf.Session()
sess.run(tf.global_variables_initializer())

sess.run(iterator.initializer, feed_dict={features_placeholder: features,labels_placeholder: labels})

saver = tf.train.Saver()


for i in range(200001):
    batch_xs, batch_ys = sess.run(next_element)
    sess.run(train_step, feed_dict={x: batch_xs, y_: batch_ys})

    if(i%20000)==0:
        print("step=", i, "   cost :", sess.run(cost, feed_dict={x: batch_xs, y_: batch_ys}), "   b : " , sess.run(b))
        print("W : ", sess.run(W) )
        print("\n")
    save_path = saver.save(sess, "/home/louis/Bureau/essais/essaitemp15/model.ckpt")

------

Then next logical step is to restore the saved model. You will need to modify the path of the files to fit your own computer. The following code lines restore the model:


`

saver = tf.train.Saver()
saver.restore(sess, "/home/louis/Bureau/essais/essaitemp15/RestoreModel/model.ckpt")

`


In the following code lines you will find the place in the code of the above code lines:


------

import tensorflow as tf
import numpy as np

with np.load("data.npz") as data:
  features = data["my_features"]
  labels = data["my_labels"]

print(labels)
print(features)

assert features.shape[0] == labels.shape[0]

features_placeholder = tf.placeholder(features.dtype, features.shape)
labels_placeholder = tf.placeholder(labels.dtype, labels.shape)

dataset = tf.data.Dataset.from_tensor_slices((features_placeholder, labels_placeholder))
dataset = dataset.repeat() 

iterator = dataset.make_initializable_iterator()

next_element = iterator.get_next()

print("features.shape :",features.shape)
print("labels.shape :",labels.shape)


x = tf.placeholder(tf.float32, [5])

W = tf.get_variable("W", initializer=tf.constant([1.0, 1.0, 1.0, 1.0, 1.0]))
b = tf.get_variable("b", initializer=tf.constant([1.0]))


y=tf.reduce_sum(tf.multiply(x, W)) + b

y_ = tf.placeholder(tf.float32)

cost = tf.reduce_sum(tf.pow(y-y_, 2))/(2)


train_step = tf.train.AdamOptimizer(1e-4).minimize(cost)


sess=tf.Session()
sess.run(tf.global_variables_initializer())

sess.run(iterator.initializer, feed_dict={features_placeholder: features,labels_placeholder: labels})

saver = tf.train.Saver()

saver.restore(sess, "/home/louis/Bureau/essais/essaitemp15/RestoreModel/model.ckpt")
print("Model restored.")


for i in range(200001):
    batch_xs, batch_ys = sess.run(next_element)
    sess.run(train_step, feed_dict={x: batch_xs, y_: batch_ys})

    if(i%20000)==0:
        print("step=", i, "   cost :", sess.run(cost, feed_dict={x: batch_xs, y_: batch_ys}), "   b : " , sess.run(b))
        print("W : ", sess.run(W) )
        print("\n")

------

