Lab Assignment 4

Team : 15
Kiran Rao Boinapally                           –   class ID : 1
Linga sai yuvesh Venkata kotiala      –   class ID : 17

Video Link :

Introduction :
In this assignment we are going to implement the text classification with CNN model and RNN/LSTM model by using a new data set for both the models and we also going to compare the results of both the models and finds the best model. In addition to this, we also implement image classification with CNN model with a new dataset.

Objective :
Our objective is to find the model which is best for the text classification among the CNN and RNN/LSTM model. In order to get the best model, we vary different parameters (learning_rate, batch size, no_of_iterations etc.) in both the cases and finds the optimal one.

Data sets :
We used same data sets for both the models in case of implementing the text classification and compared the results. Here the datasets are different from the InClassProgramming. Here I took the dataset from “bbc” and “business” where as for image classification we have given some random text data.


Parameters :
In order to find the best model among the two, we have varied different parameters like the following and finded the optimal one

a. Optimizers 
b. Filter size 
c. Number of filters 
d. Dropout probability 
e. Batch size 
f. Number of epochs
g. learning_rate = 0.1
h. n_input = 4
i. n_hidden = 1024

Task : 1
It is about implementing the text classification with a CNN model.

Case : 1
In this case we are implementing the text classification with AdamOptimizer and with the following parameters.

a. Optimizers : AdamOptimizer
b. Filter size : 3,4,5
c. Number of filters : 128
d. Dropout probability : 0.5
e. Batch size : 64
f. Number of epochs : 200

Below figure shows the evaluation (loss and accuracy values).
 
This figure shows the accuracy plotted in the tensorboard.

 

This figure shows the loss plotted in the tensorboard.

 
This figure shows the graph plotted in the tensorboard.

 
Case : 2
In this case we are implementing the text classification with RMSPropOptimizer and with the following parameters.

a. Optimizers : RMSPropOptimizer
b. Filter size : 1,2,3
c. Number of filters : 64
d. Dropout probability : 0.1
e. Batch size : 32
f. Number of epochs : 100

Below figure shows the evaluation (loss and accuracy values).

 
This figure shows the accuracy plotted in the tensorboard.

 

This figure shows the loss plotted in the tensorboard.

 
This figure shows the graph plotted in the tensorboard.

 
Case : 3
In this case we are implementing the text classification with GradientDescentOptimizer and with the following parameters.

a. Optimizers : GradientDescentOptimizer
b. Filter size : 4,5,6
c. Number of filters : 32
d. Dropout probability : 0.01
e. Batch size : 128
f. Number of epochs : 50

Below figure shows the evaluation (loss and accuracy values).

 

This figure shows the accuracy plotted in the tensorboard.

 

This figure shows the loss plotted in the tensorboard.

 
This figure shows the graph plotted in the tensorboard.

 

Observation :
After observing all the above cases, we conclude that we are getting the best results for RMSPropoptimizer and the parameters mentioned in case 2 with more accuracy=1.00% & less loss= 0.185868.

Task 2 :
It is about implementing the text classification with a RNN/LSTM model.
Case : 1
In this case we are implementing the text classification with RMSPropOptimizer and with the following parameters.
Optimizer : RMSPropOptimizer
learning_rate = 0.001
training_iters = 1000
display_step = 100
n_input = 3
n_hidden = 512


Average Loss= 6.640874
Average Accuracy= 6.00%

Below figure shows the evaluation (loss and accuracy values).

 

This figure shows the accuracy & loss plotted in the tensorboard.

 








This figure shows the graph plotted in the tensorboard.

 

Case : 2
In this case we are implementing the text classification with AdamOptimizer and with the following parameters.
Optimizer : AdamOptimizer
learning_rate = 0.1
training_iters = 1000
display_step = 100
n_input = 4
n_hidden = 1024
Average Loss= 191.187192
Average Accuracy= 1.00%



Below figure shows the evaluation (loss and accuracy values).

 



This figure shows the accuracy & loss plotted in the tensorboard.

 







This figure shows the graph plotted in the tensorboard.

 
Observation :
After observing all the above cases, we conclude that we are getting the best results for RMSPropoptimizer and the parameters mentioned in case 1 with more accuracy= 6.00%  & less loss= 6.640874.











Task 3 : Comparing the results
This task is about comparing the results of CNN and RNN/LSTM model.



By comparing the results from the above , we conclude that we are getting the good accuracy for RNN/LSTM model but we are getting more loss in this case. We are getting less loss in CNN model when compared with RNN/LSTM model but the accuracy is less here. So finally, we can choose RNN/LSTM model for implementing the text classification as the accuracy is more  and the loss is also not too high.

