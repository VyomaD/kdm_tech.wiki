# Assignment Lab_11 
## Question: What you learned in this ICP?
Description:

## Question: Screenshot of the GitHub repository for ICP_lab 11
![Assignment11GithubPage](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/githubassignment11.png)


## Question: ICP description what was the task you were performing.

#### Task 1
1. Encoder - Decoder and CNN - Mnist Dataset
![autoencoder](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/1.autoencoder.png)

2. Load MNIST handwritten digits dataset.
![loadMnistDataset](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/2.%20loadMNIST.png)

3. Using ReLU activation functions we have created constants for our input size and our encoding size.
Reduced our input from 784 -> 512 -> 256 -> 128 -> 64, encoder path and then expand it back up 64 -> 128 -> 256 -> 512 -> 784, decoder path

![createautoencoder](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/3.%20createautoencoder.png)

4.Built and train the model and we have used the ADAM optimizer and mean squared error loss (the Euclidean distance/loss) between the input and reconstruction. we will then encode and decode the test set to see how well model is performing.

![TrainingModel](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/4.%20trainingmodel.png)

![trainingModelOutput](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/5.%20trainingModeloutput.png)

5. After our autoencoder has trained, we can try to encode and decode the test set to see how well our autoencoder can compress.
![decodedImage](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/6.decodedImage.png)

6. Visualize Image

![VisualizeTheResult](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/7.Visualizetheresult.png)



#### Task 2
#### CNN - The Problem: MNIST digit classification

1. Load CNN Mnist Dataset

![CnnDataset](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/8.%20CNNdataset.png)

2. We have normalize the image pixel values from [0, 255] to [-0.5, 0.5] and reshaped the image 

![NormalizeTheImage](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/9.normalizetheimage.png)

3. Build the model using activation "softmax"

![BuildTheModel](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/10.%20builtthemodel.png)

3. Training the Model 
![trainTheModel](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/11.%20traintheModel.png)

4. We pass an array of inputs to predict() and it returns an array of outputs. The output of our network is 10 probabilities (because of softmax), so we’ll use np.argmax() to turn those into actual digits.

![Prediction](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/12.Prediction.png)


#### Task 3
#### CNN - Fashion Mnist Dataset

1. Load CNN Fashion Mnist Dataset

![FashionMinst](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/13.FashionMnist.png)

2. We have normalize the image pixel values from [0, 255] to [-0.5, 0.5] and reshaped the image 

![buildingCompileAndTrain](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/14.buildingmodel%2C%20complie%20and%20train.png)

3. We pass an array of inputs to predict() and it returns an array of outputs. The output of our network is 10 probabilities (because of softmax), so we’ll use np.argmax() to turn those into actual digits.

![Prediction](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/16.%20prediction.png)

4. Matplot of CNN Fashion Mnist Dataset
![Matplot](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/17.Matplotlib.png)

a)accuracy of the model:
93.66% as compared to CNN Mnist 

b)Describe the Data set:
I have used CNN Fashion Mnist Dataset. The Fashion-MNIST dataset is proposed as a more challenging replacement dataset for the MNIST dataset. It is a dataset comprised of 60,000 small square 28×28 pixel grayscale images of items of 10 types of clothing, such as shoes, t-shirts, dresses, and more. The mapping of all 0-9 integers to class labels is listed below.
0: T-shirt/top
1: Trouser
2: Pullover
3: Dress
4: Coat
5: Sandal
6: Shirt
7: Sneaker
8: Bag
9: Ankle boot

c)Hyper parameters that you have used 
I have trained the model by using Epoch 100 to get more accurate results from the given dataset.

d)Any other observation that you have made
I have observed that CNN Fashion Dataset is linear and less complex as compared to CNN Cifar 10 and Cifar 100. The model prediction accuracy is 93.66% which is more than CNN Cifar10 , Cifar100.


#### TASK 4
#### CNN - CIFAR10 Dataset

1. Load Cifar10 Dataset

![Cifar10Dataset](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/21.cifar10dataset.png)

2. Build , Compile and Train the Model
![BuildComplietrain](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/22.buildingModel%2C%20complie%2C%20train.png)

3. Predict the Model
![Prediction](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/23.%20prediction.png)

a)accuracy of the model:
68.06% as compared to CNN Mnist and CNN Fashion Minst

b)Describe the Data set:
I have used CNN Ciar10 Dataset. CIFAR is an acronym that stands for the Canadian Institute For Advanced Research and the CIFAR-10 dataset was developed along with the CIFAR-100 dataset by researchers at the CIFAR institute.
The dataset is comprised of 60,000 32×32 pixel color photographs of objects from 10 classes, such as frogs, birds, cats, ships, etc. The class labels and their standard associated integer values are listed below.
0: airplane
1: automobile
2: bird
3: cat
4: deer
5: dog
6: frog
7: horse
8: ship
9: truck

c)Hyper parameters that you have used 
I have build the model with input_shape (32,32,3) and activation softmax

d)Any other observation that you have made
I have observed that CNN Cifar10 Dataset is complex. Due to the complexity the accuracy level goes down and it cannot predict the result as defined. As shown Accuracy level of CNN Cifar10 is much less having 68.06% as compared to CNN Mnist and CNN Fashion Mnist.

## Screenshots of execution
![FashionMinst](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/13.FashionMnist.png)

![BuildComplietrain](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/22.buildingModel%2C%20complie%2C%20train.png)

![Prediction](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/16.%20prediction.png)

![Matplot](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/17.Matplotlib.png)

![Cifar10Dataset](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/21.cifar10dataset.png)

![BuildComplietrain](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/22.buildingModel%2C%20complie%2C%20train.png)

![Prediction](https://github.com/VyomaD/kdm_tech/blob/main/ICP_11/source/documentation/screenshots/23.%20prediction.png)

## Question: Challenges that you faced.
No challenges Faced during this ICP

## Question: Video link YouTube. Include the video (url of your YouTube video) of all the tasks that you have performed in the wiki page.
https://www.youtube.com/watch?v=Y56O7ulDxBc