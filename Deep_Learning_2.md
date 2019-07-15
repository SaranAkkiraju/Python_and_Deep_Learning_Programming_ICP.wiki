# Objective
* Using the history object in the source code, plot the loss and accuracy for both training data and validation data. (try to analyze if the model had the overfitting or not?)
* Plot one of the images in the test data, and then do inferencing to check what the prediction of the fitted model on that single image in the test data
* We had used 2 hidden layers and relu activation. Try to change the number of hidden layers and the activation to tanh or sigmoid and see what happens

## Importing the necessary Libraries
![C1](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP9/Documentation/C1.PNG)

## Reading Data
![C2](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP9/Documentation/C2.PNG)

![O1](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP9/Documentation/O1.PNG)

* Splitting the MINST dataset into both training and test data.
* Outputting the training image

## Scaling the data
![C3](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP9/Documentation/C3.PNG)

Converting image of shape 28*28 to 784 dimensional and it is fed in to the network as a single feature.This is done both 
for the training and test data

## Data Pre-Processing
![C4](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP9/Documentation/C4.PNG)

* Converting the data to float.
* Scaling the data to make sure that each is in the range between 0 and 1.
* Converting the train and test labels to categorical variables.


## Modelling and adding layers to the model.
![C5](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP9/Documentation/C5.PNG)

* Initializing the deep learning sequential model.
* Initial layer is activation: Relu and No of neurons are 512
* 2nd activation layer - Relu , No of neurons are 512
* 3rd layer - both Tanh and sigmoid. sigmoid with No of neurons 512 gives better results
* final layer is softmax layer and No of neurons are 10.
* Loss function used is categorical_crossentropy, metric used is accuracy, batch size is 256 and no of epochs is 20
Accuracy is 98.12

## accuracy

![C6](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP9/Documentation/C6.PNG)

![O2](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP9/Documentation/O2.PNG)

## Loss

![C7](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP9/Documentation/C7.PNG)

![O3](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP9/Documentation/O3.PNG)

## Image and verification

![C8](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP9/Documentation/C8.PNG)

![O4](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP9/Documentation/O4.PNG)

Plot one of the image in the test data, and then do inferencing to check what the prediction of the fitted model on that single image in the test data

## Bonus

### Modelling deep learning model without scaling.

Converting the train and test labels to categorical variables.
Initializing the deep learning sequential model.
Initial layer is activation: Relu and No of neurons are 512
For the second activation layer is also Relu and No of neurons are 512
Fro the 3rd layer added a new function which iterates for both Tanh and sigmoid. By seeing the accuracy for both the activation layers. We would take one of the activation layer. Here the best one is sigmoid and No of neurons is 512
final layer is softmax layer to generate the predicted outputs and No of neurons are 10.
Loss function used is categorical_crossentropy, metric used is accuracy, batch size is 256 and no of epochs is 20
Accuracy is 97
