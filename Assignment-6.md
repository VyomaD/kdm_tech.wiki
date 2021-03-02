## Question: What you learned in this ICP?
Description:
I have learnt about installing pyLDAvis, downloaded package stopwords, read the csv file with amazon reviews, Function to clean text-remove punctuations, lowercase text, function to stem words, cleaning tokenize, Create a Gensim dictionary from the tokenized data using LDA, Creating term dictionary of corpus, where each unique term is assigned an index, Filter terms which occurs in less than 1 review and more than 80% of the reviews, convert the dictionary to a bag of words corpus,Studying and analyzing 3 hyperparameters and comparing each topics by changing values, I have used LDA with num_topics=10, alpha=0.05, eta=0.61, num_words=5 , Compute Coherence Score for num_topics=10, alpha=0.05, eta=0.61, num_words=5, finding the similarity of the first review with topics for num_topics=10, alpha=0.05, eta=0.61, num_words=5, visualizing topics for alpha='auto', eta=0.61 for best result.

## Question: Screenshot of the GitHub repository for ICP_lab 6
![ScreenshotGithub](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/kdm_tech_ICP_lab.png)

## Question: ICP description what was the task you were performing.
![Installing PYLDAvis](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/1.%20InstallPyLDAviz.png)
![ReadingCSV](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/2.%20ReadingCSVFile.png)
![DefineStopwords](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/3.%20defineStopwords.png)
![GensimLDA](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/4.%20GensimLDA.png)
![Alpha=auto](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/5.%20LDAwithAplha%3Dauto.png)
![Oalpha=auto](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/6.%20LDAwithAplha%3DautoOutput.png)
![CoAlpha=auto](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/7.%20AlphaautoCO.png)
![Alpha=auto-vis](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/8.%20AlphaautoCO-Viz.png)

# TASK 2
Pick 3 hyperparameters and change their values (you may need to find the allowable values for those hyper parameters). Note once you picked the 3 hyperparameters you need to use them for all the other runs but only need to change the values. b.Find the coherence score and record it.c.show your pyLDAvis visualization.

## Alpha=0.01,eta=0.61
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/9.%20LDA_with_alpha%3D0.01%2Ceta%3D0.61.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/10.%20LDA_with_alpha%3D0.01%2Ceta%3D0.61%2COutput.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/11.%20alpha%3D0.01%2Ceta%3D0.61%2CC0%3D0.34.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/12.%20alpha%3D0.01%2Ceta%3D0.61%2CCO-Viz.png)

## Alpha=1,eta=0
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/13.%20LDA_with_alpha%3D1%2Ceta%3D0.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/14.%20LDA_with_alpha%3D1%2Ceta%3D0%2COutput.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/15.%20alpha%3D1%2Ceta%3D0%2CC0%3D0.37.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/16.%20alpha%3D1%2Ceta%3D0%2CCO-Viz.png)

## Alpha=1,eta=0.3
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/17.%20LDA_with_alpha%3D1%2Ceta%3D0.3.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/18.%20LDA_with_alpha%3D1%2Ceta%3D0.3%2COutput.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/19.%20alpha%3D1%2Ceta%3D0.3%2CC0%3D0.426.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/20.%20alpha%3D1%2Ceta%3D0.3%2CCO-Viz.png)

## Alpha=0.01,eta=0.61 AND NUM_TOPICS=10
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/21.%20LDA_with_num_topics%3D10%2Calpha%3D0.01%2Ceta%3D0.61.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/22.%20LDA_with_num_topics%3D10%2Calpha%3D0.01%2Ceta%3D0.61%2COutput.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/23.%20num_topic%3D10%2Calpha%3D0.01%2Ceta%3D0.61%2CC0%3D0.397.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/24.%20num_topics%3D10%2Calpha%3D0.01%2Ceta%3D0.61%2CCO-Viz.png)

## Alpha=0.05,eta=0.61 AND NUM_TOPICS=10
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/25.%20LDA_with_num_topics%3D10%2Calpha%3D0.05%2Ceta%3D0.61.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/26.%20LDA_with_num_topics%3D10%2Calpha%3D0.05%2Ceta%3D0.61%2COutput.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/27.%20num_topic%3D10%2Calpha%3D0.05%2Ceta%3D0.61%2CC0%3D0.424.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/28.%20num_topics%3D10%2Calpha%3D0.05%2Ceta%3D0.61%2CCO-Viz.png)

## Alpha=0.01,eta=0 AND NUM_TOPICS=10
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/29.%20LDA_with_num_topics%3D10%2Calpha%3D0.01%2Ceta%3D0.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/30.%20LDA_with_num_topics%3D10%2Calpha%3D0.01%2Ceta%3D0%2COutput.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/31.%20num_topic%3D10%2Calpha%3D0.01%2Ceta%3D0%2CC0%3D0.335.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/32.%20num_topics%3D10%2Calpha%3D0.01%2Ceta%3D0%2CCO-Viz.png)


## Alpha=1,eta=0.3 AND NUM_TOPICS=10
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/33.%20LDA_with_num_topics%3D10%2Calpha%3D1%2Ceta%3D0.3.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/34.%20LDA_with_num_topics%3D10%2Calpha%3D1%2Ceta%3D0.3%2COutput.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/35.%20num_topic%3D10%2Calpha%3D1%2Ceta%3D0.3%2CC0%3D0.390.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/36.%20num_topics%3D10%2Calpha%3D1%2Ceta%3D0.3%2CCO-Viz.png)

