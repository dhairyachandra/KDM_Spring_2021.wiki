## Introduction

This ICP we have to change the dataset and report.

## ICP Tasks

1. Accuracy of the model
2. Describe the Data set
3. Hyper parameters that you have used
4. Any other observation that you have made

## What the challenge you have faced?

I have not faced any challenge.

# Documentation 


I have used the fashion_mnist data set from Keras for this implementation. The full source code is [here](https://colab.research.google.com/github/dhairyachandra/KDM_Spring_2021/blob/main/ICP_11/ICP11_Code.ipynb).

### Accuracy of the model

I have got the `accuracy = 0.9026` when I applied multiple layers and changed some hyperparameters.

## Describing the Data set

The fashion MNIST dataset has 10 different clothing, which is captured in 28x28 images. I have directly download the dataset using Keras. This data just need normalization to be performed, which has already done in the source code. I have splited the data into images and labels and added the classes names for illustration as shown below:

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_11/Screenshots/Screen%20Shot%202021-04-19%20at%209.08.30%20PM.png)

Showing the top 5 training images:

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_11/Screenshots/Screen%20Shot%202021-04-19%20at%209.08.49%20PM.png)

## Hyperparameters that I have used

I have added many layers for building the model and used the same hyperparameters in num_filters, filter_size, and pool_size since this dataset is similar to the one used in the source code given. However, I have used the hyperparameter for the activation function as "relu".

So for this section, I used relu for hyperparameters with adding some layers as shown below:

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_11/Screenshots/Screen%20Shot%202021-04-19%20at%209.09.04%20PM.png)

Also, I added another hyperparameter for the batch_size, which is the number of training examples in one forward/backward pass. This part I have added which it was not in the original source code. Then I changed the hyperparameter for the epochs to 50 as shown below:

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_11/Screenshots/Screen%20Shot%202021-04-19%20at%209.09.27%20PM.png)

Here is the summary of the model after training.

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_11/Screenshots/Screen%20Shot%202021-04-19%20at%209.09.50%20PM.png)

## Observations that I have made

I notice that when I change the layers the accuracy and loss changed as well. The same thing happened when I changed the epochs number to 50. While I added that, it took a little more time. Nevertheless, in my end, it was fine because I am using GPU, but if a device does not have GPU but instead CPU, it will take longer.

In addition, I was comparing the training data with validation data. I found that my model was trained well as shown below:

**Model Accuracy**

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_11/Screenshots/Screen%20Shot%202021-04-19%20at%209.09.56%20PM.png)

**Model Loss**

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_11/Screenshots/Screen%20Shot%202021-04-19%20at%209.10.02%20PM.png)

**Finally, I have tested five images; then the model predicted them correctly.**

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_11/Screenshots/Screen%20Shot%202021-04-19%20at%209.10.41%20PM.png)

***

### Video Link: [https://youtu.be/5BQBlfvn59E](https://youtu.be/5BQBlfvn59E)
