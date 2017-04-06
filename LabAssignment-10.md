**TensorFlow Programming:**
**Write a TensorFlow program for the following Task**
**a.Retrain Inception Model final layer for Image Dataset that is not covered in class. Report accuracy etc.**
**b.Visualizations (Tensor Board): training, loss, weights etc. and validation**
**c.Report Confusion Matrix for training and validation/testing.In the Wiki Page, include a brief description of your dataset and your approach/results for this task**

**Dataset:**

I have Considered the fruits dataset. The dataset contains 3 classes Apples, Mango and Guava

**Training:**
**Program:**

This the program to train the model using the datasets

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/trainProgram.JPG]]

**Dataset:**

These are the list of datasets considered used to train the model. The datasets I have considered are Apples, Mango and Guava

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/datasets.JPG]]

**Output:**

This is the output of the training program and I have calculated the Final Test Accuracy

**Final Test Accuracy = 85.7% (N = 14)**

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/train.JPG]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/trainOutput.JPG]]

**Testing:**

**Program:**

This is the program To test the training model. I have given an input image and predicted the type of image using this testing program

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/testProgram.JPG]]

**Output:**

This is the output of the testing program. I have given an input image as Apple and calculated the accuracy and obtained the below result.

Apples : 0.97638
Mango : 0.01739
Guava : 0.00623

From the above result we can predict the the given input image is apple as it has highest accuracy.

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/testOutput.JPG]]

**Tensorboard:**

Running the tensorboard for Training and Testing logs

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/tensorboardRunning.JPG]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/tensorboard.JPG]]

**Training:**
**Scalars:**
**Accuracy:**

This is the accuracy graph of the Training data.

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/accuracy.JPG]]

**Cross Entropy:**

This is the cross entropy graph of the Training data

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/crossEntropy.JPG]]

**Histograms:**
**Activation:**

This is the Histogram for the Activation Training data

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/histogramActivation.JPG]]

**Final Training ops:**

This is the histogram for the Final Training Ops

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/histogramFinalTraining.JPG]]

**Distributions:**
**Activation:**

This is the Distribution of the Activation Training Data

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/distributionActivations.JPG]]

**Final Training ops:**

This is the Distribution of Final Training Ops

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/distributionFinalTraining.JPG]]

**Graph:**

This is the Graph of the Training Data

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/graph.JPG]]

**Validation:**
**Scalars:**
**Accuracy:**

This is the accuracy for the testing data

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/testAccuracy.JPG]]

**Cross Entropy:**

This is the Cross Entropy for the testing data

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/textCrossEntropy.JPG]]

This is the Final Training Ops

**Final Training ops:**

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/testFinalTraining.JPG]]

**Histograms:**

These are the histograms that are generated for the Testing data.

**Activation:**

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/TestHistogramActivation.JPG]]

**Final Training ops:**

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/RetrainInceptionFinalLayer/TestHistogramFinalTraining.JPG]]

**Develop a Web-based Application for Visual Question Answering that is relevant to your own project including the following features**
**a.Web application for Visual Question answering**
**b.Connect the web application to TensorFlow API**
**c.(Bonus) conversation Q/A application using Google Conversation Action A**

This is the web application That is connected to the tensorflow to predict the type of image.

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/WebApplication/image.PNG]]

The following are the images for Apple Class

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/WebApplication/image3.PNG]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/WebApplication/image5.PNG]]

The following are the images for Mango Class

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/WebApplication/image1.PNG]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/WebApplication/image4.PNG]]

The Following are the images for Guava Class

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/WebApplication/image2.PNG]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/WebApplication/image6.PNG]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/WebApplication/image7.PNG]]

**Accuracy:**

This is the accuracy obtained while predicting the image type. We will get the Accuracy for three classes and based on that the class that has highest accuracy is predicted as the type pf image.

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/WebApplication/Accuracy.PNG]]

Visual Question Answering Using Google Conversation API:

First a Client App which links web application and web simulator is deployed in heroku and a URL is generated that url is given in Webhook in API.AI

**Heroku:**

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/VideoAnnotsation/heroku.PNG]]

**Webhook Url:**

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/GoogleConv/Webhook.png]]

**Intents:**

Intents are created in API.AI corresponding the type of images we are using.

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/GoogleConv/intents.png]]

This is the web application which is linked to Google Web Simulator. Based on the commands in the Google web simulator the action is performed in the Web Application. Once a question is asked in the google simulator it is directed to the Client App where corresponding action is performed and requested images are displayed.

**Showing Mango Images:**

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/GoogleConv/Websimulator1.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/GoogleConv/image1.png]]

**Showing Apple Images:**

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/GoogleConv/Websimulator3.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/GoogleConv/image3.png]]

**Showing Guava Images:**

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/GoogleConv/Websimulator2.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-10/Documentation/Screenshots/GoogleConv/image2.png]]