## Alpha=1,eta=0 AND NUM_TOPICS=10
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/37.%20LDA_with_num_topics%3D10%2Calpha%3D1%2Ceta%3D0.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/38.%20LDA_with_num_topics%3D10%2Calpha%3D1%2Ceta%3D0%2COutput.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/39.%20num_topic%3D10%2Calpha%3D1%2Ceta%3D0%2CC0%3D0.377.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/40.%20num_topics%3D10%2Calpha%3D1%2Ceta%3D0%2CCO-Viz.png)


## Alpha=5,eta=0.61 AND NUM_TOPICS=10
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/41.%20LDA_with_num_topics%3D10%2Calpha%3D5%2Ceta%3D0.61.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/42.%20LDA_with_num_topics%3D10%2Calpha%3D5%2Ceta%3D0.61%2COutput.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/43.%20num_topic%3D10%2Calpha%3D5%2Ceta%3D0.61%2CC0%3D0.314.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/44.%20num_topics%3D10%2Calpha%3D5%2Ceta%3D0.61%2CCO-Viz.png)


## Alpha=5,eta=0.1 AND NUM_TOPICS=10
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/45.%20LDA_with_num_topics%3D10%2Calpha%3D5%2Ceta%3D0.1.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/46.%20LDA_with_num_topics%3D10%2Calpha%3D5%2Ceta%3D0.1%2COutput.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/47.%20num_topic%3D10%2Calpha%3D5%2Ceta%3D0.1%2CC0%3D0.333.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/48.%20num_topics%3D10%2Calpha%3D5%2Ceta%3D0.1%2CCO-Viz.png)


## Alpha=3,eta=0.1 AND NUM_TOPICS=10
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/49.%20LDA_with_num_topics%3D10%2Calpha%3D3%2Ceta%3D0.1.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/50.%20LDA_with_num_topics%3D10%2Calpha%3D3%2Ceta%3D0.1%2COutput.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/51.%20num_topic%3D10%2Calpha%3D3%2Ceta%3D0.1%2CC0%3D0.326.png)
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/52.%20num_topics%3D10%2Calpha%3D3%2Ceta%3D0.1%2CCO-Viz.png)


# TASK 3
Write down thecoherence scores, the 3 hyperparameters and their values, and compare them with each other and with the base line source code values (coherence score = 0.423).


1. corpus, num_topics = 10, id2word=dictionary, passes=7, alpha=0.01, eta=0.61
Coherence score - 0.34
2. corpus, num_topics = 10, id2word=dictionary, passes=7, alpha=0.05, eta=0.61
Coherence score - 0.37
3. corpus, num_topics = 10, id2word=dictionary, passes=7, alpha=0.01, eta=0
Coherence score - 0.426
4. corpus, num_topics = 10, id2word=dictionary, passes=7, alpha=1, eta=0.3
Coherence score - 0.397
5. corpus, num_topics = 10, id2word=dictionary, passes=7, alpha=1, eta=0
Coherence score - 0.424
6. corpus, num_topics = 10, id2word=dictionary, passes=7, alpha=5, eta=0.61
Coherence score - 0.335
7. corpus, num_topics = 10, id2word=dictionary, passes=7, alpha=5, eta=0.61
Coherence score - 0.390
8. corpus, num_topics = 10, id2word=dictionary, passes=7, alpha=3, eta=0.1
Coherence score - 0.377

## Comparing above coherence score, the best topic-based LDA model using 3 parameters (alpha=0.05, eta=0.61, num_topics=10):
is with coherence score = 0.426
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/20.%20alpha%3D1%2Ceta%3D0.3%2CCO-Viz.png)
is with coherence score = 0.424
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/28.%20num_topics%3D10%2Calpha%3D0.05%2Ceta%3D0.61%2CCO-Viz.png)

# Task 4
Justify your selection of 3 hyperparameters and their respective values in each of these runs. 
alpha and theta hyperparameters are required by LDA. The alpha controls the mixture of topics for any given document.
When the value of alpha is <1: The documents will likely have less of a mixture of topics. 
When the value of alpha is >1: The documents will likely have more of a mixture of topics.

# Task 5
In your opinion, for each of these 3 hyperparameters what is the best value and why ?  
The best value for me is ass follows
corpus, num_topics = 10, id2word=dictionary, passes=7, alpha=0.05, eta=0.61
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/20.%20alpha%3D1%2Ceta%3D0.3%2CCO-Viz.png)

I assigned 10 topics, after 7 passes. I got 5 main topics, as I went into each topic, majrity of my words do relate toone character.

For example, in the topic 2, I saw echo, and the similars words founds was alexa, sound speaker.
So to have the matching similarity i assigned alpha value as 0.05 and theta value as 0.61 to avail the best model.
![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/20.%20alpha%3D1%2Ceta%3D0.3%2CCO-Viz.png)


## Question: Challenges that you faced.
No challenges faced.

## Question: Screen shots that show the successful execution of each required step of your code.
All the topics are not overlaping , so the model is best one

![](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab6/documentation/screenshots/20.%20alpha%3D1%2Ceta%3D0.3%2CCO-Viz.png)


## Question: Video link YouTube. Include the video (url of your YouTube video) of all the tasks that you have performed in the wiki page.
https://www.youtube.com/watch?v=6TZRmvyZGX8