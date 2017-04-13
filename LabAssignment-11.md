**1.TensorFlowProgramming:**
**Write a TensorFlow program for the following Task. a.Generate captions for your own dataset that is not covered in class tutorial using the model provided.b.Generate 4 captions for each image. (Beam Search k=4)In the Wiki Page, include a brief description of your dataset and your approach/results for this task.**

In this I have generated captions for the images. To generate the captions I have first considered a dataset and obtained individual captions for these images by training with the dataset considered and then we are using this training data to generate captions for our dataset.

For a particular image we can generate as many captions as possible with the help of Beam variable. Here I have generated 4 captions for each and every image. Each caption consists of a score which tells us about the relation of the caption to that image.

**Program:**
This the program that generates captions.

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/Program.PNG]]

**Captions Generated:**
This is the output that is generated when we run the above program.

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/Caption.PNG]]

**Captions For Images:**
These are the captions generated for different images

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/img1.PNG]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/img2.PNG]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/img3.PNG]]

**2.Web based Q and A**
**a.Develop a web based question and answering system similar to that covered in class.**
**b.Develop Q & A that is related to your project.**

This is the web application that enables the interaction between human and the program using Google Conversation API.For this I have written a tensorflow program that detects the type of image in deployed that program in Heroku. Then we link the heroku app to the Web Application using Web Simulator. When we query a particular image through Web Simulator the input from web simulator is passed to Heroku where the images are identified and returned back to Web Application where we can view the images that we have queried.

**ClientApp:**

This is the program that connects client to the server.

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/Q%26A/clientApp.png]]

**Heroku:**

Deploying the application in heroku.

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/Q%26A/heroku.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-5/Documentation/Screenshots/VideoAnnotsation/heroku.PNG]]

**Intents:**

These are the intents created in API.AI

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/Q%26A/Intents.png]]

**Output:**
The web application is connected to the tensorflow application running in the heroku and then the images are analyzed and sent back to the web application.

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/Q%26A/WebSimulator1.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/Q%26A/image1.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/Q%26A/WebSimulator2.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/Q%26A/image2.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/Q%26A/WebSimulator3.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/Q%26A/image3.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/Q%26A/WebSimulator4.png]]

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-11/Documentation/Screenshots/Q%26A/image4.png]]