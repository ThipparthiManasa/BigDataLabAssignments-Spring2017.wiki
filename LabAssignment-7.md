### Tensorflow Programming:
**Write a TensorFlow program for the following Task.**
**a.Implement linear regression for dataset that is not covered in class (e.g. Boston Dataset -https://archive.ics.uci.edu/ml/datasets/Housing).**

**b.Plot training cost using Matplotlib in python.**

**c.Implement cross-validation**

In this I have generated a linear regression model using the any of the existing data. Here I have considered the Boston data set and built a data set using that data set.

**Boston Dataset:**

Concerns housing values in suburbs of Boston.

Number of Instances: 506
Number of Attributes: 13 continuous attributes (including "class" attribute "MEDV"), 1 binary-valued attribute.
Attribute Information:

CRIM per capita crime rate by town
ZN proportion of residential land zoned for lots over 25,000 sq.ft.
INDUS proportion of non-retail business acres per town
CHAS Charles River dummy variable (= 1 if tract bounds river; 0 otherwise)
NOX nitric oxides concentration (parts per 10 million)
RM average number of rooms per dwelling
AGE proportion of owner-occupied units built prior to 1940
DIS weighted distances to five Boston employment centres
RAD index of accessibility to radial highways
TAX full-value property-tax rate per $10,000
PTRATIO pupil-teacher ratio by town
B 1000(Bk - 0.63)^2 where Bk is the proportion of blacks by town
LSTAT % lower status of the population
MEDV Median value of owner-occupied homes in $1000's
So now we have imported various libraries we needed for implementing the Linear regression model which are * matplotlib * sklearn * pandas

After importing all these libraries we can retrieve the boston data and build the model. I have then split the data into parts training and testing data and calculated the training error and testing errors.
 
**Screenshots:**

**Program**

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-7/Documentation/Screenshots/Capture.PNG]]

Output:

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-7/Documentation/Screenshots/Output1.PNG]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-7/Documentation/Screenshots/Output2.PNG]]

**Plot:**

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-7/Documentation/Screenshots/Graph%20(4).PNG]]

In this way I have calculated the testing cost and training cost, weights, bias and Mean Squared Error 

**Training cost= 36.2497 **
**W= 3.35098 **
**b= -2.07693 **
**Testing... (Mean square loss Comparison) Testing cost= 1.42109e-14 **
**Absolute mean square loss difference: 36.2497**