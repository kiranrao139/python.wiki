## Team : 15
1.  Kiran Rao boinapally                 - ClassId : 1
2.  Linga Sai Yuvesh Venkata Kotiala     - ClassId : 17

***


Video Link : https://drive.google.com/open?id=1y00anV9jG357__FNOQAiiyStcnvwe33k

## Introduction :
In this assignment we learnt regression techniques and implementing word embeddings on a data set.

## Objective :
In this document , we have implemented logistic regression and word embedding by taking new datasets. We changed the hypermaters like 

• learning rate, 

• embedding size

• no. of steps 

• optimizer

and we observed the results in the tensor board by varying the parameters.

### Task : 1

# Logistic Regression

We have imported the packages like seaborn, sklearn, numpy
![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/imported%20packages.PNG)

 
We are using iris data set for this implantation. We have loaded that data set in to variables x and y.
![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/iris%20dataset.PNG)
 

We are splitting the data in to training and  testing data sets. 
![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/train%20and%20test.PNG)
 
Building the model for the program
![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/building%20the%20model.PNG)
 
Defining the placeholders for the data set and target sets
![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/placeholders.PNG) 

Visulaising the results by plotting the graphs epoch vs loss and epoch vs accuracy
![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/visualising%20the%20result.PNG)
 

## Case 1 :

Output graphs for the following parameters

Learning rate = 0.001

No. of steps : 1500

Batch_size =30

Optimizer : GradientDescentOptimizer


The following figure shows the loss and the accuracy at different epochs

![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/epoch%20outputs.PNG)

 
These are the plots for the input data sets epoch (vs) accuracy and loss (vs) epoch.

![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/1.plot%20accuracy%20vs%20epoch.PNG)



![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/1.plot%20loss%20vs%20epoch.PNG) 
 

Output graph on the tensorboard

 

![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/1.tensor%20board%20graph.png)

## Case 2: 

The Outputs graph for the following parameters

Learning rate = 0.1
No. of steps : 3000
Batch_size =15
Optimizer : GradientDescentOptimizer

The following figure shows the loss and the accuracy at different epochs

![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/2.output%20accuracy.PNG)
 
These are the plots for the input data sets epoch (vs) accuracy and loss (vs) epoch.
 
![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/2.plot%20accuracy%20vs%20epoch.PNG)
 
![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/2.plot%20loss%20vs%20epoch.PNG)

Output graph on the tensorboard
 
![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/2.tensorboard%20graph.png)


## Method 2 for program 1 :

Here we used different data set (NORMAL_DLY_sample_csv.csv )

We have take this from the website https://catalog.data.gov/dataset?res_format=CSV

and calculated the accuracy and dispayed the graph in the tensor board.


The accuracy for the logistic regression

![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/1st%20program%20extra%20case%20output.PNG)

 

The ouput graph is displayed in the tensor board

 ![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/1st%20program%20extra%20case.png)


### Task 2 :

# Word Embeddings

We have implemented the word embeddings for a data set which is taken from the url 
http://mattmahoney.net/dc/paq8p.zip

## case 1 :

I have implemented the word embeddings on the data set for the following parameters

Learning rate =0.25

Vocab size = 1000

Embedding size = 100

Optimizer = Adam Optimizer

Number of steps= 1000

The output plot for the word embeddings
 
![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/2nd.output%20plot1.png)

The output graph in the tensor board for the above parameters.

![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/2nd%20tensorboard1.png)
 
## Case 2 :


Learning rate =0.5

Vocab size = 2000

Embedding size = 150

Optimizer = RMSPropOptimizer

Number of steps= 500

The output plot for the word embeddings

![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/2nd%20output%20plot2.png)

 
The output graph in the tensor board for the above parameters.

![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/2nd%20tensorboard2.png)

## Case 3 :


Learning rate =2.5

Vocab size = 1500

Embedding size = 200

Optimizer = AdadeltaOptimizer

Number of steps= 750

The output plot for the word embeddings

![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/2nd%20output%20plot3.png)

The output graph in the tensor board for the above parameters.

![](https://github.com/kiranrao139/python/blob/master/lab%20assignments/lab3/documentation/2nd%20tensorboard3.png)

## References :

www.stackoverflow.com

https://www.youtube.com/?gl=US 

