## Question: What you learned in this ICP?
Description:
I have learnt about spark installations on google colab, working with TF-IDF words on input files, lemmatized words and ngram inputs.
I have also learned about using Word2Vector using gensim library

## Question: Screenshot of the GitHub repository for ICP_lab 5

## Installing spark session and setting up PySpark
![InstallPyspark](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/1.installPySpark.png)

## Installing HashingTF, IDF, Tokenizer, importing SparkSession , importing NGram and Word2Vector
![installTF-IDF](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/2.installIF-IDFdependencies.png)

## (For the ICP perform the following: Create 5 separate text files containing text data (blogs,news articles etc)and perform the following based on input data set.)
## Creating spark application 1 using appName(TF-IDF) and I have read the TextFiles/* directory by using spark.read.option()
![readingTEXTFILE_Directory](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/3.ReadDirectory(TextFiles).png)

## Creating tokens/words from the sentence data using Tokenizer(inputCol="value", outputCol="words")
![creatingTokenizer](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/4.creatingtokenizer.png)

## Applying tf on the words data using HashingTF, calculating IDF on each word and displaying result
## and generating dataframe for input file
![usingHashingTF](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/5.HAshingTFonWords.png)

## Creating spark application 2 using appName(LemmaInput) and lematizing each words for data saved onto the disk
## and generating dataframe for lemmawords
![LemmaInput](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/6.LemmaInputs.png)

## Creating dataframe of lemma inputs and applying TF-IDF for each lemma inputs
![lemmaDataFrames](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/7.lemmaDataFrames.png)

## Creating spark application 3 using appName(NGram) and now we can ngram the new dataset, with the output column setting ngram=2
![nGramInputs](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/8.NGrams.png)

## Printing all Top 10 TF-IDF for input , lemma input and NGram input
![top10Tf-IdfWords](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/9.Top10_TF-IDF.png)


## (Write a simple spark program to read a dataset and find the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words.)
## Using Gensim to fing out Word2Vec 
![usingLibGensim](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/10.usingLibGensim.png)

## Printing all defined gensim model for input data words from the above text file
![printingModels](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/11.PrintingModels.png)

## Generating and finding highest cosine simliarity by using (model.wv.most_similar) 
![CosineSimilarity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/12.cosineSimilarity.png)



## Question: ICP description what was the task you were performing.
Importing PySpark, Spark Session, Uploading directory file TEXTFILES, performing TF-IDF for each input words, lemma words and ngram words,also performing W2V based on given dataset on top 10 TF-IDF words.

## Question: Challenges that you faced.
Few Challenges faced on finding similiar words using gensim (there was a difference in most_simliar cosine vector values).

## Question: Screen shots that show the successful execution of each required step of your code.
![usingHashingTF](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/5.HAshingTFonWords.png)
![LemmaInput](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/6.LemmaInputs.png)
![lemmaDataFrames](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/7.lemmaDataFrames.png)
![nGramInputs](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/8.NGrams.png)
![top10Tf-IdfWords](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/9.Top10_TF-IDF.png)
![usingLibGensim](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/10.usingLibGensim.png)
![printingModels](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/11.PrintingModels.png)
![CosineSimilarity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab5/documentation/12.cosineSimilarity.png)

## Question: Video link YouTube. Include the video (url of your YouTube video) of all the tasks that you have performed in the wiki page.
https://www.youtube.com/watch?v=voejcxJfvIA