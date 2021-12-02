# Section 2 Code Description

*  The project is divided into two parts: a frontend and a backend that can function almost independently from each other. The backend is used to create a custom PyTorch model that is then converted to a PyTorch Lite model for use in our Android app.

##  Frontend:
### 1.  MainActivity.java:

The driver function of every Android app. It houses buttons, calls, and calls our test images. It checks for permissions, determines the response to clicks, and finally calls our model to determine the prediction of the image it has called.

--screenshot of mainactivity.java

### 2.  AbstractCameraXActivity.java:

Our camera driver utility, designed to request permissions for usage and start the camera. This was unused simply because the Android camera doesn’t present 4d channels as our model needs.


--screenshot of AbstractCameraXActivity.java

### 3.  ObjectDetectionActivityActivity.java:
Get the image provided by the camera and converts it to a bitmap object. This is then fed through a tensor and provided to PrePostProcessor utility functions, giving us our prediction with the highest level of accuracy.

--screenshot of ObjectDetectionActivity.java
### 4.  PrePostProcessor.java:
Detects those bounding boxes that overlap with each other and provides the windows with the highest probability of a correct answer and serves to reduce the number of windows presented on an image (avoid data saturation).

--screenshot of PrepostProcessor.java

### 5.  BaseModuleActivity.java:
Monitors, creates, and destroys background threads.

--screenshot of BaseModuleActivity.java

### 6.ResultView.java:
Draws a window over the image highlighting the defect and displaying the type of defect detected, using OnDraw.

--screenshot of ResultView.java

***
## Backend:

### 1.  setup.py:
Used to download and install the required packages for the project to run. This file isn’t strictly necessary if the interpreter has already been configured for usage per the requirements.txt file. This can be done fairly easily in Anaconda, or alternatively using PyCharm’s own native interpreter.

--screenshot of setup.py
### 2.  mscg.py:
Define the parameters of the MSCG model with the difference being the ResNet model type. This uses the PyTorch nn.Module class, presets the initial layers to that of the se_resnext50_32x4d model, and the corresponding 101 model. Since this project uses a Graph Convolutional Network, we include a method to create GCNs and normalization of said GCN.

--screenshot of mscg.py
