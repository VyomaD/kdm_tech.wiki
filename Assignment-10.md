# Lab_10 Sentiment Analysis
## Question: What you learned in this ICP?
Description:
I have learnt about evaluating different parameters based on training dataset. 
Higher the number of training percentage value , more test accuracy data we get from it.
All the hyperparameters works diffrently and generates diffrent test accuracy data. 

## Question: Screenshot of the GitHub repository for ICP_lab 10
![GitHubRepo](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/githubRepo.png)

## Question: ICP description what was the task you were performing.
Assignment 10 Running Source Code
1. Import all the libraries
![ImportLibraries](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/1.%20ImportLibraries.png)
2. Download the datasets
![DownloadDatasets](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/2.%20download%20Dataset.png)
3. Read the Dataframe from CSV
![ReadDataframe](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/3.%20readDatafrom%20CSV.png)
4. Drop Columns
![DropColumns](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/4.%20dropColumns.png)
5. Calcuate the Polarity
![CalculatePolarity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/5.%20calculatePolarity.png)
6. Plot the Rating Graph
![PlotRatingGraph](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/6.%20plotRatingGraph.png)
7. Count the values of Polarity
![PolarityCount](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/7.%20PolarityCount.png)
8. Data Preprocessing
![DataPreprocessing](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/8.%20Dataprocessing.png)
9. Sample Dataset Datframe
![SampleDataset](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/9.%20sampleDatasetDF.png)
10. Text Preprocessing
![TextPreprocessing](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/10.%20textpreprocessing.png)
12. Visualize the Review Data
![VisualizeReview](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/11.%20visulaizereview.png)
13. Hot Encoding
![hotEncoding](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/12.%20hotEncoding.png)
14. Train Test Split Model
![trainTestSplit](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/13.%20traintestslpit.png)
15. Vectorization
![Vectorization](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/14.%20vectorization.png)
16. Frequency values prediction
![frequency](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/15.%20frequency.png)

## Task 1 : Change the train/test ratio and compare your findings with original train/test split (70/30). Explain why you are observing these changes (if any).
## Train Test Split Model changes based on Test_size ratio and Random shuffle values 
1. Train/Test Ratio (70/30) with random value (50)
![original](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/17.%20originalConfig.png)
2. Train/Test Ratio (90/10) with random value (50)
![90/10](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/18.%20TrainTestSplit(90-10).png)
![90/10Accuracy](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/19.%20TrainTestSplit(90-10)-accuracy.png)
3. Train/Test Ratio (40/60) with random value (50)
![40/60](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/20.%20TrainTestSplit(40-60).png)
![40/60Accuracy](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/21.%20TrainTestSplit(40-60)-accuracy.png)

As shown above - 
Accuracy for 90/10 95.04% which is more than the accuracy for original data. 
Increase in training data improves accuracy as the model generalizes better with more data. And reducing the training data decreases the accuracy.

## Task 2 : Change the number of layers in model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings.
Change of values of Different layers in model
1. Model layer 1 - with layer unit value 12673, 4000, 500, 3
![originalModel](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/25.%20ModelLayers1.png)
2. Model layer 2 - with layer unit value 12673, 8000, 4000, 500 , 3 
Adding layer 8000 from the original data layer
![AddingLayer8000](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/22.%20AddingLayer.png)
3. 2. Model layer 3 - with layer unit value 12673, 500 , 3 
dropping layer 4000 from the original data layer
![DroppingLayer4000](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/23.%20droppinglayer4000.png)

As shown above - 
Adding and dropping did not change the result in testing. there are minor differences in the accuracy.

## Task 3 : Change the dropout ratio in the model and compare results with original configuration (drop out =0.5). Explain any observed changes.
Change of values of dropout ratio in model
1. Orignal dropout value of 0.5
![Orignal0.5](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/24.%20DrooutRatio-0.5.png)
2. drop out value of dropout changes to 0.2
3. drop out value changed to 0.8
![dropout0.8](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/40.%20Dropout0.8.png)

As shown above -
Dropout value to 0.2 reduces the accuracy level down 63.58%.
Lower dropout reduces the level of accuracy  with decrease in training time and higher dropout increases the level with increase in training time. 

## Task 4 : Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model. 
Changing the Sample values of negative and neutral
1. Changing the value to 3500 in place of 8000
![changesample3500](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/30.%20ChangingNeuralSample.png)
2. Pre-Process the data
![textpreprocessingfor3500](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/31.%20textPReprocessingFor3500.png)
3. Visualize review
![visualizeValue](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/32.%20visualizeReviewfor3500.png)
4. Vectorization of the sample value 3500
![vectorization](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/34.%20vectorfor3500.png)

As shown above -
Test accuracy for sample 3500 is 84.93% as compared to original, which is slighly lower than the original.


## Task 5 : Change the batch size and report the difference in model performance if any. 
1.  Changing the batch value to size 64
![changeinBatchSize64](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/24.%20batchSize64.png)

As shown above - 
Change in batch size value to 64 is almost near to the orignal test accuracy.


## Task 6 : Report all the changes into a tabular form for easy comparison.
Tabular format for Comaprision of different hyper parameters.
![TabularFormat](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots1/comaprisionTable.png)

Conclusion:
Best accuracy is possible when training data is larger.


## Question: Challenges that you faced.
No challenges Faced during this ICP

## Question: Video link YouTube. Include the video (url of your YouTube video) of all the tasks that you have performed in the wiki page.
https://www.youtube.com/watch?v=IE-59SzEzH8
