# Section 1 - Execution Instructions

## Frontend (Android):

The app can be run like any other Android app. 

* Firstly, Download the source code from [github repository](https://github.com/manishkakarla/Agriculture-vision-app) 

screen shot of github download
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/s1i1.png)
* the source code can be unzipped and the folder opened in Android Studio. 

screenshot of unzipping and android studio working
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S1i02.jpg)
* Download  `.ptl` file from the [Drive link](https://drive.google.com/drive/folders/1CpDdT1PtG2Upi4Acc4Ztfhgy3emjtvbC?usp=sharing) and add it to the assests folder in android application


screenshot of android app assests folder
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S1i03.jpg)


* After opening the app in Android Studio, select a suitable emulator or Android device connected to your local machine, and hit Run.

![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/mscg-demo.gif)

***


## Backend (training)
The structure of the code is shown below and it can be downloaded and run by following the steps shown below.

screen shot of the file directory
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S1i05.png)

* first download the code from the [github repository](https://github.com/henrylao/P3-SemanticSegmentation/tree/feature/major-revamp)


screenshot of the code github
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S1i06.png)

Several modifications must be made to file paths to ensure our program works on your local machine:
1.   In `preprocess.py` under `utils -> data`, change `DATASET_ROOT = '/home/usr/github/mscg-agriculture-dataset/2021/supervised/Agriculture-Vision-2021'` to the current location of your unzipped dataset.
2.   In `model.py` under `utils -> model`, change `filepath = "/home/usr/github/P3-SemanticSegmentation/checkpoints/MSCG-Rx101/Agriculture_NIR-RGB_kf-0-0-reproduce/MSCG-Rx101-epoch_4_loss_1.64719_acc_0.73877_acc-cls_0.47181_mean-iu_0.34377_fwavacc_0.59123_f1_0.48653_lr_0.0001245001.pth"` to the current location of the unzipped project. NOTE: This path is hardcoded to the name of the custom model produced by our team, and your model name will vary. Perform this step after training has been completed and a model produced that you intend to use.
3.  In `config.py` under `utils -> model`, change `root_path = Path("/home/usr/github/P3-SemanticSegmentation")`  to the root path of the project you’ve extracted/downloaded.
4.  In both `train_R101.py` and `train_R50.py`, change `checkpoint_path = "/home/hanz/github/P3-SemanticSegmentation/checkpoints/MSCG-Rx101/Agriculture_NIR-RGB_kf-0-0-reproduce/MSCG-Rx101-epoch_10_loss_1.62912_acc_0.75860_acc-cls_0.54120_mean-iu_0.36020_fwavacc_0.61867_f1_0.50060_lr_0.0001175102.pth"` to your appropriate checkpoint folder.

*  Run `setup.py` to install all required packages for the program to function. This is a one-time function and does not need to be repeated on subsequent trainings. Alternatively, you can use Anaconda to install all packages manually, with the full list being found in `requirements.txt`.

screenshot list of packages to be installed
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S1i07.png)

*  Two models are created by the backend. Either one can be trained and created by simply running the corresponding `.py` file. To create a custom model using the pretrained model `Se_ResNext50_32x4d`, just run `train_R50.py` in PyCharm, or use the python command in CLI. To create a custom model using the pretrained model `Se_ResNext101_32x4d`, simply run `train_R101.py` using the same methods.

screenshot of train_R50,train_R100
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S1i08.png)

*  Training using such a large dataset can take a while for those without dedicated machines, so we’ve provided custom trained models in the checkpoints folder that will be auto-created. 
[Link to the checkpoints](https://drive.google.com/drive/folders/1VMlKCY4NtLPTCBnJ8a0qL_5kwM935woS?usp=sharing)

screenshots of the checkpoints folder
![](https://github.com/manishkakarla/Agriculture-vision-app/blob/master/imag/S1i09.png)
