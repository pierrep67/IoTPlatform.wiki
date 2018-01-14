* Resources on Machine learning for data analysis
* Tutorial

### Prerequisite:
It is strongly advised to install Ubuntu directly by partitioning your hard drive or your SSD. The entire project was tested on Ubuntu 16.04. Some issues were seen on Linux in a virtual machine. The number of Go to dedicate to Linux on your computer is 100 Go. 


##  Introduction : 

At the beginning, we will start with the theoretical part, the principles of TensorFlow and of the machine's learning theory. Then, we will install TensorFlow. After this, we will train several models with TensorFlow. TensorFlow is a center that brings together databases and processes create by Google. We use a tensorflow model for predict the future temperature of a room.

![](https://github.com/pierrep67/IoTPlatform/blob/master/MachineLearning/Photo/Project_definition.png?raw=true)



# Chapter 1 : The theory of machine learning and the principles of TensorFlow
	
Let’s introduce the star of the show : Mr TensorFlow. TensorFlow is a library programmed by Google. It is a scalable library, which can do heavy lifting with only a few modification. It is possible to run the code on the Google cloud computing platform. Moreover, it is possible to use the software on device like smart phones, since Android is an OS designed by Google. So, it is good thing to learn tensorflow now, since it will probably be around for a long time.  


![](https://github.com/pierrep67/IoTPlatform/blob/master/MachineLearning/Photo/Tensorflow.png?raw=true)
 
The library TensorFlow has a specific code structure. The structure of the model is defined at the beginning of the code but there are no calculations. It is only a definition. Then, a Session, which is a TensorFlow object, is created. This will execute the calculation. It is after this, that the model will actually be trained. 

![](https://github.com/pierrep67/IoTPlatform/blob/master/MachineLearning/Photo/Structure_code.png?raw=true)

The internal structure of TensorFlow is based on two things : a C++ core, where the model is trained, and a Python code part, where the models can be defined. The C++ core is used, because it is fast. The Python code part is very useful, because it is easy to program. We will only be using the Python part. This structure explain the need for a session object, where the code will calculate things. A session actually launches a C++ kernel. The Python programming defines what do to in the C++ kernel. 

The model in order to be trained needs to receive training data. To do thing a specific TensorFlow object can be used. It is a placeholder. In our case the input data are a table with rows and columns. At each training step a new row of the table will be put in the placeholder. 

![](https://github.com/pierrep67/IoTPlatform/blob/master/MachineLearning/Photo/Placeholder.png)


Some other objects will need to be defined by the program. An error function is usually defined. It indicates the performance of the model. It quantifies the answer to the question how bad is the model ? An optimizer, an other TensorFlow object, will try to minimize the error of the model by modify the models. 
                             

# Chapter 2 : The installation of TensorFlow



Material requirement :

You will need a computer to train your models. It would be best, if you have a Nvidia graphical cards with a [compute capability](https://developer.nvidia.com/cuda-gpus) of at least 3.0. 

![](https://www.tensorflow.org/_static/images/tensorflow/logo.png)




To install tensorflow, it is better to use a disk partitioning to run Linux on your computer. You can install Linux by simply following this tutorial : 

https://openclassrooms.com/courses/reprenez-le-controle-a-l-aide-de-linux/tester-et-installer-ubuntu

 ![](https://www.famouslogos.us/images/linux-logo.jpg)	 ![](https://upload.wikimedia.org/wikipedia/commons/d/d5/Virtualbox_logo.png)

There is two ways to install TensorFlow, on the CPU or on the GPU. It is about 4 times faster on the GPU than the CPU. The CPU installation is much faster than the installation of TensorFlow with GPU support. All the setup was done with python3, so it is recommended to do the same. 

https://www.tensorflow.org/install/install_linux

### Installation of TensorFlow without GPU support : 

If you have python 3 install, type this in the console :
`pip3 install tensorflow `

In the other case install python 3 first. 

### Installation of TensorFlow with GPU support : 

Step 1 : The libraries needed by GPU installation of TensorFlow

* [CUDA Toolkit 8.0](http://docs.nvidia.com/cuda/cuda-installation-guide-linux/#axzz4VZnqTJ2A) 
* [cuDNN v6.0](https://developer.nvidia.com/cudnn)
* libcupti-dev library



Then first step is to install virtualenv. It isolates whatever is running within the virtual environment of the rest of the computer. The installation of TensorFlow will take place in the virtual environment. So, it will only be accessible from the virtual environment. All the libraries need to b installed on this virtual environment. 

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


# Chapter 4 : The temperature prediction

In the previous chapter we saw how to build a classification model. It means, that the output classifies an object into several categories. The model of this chapter gives a real value as an output (e.g. a number like 9.46). It is based on convolutions.

We will make a model with the date as input and the result can be the temperature depending on the training set, which will be used to train the model. The model will not be accurate enough to used in production. This exercise is mostly about building a model with the TensorFlow library. The dataset was produced with VBA. The dataset was not produced with a detector. 

All the Python files used in this tutorial are stored in the folder named MachineLearning in the code folder on this git hub project. You can download all the files from the folder named code within the folder MachineLearning. All these files need to be put in the same folder on your computer. 
All program, which will be created will need to be in the same folder, since it is how the program works. Otherwise you will need to modify things. It might complicate things. 


First, we will have to use a dataset to train a model to predict the next temperature. The training dataset is called features.csv since a dimension is a called a feature in machine learning. The training dataset is a CSV file containing a 6 columns repeated a large number of times:
- The year
- The month
- The day 
- the hour
- the minute
- the temperature
The total number of column is 784. It is repeated so the several previous temperature will be used as features for the model. If you want to modify this array, it is best to use Open Office Calc on Linux instead of Excel. It deals better with large array. There are 700 lines in this table. 


A training dataset with the label is also required. It is a CSV file too. The label dataset is called labels.csv. 

## Step 1 : Produce the appropriate format for the dataset

The two tables need to converted to a format compatible with TensorFlow. The two csv files are converted to two numpy arrays. The file features.csv contains the inputs to the model. Each column is a parameter for the model. It means that they will be used to calculate the next room temperature. The second file labels.csv contains the actual next room temperature. The program will compare the predicted value with the value of the labels.csv file to know the accuracy of the prediction. The numpy arrays are saved under the zip numpy format to then be open by TensorFlow. The file saved is called data.npz. Numpy is a well-known python library.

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



## Step 2 : Build our own TensorFlow model.

We will build a TensorFlow program in Python. We can call it codeori.py.
At first we will open the data.npz format to retrieve the numpy arrays. 


`import tensorflow as tf`
`import numpy as np`


`with np.load("data.npz") as data:`
  `features = data["my_features"]`
  `labels = data["my_labels"]`


Now, we print the numpy arrays to check them:

`print(labels)`
`print(features)`

We have some pretty arrays, which can be fed to the TensorFlow model. We will create two placeholder to convert the numpy arrays into a TensorFlow arrays. The data type and the shape are asked to create a placeholder (e.g. the array of two dimensions of 5 columns and 4 rows for example). The place-holder's object are defined but they will be only truly created once the a session will be running. 


`features_placeholder = tf.placeholder(features.dtype, features.shape)`
`labels_placeholder = tf.placeholder(labels.dtype, labels.shape)`


The next big step is to build the actual dataset. The two placeholders are used as arguments to create the dataset: 


`dataset = tf.data.Dataset.from_tensor_slices((features_placeholder, labels_placeholder))`


The following code line code is used to tell to the code that the database can used a unlimited number of time. It means that when all the rows will have been used all one time, the code will be able to use all the rows again and for an unlimited number of times. 


`dataset = dataset.repeat() `


An iterator need to be implemented to prepare the feeding process to the TensorFlow model. An iterator is a TensorFlow object. This object is created with the dataset object. 



`iterator = dataset.make_initializable_iterator()`



The following object will be the object, which will directly get a line of data from the dataset to give to train the model. 


`next_element = iterator.get_next()`


Now, we can build the placeholders, which contains the input to the model. The placeholder x will contain the features of the model. The placeholder y_ will contain the value of the label, which is the targeted value.


`  x = tf.placeholder(tf.float32, [784])`
  `y_ = tf.placeholder(tf.float32)`


The next lines are the constitutional layers of the model. They will be changed at each step by the optimizer. There are ReLu layer as well as max pooling. The max pooling is simply taking the larger value of the a selected area of the data. Each time the variable and theirs uses by the model is implemented. 

  `x_image = tf.reshape(x, [-1, 28, 28, 1])`

  `h_conv1 = tf.nn.relu(conv2d(x_image, W_conv1) + b_conv1)`
  `h_pool1 = max_pool_2x2(h_conv1)`

  `W_conv2 = weight_variable([5, 5, 32, 64])`
  `b_conv2 = bias_variable([64])`
  
  `h_conv2 = tf.nn.relu(conv2d(h_pool1, W_conv2) + b_conv2)`
  `h_pool2 = max_pool_2x2(h_conv2)`

  `W_fc1 = weight_variable([7 * 7 * 64, 1024])`
  `b_fc1 = bias_variable([1024])`

  `h_pool2_flat = tf.reshape(h_pool2, [-1, 7*7*64])`
  `h_fc1 = tf.nn.relu(tf.matmul(h_pool2_flat, W_fc1) + b_fc1)`

  `keep_prob = tf.placeholder(tf.float32)`
  `h_fc1_drop = tf.nn.dropout(h_fc1, keep_prob)`

  `W_fc2 = weight_variable([1024, 1])`
  `b_fc2 = bias_variable([1])`
  
  `y_conv = tf.matmul(h_fc1_drop, W_fc2) + b_fc2`

Some functions are needed to implement the previous code, so we will have to rearrange our entire program to do that first. The python program should look like something like this: 


`import tensorflow as tf`
`import numpy as np`
`import sys`

`def weight_variable(shape):`
  `initial = tf.truncated_normal(shape, stddev=0.1)`
  `return tf.Variable(initial)`

`def bias_variable(shape):`
  `initial = tf.constant(0.1, shape=shape)`
  `return tf.Variable(initial)`


`def conv2d(x, W):`
  `return tf.nn.conv2d(x, W, strides=[1, 1, 1, 1], padding='SAME')`

`def max_pool_2x2(x):`
  `return tf.nn.max_pool(x, ksize=[1, 2, 2, 1],`
                        `strides=[1, 2, 2, 1], padding='SAME')`
`def main():`
  `with np.load("data.npz") as data:`
    `features = data["my_features"]`
    `labels = data["my_labels"]`

`[...] the rest of your code`

  `W_conv1 = weight_variable([5, 5, 1, 32])`
  `b_conv1 = bias_variable([32])`

`[...] what we just added`


`if __name__ == '__main__':`
    `# sys.exit(main(sys.argv)) # used to give a better look to exists`
    `main()`


The calculation of an error function is needed, otherwise how could the code know what is a good result or a bad result. It is a key component of the code. It is a quadratic error, since the difference between the predicted value and the actual value is calculated with a square. 


`cost = tf.reduce_sum(tf.sqrt(tf.pow(y_conv-y_, 2)))`



The error function is the argument to the optimization function. The optimization function will change the variables  to reduce the error. The kind of optimization is an Adam's optimizer. 


`  train_step = tf.train.AdamOptimizer(1e-4).minimize(cost)`




A session is the object, which will launch the C++ shell of TensorFlow. The TensorFlow code launch a C++ shell to run faster than in Python. The code will actually start to run. 


`  sess=tf.Session()`



Since the session is launched, it is possible to initialize the different TensorFlow objects. Let's start with the variables. 


`  sess.run(tf.global_variables_initializer())`



The following code line initialize the feeding process. 


`  sess.run(iterator.initializer, feed_dict={features_placeholder: features,labels_placeholder: labels})`

A line can be added to save the model, which will be created by this program. The number of maximum model is something, that you need to pay attention to, because it can fill the hard drive quite quickly. A Go of storage can harbor about 25 models. So 2500 models is about 100 Go. It is a lot, but we will not reach this limit anyway, it is just is case to protect your os. An operating system with no storage available will crash quite baldly. 


  `saver = tf.train.Saver(max_to_keep=2500)`

The next step is to train the model. The number time of the model is trained can be defined in the for loop. It is possible to increase the number of time as much as you want, since the dataset can be reused an unlimited number of time. However, you will notice that the it will take too much time and tend to over fitting. The 700 lines of the Dataset will be used several times to trains the model. There are know 5000 step of the model. Each 300 step, a message will print the error produced by the model in °C. 


 ` for i in range(15000):`
      `batch_xs, batch_ys = sess.run(next_element)`
      `sess.run(train_step, feed_dict={x: batch_xs, y_: batch_ys, keep_prob: 1})`



      `if(i%300)==0:`
          `print("step=", i, "   cost :", sess.run(cost,feed_dict={x: batch_xs, y_: batch_ys, keep_prob: 1}))`
          `print("\n")`
      





Now, we want to save a set of models, which we just trained, because they need to be compared to each other. We
will save 20 models, so it we be about 1 Go (25 models = 1 Go). First you will need to define in which folder you want to store the model:

`save_path="path of your personal folder"`
Example:
`save_path="/home/mike/Bureau/tensorflow_my_models"`

Then, the model can be trained again. Every 100 trained step, a model will be saved. 

`  for i in range(2000):`
      `batch_xs, batch_ys = sess.run(next_element)`
      `#print("batch_xs",batch_xs)`
      `sess.run(train_step, feed_dict={x: batch_xs, y_: batch_ys, keep_prob: 1})`
      `#print(sess.run(test, feed_dict={x: batch_xs, y_: batch_ys})`


      `if(i%100)==0:`
          `print("step=", i, "   cost :", sess.run(cost,feed_dict={x: batch_xs, y_: batch_ys, keep_prob: 1}))`
          `# Save the variables to disk.`
          `path_name_files=save_path+"/model.ckpt"`
          `save_path = saver.save(sess, path_name_files, global_step=i, write_meta_graph=False)`

## Step 3 : Test your models.

Now, the models need to be evaluated. You can create a python file named TestCodeori.py. It is very similar to the code of the previous program, because the entire structure of the model will be created by the code and not the save files. The saved files contain only the variables. The following code is the same as the previous program. The next part will contain the changes. 

`import tensorflow as tf`
`import numpy as np`
`import sys`
`from array import array`


`def weight_variable(shape):`
  `initial = tf.truncated_normal(shape, stddev=0.1)`
  `return tf.Variable(initial)`

`def bias_variable(shape):`
  `initial = tf.constant(0.1, shape=shape)`
  `return tf.Variable(initial)`


`def conv2d(x, W):`
  `return tf.nn.conv2d(x, W, strides=[1, 1, 1, 1], padding='SAME')`

`def max_pool_2x2(x):`
  `return tf.nn.max_pool(x, ksize=[1, 2, 2, 1],`
                        `strides=[1, 2, 2, 1], padding='SAME')`

`def main():`
  `with np.load("data.npz") as data:`
    `features = data["my_features"]`
    `labels = data["my_labels"]`

  `features_placeholder = tf.placeholder(features.dtype, features.shape)`
  `labels_placeholder = tf.placeholder(labels.dtype, labels.shape)`

  `dataset = tf.data.Dataset.from_tensor_slices((features_placeholder, labels_placeholder))`

  `dataset = dataset.repeat() `

  `iterator = dataset.make_initializable_iterator()`

  `next_element = iterator.get_next()`


  `print("features.shape :",features.shape)`
  `print("labels.shape :",labels.shape)`

  `W_conv1 = weight_variable([5, 5, 1, 32])`
  `b_conv1 = bias_variable([32])`

  `x = tf.placeholder(tf.float32, [784])`
  `x_image = tf.reshape(x, [-1, 28, 28, 1])`

  `h_conv1 = tf.nn.relu(conv2d(x_image, W_conv1) + b_conv1)`
  `h_pool1 = max_pool_2x2(h_conv1)`

  `W_conv2 = weight_variable([5, 5, 32, 64])`
  `b_conv2 = bias_variable([64])`
  
  `h_conv2 = tf.nn.relu(conv2d(h_pool1, W_conv2) + b_conv2)`
  `h_pool2 = max_pool_2x2(h_conv2)`


  
  `W_fc1 = weight_variable([7 * 7 * 64, 1024])`
  `b_fc1 = bias_variable([1024])`

  `h_pool2_flat = tf.reshape(h_pool2, [-1, 7*7*64])`
  `h_fc1 = tf.nn.relu(tf.matmul(h_pool2_flat, W_fc1) + b_fc1)`
  
  `keep_prob = tf.placeholder(tf.float32)`
  `h_fc1_drop = tf.nn.dropout(h_fc1, keep_prob)`


  `W_fc2 = weight_variable([1024, 1])`
  `b_fc2 = bias_variable([1])`
  
  `y_conv = tf.matmul(h_fc1_drop, W_fc2) + b_fc2`
 
  `y_ = tf.placeholder(tf.float32)`

  `cost = tf.reduce_sum(tf.sqrt(tf.pow(y_conv-y_, 2)))  `
  
  `train_step = tf.train.AdamOptimizer(1e-4).minimize(cost)`

  `sess=tf.Session()`

  `sess.run(tf.global_variables_initializer())`

  `sess.run(iterator.initializer, feed_dict={features_placeholder: features,labels_placeholder: labels})`
`  saver = tf.train.Saver()`

Several python's variable are defined to manage the selection of the best model. The integer best_model_number contains the best model number. The float error_min is set at a very high error so every real model will have a lower error and will take the error value of the best model. The number of model to test is indicated by the integer number_of_model_absolute. The directory of the model is indicated here by the variable dir_model. The variable step_model_name is the number of training steps between two models. 


  `best_model_number=0`
  `error_min=99999.0012`
  `number_of_model_absolute=19  `
  `dir_model=" your own directory path" `
  `step_model_name=100 `
`  number_of_model=0`

A for loop is implemented to test each model. Within this for loop there is an other for loop to test each model several times. You can type the following code : 

--------------------------

`  for j in range(number_of_model_absolute):`
    
    model_path_name=dir_model+"model.ckpt-"+str(number_of_model)
    number_of_model=number_of_model+step_model_name

    saver.restore(sess, model_path_name)



    lst = [] 

    for i in range(1000):
        batch_xs, batch_ys = sess.run(next_element)
        cost_one=sess.run(cost,feed_dict={x: batch_xs, y_: batch_ys, keep_prob: 1})
        lst.append(cost_one)

   

      
         
    sum=0
    for item in lst:
      sum=sum + item


    error_total=sum/len(lst)


    if error_total<error_min:
      error_min=error_total
      best_model_number=number_of_model

  
    print("Model n°",number_of_model , " : ", error_total, "°C")      
    print("Minimum error: ",error_min, "°C : Model n°", best_model_number)





`if __name__=='__main__':`
  
  `main()`

------------------------------------------------------------------------

## Step 4 : Validate your model

A good idea is to test the real accuracy of the model by testing more times as previously. You can create a new python program to do exactly this. The beginning of the program define the structure of the model. 

---------
`import tensorflow as tf`
`import numpy as np`
`import sys`
`from array import array`



`def weight_variable(shape):`
  `initial = tf.truncated_normal(shape, stddev=0.1)`
  `return tf.Variable(initial)`

`def bias_variable(shape):`
  `initial = tf.constant(0.1, shape=shape)`
  `return tf.Variable(initial)`


`def conv2d(x, W):`
  `return tf.nn.conv2d(x, W, strides=[1, 1, 1, 1], padding='SAME')`

`def max_pool_2x2(x):`
  `return tf.nn.max_pool(x, ksize=[1, 2, 2, 1],`
                        `strides=[1, 2, 2, 1], padding='SAME')`


`def main():`
  `with np.load("data.npz") as data:`
    `features = data["my_features"]`
    `labels = data["my_labels"]`


  `features_placeholder = tf.placeholder(features.dtype, features.shape)`
  `labels_placeholder = tf.placeholder(labels.dtype, labels.shape)`

  `dataset = tf.data.Dataset.from_tensor_slices((features_placeholder, labels_placeholder))`

  `dataset = dataset.repeat() `

  `iterator = dataset.make_initializable_iterator()`


  `next_element = iterator.get_next()`

  `print("features.shape :",features.shape)`
  `print("labels.shape :",labels.shape)`


  `W_conv1 = weight_variable([5, 5, 1, 32])`
  `b_conv1 = bias_variable([32])`


  `x = tf.placeholder(tf.float32, [784])`
  `x_image = tf.reshape(x, [-1, 28, 28, 1])`

  `h_conv1 = tf.nn.relu(conv2d(x_image, W_conv1) + b_conv1)`
  `h_pool1 = max_pool_2x2(h_conv1)`

  `W_conv2 = weight_variable([5, 5, 32, 64])`
  `b_conv2 = bias_variable([64])`
  
  `h_conv2 = tf.nn.relu(conv2d(h_pool1, W_conv2) + b_conv2)`
  `h_pool2 = max_pool_2x2(h_conv2)`

  
  `W_fc1 = weight_variable([7 * 7 * 64, 1024])`
  `b_fc1 = bias_variable([1024])`

  `h_pool2_flat = tf.reshape(h_pool2, [-1, 7*7*64])`
  `h_fc1 = tf.nn.relu(tf.matmul(h_pool2_flat, W_fc1) + b_fc1)`

  
  `keep_prob = tf.placeholder(tf.float32)`
  `h_fc1_drop = tf.nn.dropout(h_fc1, keep_prob)`


  `W_fc2 = weight_variable([1024, 1])`
  `b_fc2 = bias_variable([1])`
  
  `y_conv = tf.matmul(h_fc1_drop, W_fc2) + b_fc2`
  
  


  `y_ = tf.placeholder(tf.float32)`


  `cost = tf.reduce_sum(tf.sqrt(tf.pow(y_conv-y_, 2)))  `
  
  `train_step = tf.train.AdamOptimizer(1e-4).minimize(cost)`



  `sess=tf.Session()`

  `sess.run(tf.global_variables_initializer())`

  `sess.run(iterator.initializer, feed_dict={features_placeholder: features,labels_placeholder: labels})`
  

  `saver = tf.train.Saver()`


----------

The next line is the directory address of your model and his name. You will need to change the folder address and the number of the model. The name of the file remain otherwise unchanged. For example, it is the following code line : 
 
` name_model="/home/mike/Bureau/TF_models/model.ckpt-13700"`

The values of the variables will be restored with the following code line:
 
`  saver.restore(sess, name_model)`

Then the model will be tested 30 000 times to obtain a precise and sure result : 


-------------------------------------------
`lst = [] `

  `for i in range(30000):`
    `batch_xs, batch_ys = sess.run(next_element)`
    `cost_one=sess.run(cost,feed_dict={x: batch_xs, y_: batch_ys, keep_prob: 1})`
    `lst.append(cost_one)`
    `print("step=", i, "   cost :", cost_one)`

      
         
  `sum=0`
  `for item in lst:`
    `sum=sum + item`


  `error_total=sum/len(lst)`

   

  
  `print("Model : \n",name_model , "\n Error : ", error_total, "°C")      `
      





`if __name__ == '__main__':`
    `# sys.exit(main(sys.argv)) # used to give a better look to exists`
    `main()`


----------------------------------------------------

You probably will have a higher error than the error given by the Testcodeori.py program. It is what it is to be expected. You can test several models to find the real best one.

You can use your best model to predict some temperatures by using the Python program named Predict.py. You need to open the Predict.py file to put the name of your best model in it and the path file to this model. 

-------------------------------------------------------------------------
Now you know the number of the model with the best score, you can select it directly. It is composed of two files, for example : 

model.ckpt-13700.data-00000-of-00001

model.ckpt-13700.index

So, you can delete the other models to free some storage on your computer. The error expected is around 5 °C.

## Step 5 : Predict the temperature.

You can now use your best model to predict some temperatures. Each forecast give the temperature of the next minute. You can use the Python'S program named Predict.py. You will need to put the path file of your best model in this program. It should also be the path file to the folder where the file data.npz is. The result should looks like something like this :   


![](https://github.com/pierrep67/IoTPlatform/blob/master/MachineLearning/Photo/predict2.png?raw=true)


### Conclusion

This tutorial explained how to build models with TensorFlow. Several models were build with TensorFlow. A model of temperature prediction was built. It is based on convolution and max pooling. 

The structure of a TensorFlow model was explained and used several time. The placeholder object store one row of the table of the dataset and will be loaded with the next row at each training step. An error function is defined to measure the error of the model. The error is then used as an input to the optimizer, which will try to minimize the error by modifying the model. 

Another model was made with a linear model to recognize digits. It uses the MNIST dataset. 


The next step of the project would be to use experimental data and to improve the model. 

