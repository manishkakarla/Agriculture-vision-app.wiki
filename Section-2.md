# Section 2 Code Description

*  The project is divided into two parts: a frontend and a backend that can function almost independently from each other. The backend is used to create a custom PyTorch model that is then converted to a PyTorch Lite model for use in our Android app.

##  Frontend:
### 1.  MainActivity.java:

The driver function of every Android app. It houses buttons, calls, and calls our test images. It checks for permissions, determines the response to clicks, and finally calls our model to determine the prediction of the image it has called.

--screenshot of mainactivity.java
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2i01.png)

### 2.  AbstractCameraXActivity.java:

Our camera driver utility, designed to request permissions for usage and start the camera. This was unused simply because the Android camera doesn’t present 4d channels as our model needs.


--screenshot of AbstractCameraXActivity.java
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2i02.png)

### 3.  ObjectDetectionActivityActivity.java:
Get the image provided by the camera and converts it to a bitmap object. This is then fed through a tensor and provided to PrePostProcessor utility functions, giving us our prediction with the highest level of accuracy.

--screenshot of ObjectDetectionActivity.java
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2i03.png)
### 4.  PrePostProcessor.java:
Detects those bounding boxes that overlap with each other and provides the windows with the highest probability of a correct answer and serves to reduce the number of windows presented on an image (avoid data saturation).

--screenshot of PrepostProcessor.java
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2i04.png)

### 5.  BaseModuleActivity.java:
Monitors, creates, and destroys background threads.

--screenshot of BaseModuleActivity.java
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2i05.png)

### 6.ResultView.java:
Draws a window over the image highlighting the defect and displaying the type of defect detected, using OnDraw.

--screenshot of ResultView.java
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2i06.png)

***
## Backend:

### 1.  setup.py:
Used to download and install the required packages for the project to run. This file isn’t strictly necessary if the interpreter has already been configured for usage per the requirements.txt file. This can be done fairly easily in Anaconda, or alternatively using PyCharm’s own native interpreter.

--screenshot of setup.py
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2ib01.png)
### 2.  mscg.py:
Define the parameters of the MSCG model with the difference being the ResNet model type. This uses the PyTorch nn.Module class, presets the initial layers to that of the se_resnext50_32x4d model, and the corresponding 101 model. Since this project uses a Graph Convolutional Network, we include a method to create GCNs and normalization of said GCN.

--screenshot of mscg.py
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2ib02.png)

### 3.  test_submission.py:
Uses checkpoints to get an accurate prediction of several sample images and apply bounding boxes to the found errors. The model makes a prediction which is compared to the actual answer for the test image provided. This file also provides a Test-Time-Augmentation (tta_real_test) function to apply transformations to test images and averages the result predicted by the ResNet custom model.

--screenshot of test_submission.py
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2ib03.png)

###  4.checkpoint.py:
Loads predefined checkpoints that can be readily replaced and provides helper functions for the test-submission file to use in testing by loading test images.

--screenshot of checkpoint.py
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2ib04.png)

###  5.mobile.py:
Converts the .pth model file to a .ptl format for use in Android applications. Loads the checkpointed model and uses Torch JIT to convert the file. While this was an adequate method to receive model results, we also decided to implement a RESTful version of our app with an AWS, which was done to reduce computation on the mobile device in circumstances that don’t have that computational capacity.

--screenshot of mobile.py
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2ib05.png)

### 6.gpu.py:
Returns information about the GPU usage of the machine, including available memory, available GPUs for training, and current GPU usage statistics.

--screenshot of gpu.py
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2ib06.png)

### 7.validate.py:
Evaluates the predictions of the model given the values provided by a set of ground truth images which supports both train_ files.

--screenshot of validate.py
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2ib07.png)

### 8.config.py:
Configure the parameters of training the model. If required, reduce values of train_batch and val_batch to reduce GPU load at the cost of increased training time. This class allows for resuming training of checkpointed models.

--screenshot of config.py
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2ib08.png)

### 9.dataset.py:
Defines the parameter of the CVPR Agriculture Dataset and provides augmentation/normalization methods for training and validation.

--screenshot of dataset.py
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2ib09.png)

### 10.preprocess.py:
We define the root of the dataset here as a necessary first step, and define the labels as provided by the dataset. This file provides functions for producing and populating the ground truth folder in both training and validation subdirectories.

--screenshot of preprocess.py
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2ib10.png)

### 11.augmentations.py:
Provides helper functions to scale images, read them, perform augmentations on the images as required.

--screenshot of augmentations.py
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2ib11.png)

### 12.train_r50.py/ train_r101.py:
This is the main training function that validates the model and sets up and updates checkpoints. As mentioned before, this file can be avoided in favor of train_r101.py based on the model you’re attempting to use. When running either file, please note that ADAM is used for the first 10 epochs, after which the optimizer must be switched manually to SGD. Thanks to our checkpointing system, the switch is extremely easy and only requires resuming training with the base_optimizer set to SGD. The number of epochs and batch sizes can be modified here quickly to suit your training purposes by modifying train_args.train_batch/train_args.val_batch, and epoch_current when using a partially trained model.

--screenshot of train_r50.py/ train_r101.py
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S2ib12.png)

