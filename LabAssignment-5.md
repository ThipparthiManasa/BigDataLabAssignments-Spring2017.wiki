### 1.Spark Programming:
Write a spark program for the following Machine Learning Task. Create  your  own  dataset  for  Image  Classification  Problem.  Use  the  workflow  as  discussed  in  the Tutorial  4 Session  using  any  classification  algorithm  (e.g.,  Random  Forest,  Naïve  Bayes)  excluding Decision Tree. Report the accuracy and confusion matrix obtained.

### Data Set Used:

Data set used in this scenario are the multiple things we frequently use in our day to day life. Data set considered is selected in a form that it contains all categories of data. The entire data set is divided into training and testing data. These data are  used to find the accuracy with which the model is built and Confusion Matrix is also generated.

### Images Used:

Different Categories of images used in this scenario are apple, bag, books, cake, chocolate, laptop, lock, mobile, trees, watch.

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-4/Documentation/Screenshots/Image%20Classification.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-4/Documentation/Screenshots/TrainData.png]]

Key Descriptors:

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-4/Documentation/Screenshots/Key%20Distributors.png]]

Histograms:

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-4/Documentation/Screenshots/Histograms.png]]

Confusion Matrix and Accuracy:

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-4/Documentation/Screenshots/Confusion%20Matrix.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-4/Documentation/Screenshots/Final%20Confu%20Matrix.png]]

### 2.Client Application using Spark API 
Write a client application using the Spark API to connecting between Spark and your client. Your client can be either Web application or Android application. Refer to Tutorial 5 Spark API tutorial.

### Data Set Used:

Data set used in this scenario are different gadgets and predict the type of image by connecting the client application to spark. 

Different Categories of images used in this scenario are clock, mobile and computers

When a particular image is selected it is passed from client to scala using server and predict the type of particular image.

Run the sever using spark and then type the superstatic -g command in cmd to run the client application 

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/ImageClassification_UIApplication/ImageClassiprg.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/ImageClassification_UIApplication/image.png]]

This is the default view of the application where all the test images are displayed 

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/ImageClassification_UIApplication/1.png]]

Once we select an image and click on predict button it will connect the client to spark and predict the type of image

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/ImageClassification_UIApplication/4.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/ImageClassification_UIApplication/2.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/ImageClassification_UIApplication/3.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/ImageClassification_UIApplication/5.png]]

### 3.Google Conversion Actions API:
Build a simple application to have a conversion using Google Conversation Actions API about the summary you had generated about your video.

I have build a agent using API.AI and created Intents and Entities about the video summary. Created documents in MLAB and deployed the jar file in heroku and generated the webhook url.

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/VideoAnnotsation/heroku.PNG]]

**Agent:**

Created Video Summary Agent in API.AI 

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/VideoAnnotsation/Welcome.png]]

**Intents:**

Created Intents in API.AI related to the Video Summary like default welcome intent, review of the summary, top annotations in the video and summary of the video etc.  

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/VideoAnnotsation/Intents.png]]

Entities:

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/VideoAnnotsation/Entities.png]]

**Webhook URL:**

Place the URL generated from heroku in the Fulfillment window

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/VideoAnnotsation/webhook.png]]

**Web Simulator Output:**

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/VideoAnnotsation/Output1.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/VideoAnnotsation/Output2.png]]

