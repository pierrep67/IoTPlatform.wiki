* Resources on Machine learning for data analysis
* Tutorial
# Chapter 1
	


Introduciton : 

At the beginning, we will start with the most theoritical part, the deep learning. We will achieve with the library tensorflow. Then we will upload the software into the raspberry pi linked to a sensor. It is most concrete part. 


Material requirement :

Here is the list of device, you will need to successfully complete this tutorial : 

•	Raspberry Pi
•	Camera
•	Computer

![](https://www.tensorflow.org/_static/images/tensorflow/logo.png)


Tensorflow tutorial : 



Let’s introduce the star of the show : Mr Tensorflow. Tensorflow is a library programmed by Google. It is a scable library, which can do heavy lifting with only a few modification. It is possible to run the code on the google cloud computing plateform. Moreover, it is possible to use the software on device like smartphones, since Android is an os designed by Google. So, it is good thing to learn tensorflow now, since it will probably be around for a long time.


 
 


Step 1 : Install Tensorflow


In order to install tensorflow, it is better to use a disk partitioning to run linux on your computer. A virtual machine is more unstable, so might experience more bugs. 

 ![](https://www.famouslogos.us/images/linux-logo.jpg)	 ![](https://upload.wikimedia.org/wikipedia/commons/d/d5/Virtualbox_logo.png)

If you have python 3 install, type this in the consol :

pip3 install tensoflow 








If you have python 2 install, type in the consol :

pip install tensorflow


Step 2 : Load the dataset :


The dataset used is call MNIST. It is picture in grey of a number per picture. Each picture is 28 pixels by 28 pixels. The dataset is split in three part : the training data (55,000 data points), the test data (10,000 data points) and the validation data ( 5000 data points). 

The data of a picture will be flattened to get a vector 784. 

				28*28 = 784

This wil make the data processing much simpler. Each picture is linked to a vector, which contains the label. This label is a 10 by one matrix. It indicate if it is a number seven or a number three for example. 

The following code contains the dataset to feed your model :


from tensorflow.examples.tutorials.mnist import input_data
mnist = input_data.read_data_sets("MNIST_data/", one_hot=True)


Step 3 : Make the model :


First, the tensorflow library needs to be imported in the python program:

import tensorflow as tf


Then the model will be trained by using a tf.placeholder, which will contain all the training data :

x = tf.placeholder(tf.float32, [None, 784])








The actual variable of our model, which will be learning, will be based on the Variable tensorflow object. It wil be modify at after each training batch. 

W = tf.Variable(tf.zeros([784, 10]))
b = tf.Variable(tf.zeros([10]))


The next step is to add a mathematical layer to retrieve a probability of identifying a number. It is the softmax regressions: 

y = tf.nn.softmax(tf.matmul(x, W) + b)


Step 3 : Learning :



Our results will need to be compared to the right answer given by the labels. So, our model could learn. 

y_ = tf.placeholder(tf.float32, [None, 10])


The function cross entropy will compare the actual number and the model predicted number. 


cross_entropy = tf.reduce_mean(-tf.reduce_sum(y_ * tf.log(y), reduction_indices=[1]))






















The gradient descent will guid the model by modifying the value of the W and b, the two variable of our model.

 


train_step = tf.train.GradientDescentOptimizer(0.5).minimize(cross_entropy)




Step 4 : Launch :


The model is launch by creating a session in tensorfow. An interactive session will be launch. 


sess = tf.InteractiveSession()

tf.global_variables_initializer().run()







The training will proceed batch by batch. 

for _ in range(1000):
  batch_xs, batch_ys = mnist.train.next_batch(100)
  sess.run(train_step, feed_dict={x: batch_xs, y_: batch_ys})




Step 5 : Evaluation :




The principle of the evalutation is to check if our model has properly generalized. It avoids the trap of overfitting the training data. 

correct_prediction = tf.equal(tf.argmax(y,1), tf.argmax(y_,1))

accuracy = tf.reduce_mean(tf.cast(correct_prediction, tf.float32))

print(sess.run(accuracy, feed_dict={x: mnist.test.images, y_: mnist.test.labels}))


The accuracy of your model should be around 90 %, which is quite good.


























You just successfully finished the first part of this tutorial. Congratulations. 














