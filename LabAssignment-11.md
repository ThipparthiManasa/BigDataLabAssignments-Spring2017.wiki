**1.TensorFlowProgramming:**
**Write a TensorFlow program for the following Task. a.Generate captions for your own dataset that is not covered in class tutorial using the model provided.b.Generate 4 captions for each image. (Beam Search k=4)In the Wiki Page, include a brief description of your dataset and your approach/results for this task.**

The objective of this assignment is to generate captions for our images. For this we are considering a dataset and training the images and obtaining the individual captions out of these images. We are then using this data to generate captions to our dataset.

And for an image we can generate as many captions as possible with the help of a variable called Beam variable. Here as per the guidelines we are generating 4 different captions for every image considered. Each caption consists of a score which tells us about the realtion of the caption to that image.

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

This section deals with the interaction of human and the program using the Google Conversation API. This can be achieved by uploading the image classification tensorflow project to heroku and linking it with the web based UI. This way when we ask for a certain class of images the image is then queried in the tensorflow application and then the corresponding images are displayed in the Web UI.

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