# Objective
1. Save the model and use the saved model to predict on new text data
1. Apply GridSearchCV on the source code provided in the class
1. Apply the code on spam data set available in the source code (text classification on the spam.csvdata set)

## Importing Libraries- Keras, Sklearn and numpy.
![C1](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Code1.PNG)

## Data Reading
![C2](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Code2.PNG)
* Reading the CSV as a pandas data frame.
* Having only necessary two columns in the data frame.

## Data Preprocessing
![C3](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Code3.PNG)
* Replacing the special characters and rt in the text data with empty space
* Maximum features taken is 2000.
* Converting the text data into lower case
* Used the tokenizer API and performed fit to text and text to sequence methods on the text data.
* No of neurons and embedded dimensions are 128 and 196

## Model creation
![C4](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Code4.PNG)
* Initialized the sequential layer
* Added the embedded layer, dropout is 0.2 and output layer is softmax
* Loss used is categorical_crossentropy, the optimizer is Adam and Metics is accuracy.
* Converting the categorical Y data to the numerical format and split it into test and train data
* Initialized the tensor board and finding the accuracy, loss, and tensorboard graphs.


## Model execution
![C5](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Code5.PNG)
Batch size used is 32 and called the model
Fit on the train data, no of epochs used is 7 and callback is tensorboard
performed evaluate to calculate the accuracy and loss values
![O1](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Out1.PNG)

## Grid Search CV
![C6](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Code6.PNG)
* Used the grid search CV to find out the best hyperparameters to train the model.
* Batch sizes are taken are 32 and 64. No of epochs used is 1 and 2.
* Initialized the Grid Search Model with the above parameters while fitting the model on the train data.
* Best parameters chosen are batch_size 64, epochs 2
* So found the accuracy for the tuned parameters


## Save and Load Model
![C7](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Code7.PNG)
![C8](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Code8.PNG)
* Using the pickle, saved the trained model as .pkl file.
* Loaded the .pkl file and performed evaluating on it
![O2](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Out2.PNG)

## Predicting the sentiment value on the new test string.
![C9](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Code9.PNG)
Taking the string and converting into pandas column.
Performing the preprocessing which is converting the text data into lower case and removing the special characters.
Converting the preprocessed text into the numerical format, which is used the tokenizer API and performed fit to text and text to sequence methods on the text data
we see that the predicted value is negative


# Bonus points : Tensorboard loss and accuracy
![O5](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Out5.PNG)

### Performing on SPAM data set

## Data Reading
![C10](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Code10.PNG)
* Reading the CSV as a pandas data frame.
* Having only necessary two columns in the data frame.


## Data Preprocessing
![C11](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Code11.PNG)
* Converting the text data into lower case
* Replacing the special characters in the text data with empty space
* Maximum features taken is 2000.
* Used the tokenizer API and performed fit to text and text to sequence methods on the text data.
* No of neurons and embedded dimensions are 128 and 196

## Model Creation and execution
![C12](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Code12.PNG)
* Initialized the sequential layer
* Added the embedded layer, dropout is 0.2 and output layer is softmax
* Loss used is categorical_crossentropy, the optimizer is Adam and Metics is accuracy.
* Converting the categorical Y data to the numerical format and split it into test and train data.
* Batch size used is 32 and called the model
* Fit on the train data, no of epochs used is 2

## Model Evalution
![C13](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Code13.PNG)
* performed evaluate to calculate the accuracy and loss values
![O5](https://github.com/SaranAkkiraju/Python_and_Deep_Learning_Programming_ICP/blob/master/ICP12/Documentation/Out5.PNG)
