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


## Task 1 : Change the train/test ratio and compare your findings with original train/test split (70/30). Explain why you are observing these changes (if any).
![TS30,Random42](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/20.%20TTRatio0.30-42.png)
![TS30,Random10](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/21.%20TTRatio0.30-10.png)
![TS70,Randeom10](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/22.%20TTRatio0.70-10.png)
![TS10,Random10](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/23.%20TTRatio0.10-10.png)
![TS90,Random42](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/24.%20TTRatio0.90-42.png)


## Task 2 : Change the number of layers in model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings.
![modellayer1](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/25.%20ModelLayers1.png)
![Modellayer2](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/26.%20ModelLayer2.png)
![modellayer3](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/27.%20modelLayer3.png)
![modellayer4](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/28.%20modelLayer4.png)


## Task 3 : Change the dropout ratio in the model and compare results with original configuration (drop out =0.5). Explain any observed changes.
![dropout1](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/29.%20Dropout1.png)

## Task 4 : Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model. 
![changingNeuralSamples](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/30.%20ChangingNeuralSample.png)
![dataPreprocessngfor3500](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/31.%20textPReprocessingFor3500.png)
![Visualize3500](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/32.%20visualizeReviewfor3500.png)
![trainTestSplit](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/33.%20trainTestSplit.png)
![VectorizationFor3500](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/34.%20vectorfor3500.png)

## Task 5 : Change the batch size and report the difference in model performance if any. 
![BatchValue64](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/36.%20batchValue64.png)
![TestAccuracy](https://github.com/VyomaD/kdm_tech/blob/main/ICP_Lab10/documentation/screenshots/37.%20Testaccuracy.png)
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
