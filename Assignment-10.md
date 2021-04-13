# Lab_10 Sentiment Analysis
## Question: What you learned in this ICP?
Description:


## Question: Screenshot of the GitHub repository for ICP_lab 10
![GitHubRepo](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/githubRepo.png)

## Question: ICP description what was the task you were performing.
Assignment 10 Running Source Code
1. Import all the libraries
![ImportLibraries](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/1.%20ImportLibraries.png)
2. Download the datasets
![DownloadDatasets](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/2.%20download%20Dataset.png)
3. Read the Dataframe from CSV
![ReadDataframe](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/3.%20readDatafrom%20CSV.png)
4. Drop Columns
![DropColumns](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/4.%20dropColumns.png)
5. Calcuate the Polarity
![CalculatePolarity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/5.%20calculatePolarity.png)
6. Plot the Rating Graph
![PlotRatingGraph](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/6.%20plotRatingGraph.png)
7. Count the values of Polarity
![PolarityCount](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/7.%20PolarityCount.png)
8. Data Preprocessing
![DataPreprocessing](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/8.%20Dataprocessing.png)
9. Sample Dataset Datframe
![SampleDataset](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/9.%20sampleDatasetDF.png)
10. Text Preprocessing
![TextPreprocessing](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/10.%20textpreprocessing.png)
12. Visualize the Review Data
![VisualizeReview](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/11.%20visulaizereview.png)
13. Hot Encoding
![hotEncoding](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/12.%20hotEncoding.png)
14. Train Test Split Model
![trainTestSplit](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/13.%20traintestslpit.png)
15. Vectorization
![Vectorization](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/14.%20vectorization.png)
16. Frequency values prediction
![frequency](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/15.%20frequency.png)
17. Training Model
![traningModel](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/16.%20build%20the%20model.png)
18. Fit and Evaluate the Model
![fitAndEvaluate](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/16.%20fitandEvaluate.png)
19. Model Prediction
![ModelPrediction](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/17.%20modelPrediction.png)


## Task 1 : Change the train/test ratio and compare your findings with original train/test split (70/30). Explain why you are observing these changes (if any).
## Train Test Split Model changes based on Test_size ratio and Random shuffle values 
1. Train/Test Ratio (70/30) with random value (42)
![TS30,Random42](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/20.%20TTRatio0.30-42.png)
2. Train/Test Ratio (70/30) with random value (10)
![TS30,Random10](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/21.%20TTRatio0.30-10.png)
3. Train/Test Ratio (30/70) with random value (10)
![TS70,Randeom10](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/22.%20TTRatio0.70-10.png)
4. Train/Test Ratio (90/10) with random value (10)
![TS10,Random10](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/23.%20TTRatio0.10-10.png)
5. Train/Test Ratio (10/90) with random value (42)
![TS90,Random42](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/24.%20TTRatio0.90-42.png)


## Task 2 : Change the number of layers in model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings.
Change of values of Different layers in model
1. Model layer 1 - with layer unit value 12673, 4000, 500, 3
![modellayer1](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/25.%20ModelLayers1.png)
2. Model layer 2 - with layer unit value 12673, 8500, 4000, 1200, 500 , 3 
![Modellayer2](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/26.%20ModelLayer2.png)


## Task 3 : Change the dropout ratio in the model and compare results with original configuration (drop out =0.5). Explain any observed changes.
Change of values of dropout ratio in model
remove the value from Model layer 2, Dropping out value 4000 in the model
![dropout1](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/29.%20Dropout1.png)

## Task 4 : Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model. 
Changing the Sample values of negative and neutral
1. Changing the value to 3500 in place of 8000
![changingNeuralSamples](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/30.%20ChangingNeuralSample.png)
2. Pre-Process the data
![dataPreprocessngfor3500](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/31.%20textPReprocessingFor3500.png)
3. Visualize review
![Visualize3500](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/32.%20visualizeReviewfor3500.png)
4. Train Test Split
![trainTestSplit](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/33.%20trainTestSplit.png)
5. Vectorization of the sample value 3500
![VectorizationFor3500](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/34.%20vectorfor3500.png)

## Task 5 : Change the batch size and report the difference in model performance if any. 
1.  Changing the batch value to size 64
![BatchValue64](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/36.%20batchValue64.png)
2. Test Accuracy of batch value 64
![TestAccuracy](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/37.%20Testaccuracy.png)
3. Model Evaluation
![modelEvaluation](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/38.%20modelEvaluation.png)


## Task 6 : Report all the changes into a tabular form for easy comparison.


## Question: Challenges that you faced.
No challenges Faced during this ICP

## Question: Screen shots that show the successful execution of each required step of your code.
![ImportLibraries](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/1.%20ImportLibraries.png)
![DownloadDatasets](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/2.%20download%20Dataset.png)
![ReadDataframe](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/3.%20readDatafrom%20CSV.png)
![DropColumns](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/4.%20dropColumns.png)
![CalculatePolarity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/5.%20calculatePolarity.png)
![PlotRatingGraph](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/6.%20plotRatingGraph.png)
![PolarityCount](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/7.%20PolarityCount.png)
![DataPreprocessing](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/8.%20Dataprocessing.png)
![SampleDataset](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/9.%20sampleDatasetDF.png)
![TextPreprocessing](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/10.%20textpreprocessing.png)
![VisualizeReview](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/11.%20visulaizereview.png)
![hotEncoding](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/12.%20hotEncoding.png)
![trainTestSplit](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/13.%20traintestslpit.png)
![Vectorization](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/14.%20vectorization.png)
![frequency](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/15.%20frequency.png)
![traningModel](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/16.%20build%20the%20model.png)
![fitAndEvaluate](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/16.%20fitandEvaluate.png)
![ModelPrediction](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/17.%20modelPrediction.png)
![TS30,Random42](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/20.%20TTRatio0.30-42.png)
![TS30,Random10](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/21.%20TTRatio0.30-10.png)
![TS70,Randeom10](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/22.%20TTRatio0.70-10.png)
![TS10,Random10](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/23.%20TTRatio0.10-10.png)
![TS90,Random42](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/24.%20TTRatio0.90-42.png)
![modellayer1](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/25.%20ModelLayers1.png)
![Modellayer2](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/26.%20ModelLayer2.png)
![modellayer3](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/27.%20modelLayer3.png)
![modellayer4](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/28.%20modelLayer4.png)
![dropout1](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/29.%20Dropout1.png)
![changingNeuralSamples](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/30.%20ChangingNeuralSample.png)
![dataPreprocessngfor3500](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/31.%20textPReprocessingFor3500.png)
![Visualize3500](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/32.%20visualizeReviewfor3500.png)
![trainTestSplit](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/33.%20trainTestSplit.png)
![VectorizationFor3500](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/34.%20vectorfor3500.png)
![BatchValue64](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/36.%20batchValue64.png)
![TestAccuracy](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/37.%20Testaccuracy.png)
![modelEvaluation](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/38.%20modelEvaluation.png)


## Question: Video link YouTube. Include the video (url of your YouTube video) of all the tasks that you have performed in the wiki page.
