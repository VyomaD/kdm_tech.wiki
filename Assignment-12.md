# Assignment Lab_12
## Question: What you learned in this ICP?
Description:
I have learnt about texxt generator using LSTM model and also worked on TESLA Stock Price model

## Question: Screenshot of the GitHub repository for ICP_lab 12
![GithubRepo](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/githubAssign12.png)

## Question: ICP description what was the task you were performing.
#### TASK 1 - TextGenerator LSTM Model

1. Import all libraries

![importingLibraries](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/1.%20ImportLibrary.png)

2. Verifiaction of the Data

![DataVerification](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/2.%20dataverification.png)

3. Declare a function and start loading in our text data and doing some preprocessing of the data.

![FunctionDeclaration](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/3.FunctionDeclaration.png)

4. As neural network works with numbers, we have converted all characters in our input into numbers and then sorting the list of these data and then use enumerate function to get numbers which represents the characters.

![SortedList](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/4.%20sortedList.png)

5. Store the length of all inputs and total length of our set of characters in a variable. 

![TotalCharactersAndVocabs](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/5.%20TotalCharactersandVocab.png)

6. Using For Loop convert the characters into numbers and this will create a bunch of sequences where each sequence starts with next character in the input data.

![ConvertCharToNumbers](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/6.convertCharToNumbers.png)

7. Getting count of total sequences and use one-hot encoding.

![patternEncoding](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/7.%20patternEncoding.png)

8. Creating LSTM model and specify the kind of model and later add our first layer, dropout layers, and densley connect layer that will give output a probability about what the next character in the sequence will be:

![CreatingLSTMModel](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/8.CreatingLSTMModel.png)

9. Train and compile the model.

![TrainingModel](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/9.TrainingModel.png)

10. Define a dictionary that will convert the output back into numbers.

![RevertBackIntoNumbers](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/10.RevertBackintoNumbers.png)

11. Predict the pattern in the model.

![patternPrediction](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/11.%20PatternPrediction.png)


#### TASK 2 - TESLA STOCK PRICE PREDICTION EXAMPLE USING LSTM MODEL

1. Build a multi-layer LSTM recurrent neural network to predict the last value of a sequence of values i.e. the TESLA stock price in this example. Let’s load the data and inspect them.

![importTeslaDataset](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/12.%20importTeslaData.png)

2. The next step is to split the data into training and test sets to avoid overfitting and to be able to investigate the generalization ability of our model.

The target value to be predicted is going to be the “Close” stock price value.

Normalization is a good idea before model fitting, since this will boost the performance.

Input features with time lag of 1 day (lag 1):

![DatasetScaling](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/13.%20datasetScaling.png)

3. We will build the LSTM with 50 neurons and 4 hidden layers. Finally, we will assign 1 neuron in the output layer for predicting the normalized stock price. 

And I have used Adam stochastic gradient descent optimizer.

![BuildingModel](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/14.%20buildingModel.png)

4. Prepare test data and make prediction using test data.

![inversePrediction](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/16.%20inversePrediction.png)

5. Prediction Stock 2020

![PredictionStock2020](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/16.%20predictionStock2020.png)

6. Visualize the Results

![VisualizeResult](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/17.%20VisualizeResult.png)

7.Results:
Using a lag of 1 (i.e step of one day) 

![TeslaStockGraph](https://github.com/VyomaD/kdm_tech/blob/main/ICP_12/documention/screenshots/18.%20GraphTeslaStock.png)


## Question: Challenges that you faced.
No challenges Faced during this ICP

## Question: Video link YouTube. Include the video (url of your YouTube video) of all the tasks that you have performed in the wiki page.
https://www.youtube.com/watch?v=qPvJzM8cruk