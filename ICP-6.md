## Introduction

the latent Dirichlet allocation (LDA) is a generative statistical model that allows sets of observations to be explained by unobserved groups that explain why some parts of the data are similar. For example, if observations are words collected into documents, it posits that each document is a mixture of a small number of topics and that each word's presence is attributable to one of the document's topics. LDA is an example of a topic model and belongs to the machine learning toolbox and in wider sense to the artificial intelligence toolbox. 

## ICP Tasks

Run the source code multiple times (7 to 10 times minimum) and in each of these runs do the following:
*  Pick 3 hyperparameters and change their values (you may need to find the allowable values for those hyper parameters). Note once you picked the 3 hyperparameters you need to use them for all the other runs but only need to change the values.
* Find the coherence score and record it.
* show your pyLDAvis visualization.

## What you have learned from the ICP?

I have learned about Latent Dirichlet Allocation (LDA), Coherence Score and PyLDA visualization.

## What the challenge you have faced?

I have faced challenges in finding different parameters of LDA model.

# Documentation

**Output of the given code**

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_6/Screenshots/Screen%20Shot%202021-03-01%20at%205.20.33%20PM.png)

## Changed Hyperparameters

* **num_topics** - The number of requested latent topics to be extracted from the training corpus.
* **Iterations** - Maximum number of iterations through the corpus when inferring the topic distribution of a corpus
* **Passes** - Number of passes through the corpus during training.
* **eta** - scalar for a symmetric prior over topic/word probability

### Source Code: [Google Colab Link](https://colab.research.google.com/github/dhairyachandra/KDM_Spring_2021/blob/main/ICP_6/ICP6.ipynb)

## Observations

* **Increase in Length of words**

With increase in the length of words per each topics, its observed that the overlapping of the topics have been observed. The reason for it is potentially the corpus only have fixed number of words, so when the words are increased in the topics, it appears the same words can be having some level probability to fall under a certain topic. which means same words can be overlapped between topics but ofcourse which would be holding different level of probability. 

* **Increase in Topics** 

With increase in the topics, in two combinations i.e. length of words increasing or decreasing, I could see with words increasing there is an overlap which can be the reason as state above. But when words are having less topics, then I think only the words with highest probability fall into a topic, which would have segregated with each topics and doesn't seem to have much of overlap.

* **Decreased number of passes**

I have reduced the number of passes from 15 to 10. I have tested for different passes value and I am getting good results with `passes=10`. This has reduced the overlap of topics.

* **Reduced value of eta**

eta value is set to 0.50 for better results. Changing eta value has improved the Coherence Score. 

Below are the various combinations experiment to arrive at above conclusions. 

* **Length of words = 4 Number of Topics = 7**
* **Length of words = 4 Number of Topics = 6**
* **Length of words = 4 Number of Topics = 5**
* **Length of words = 6 Number of Topics = 5** 
* **Length of words = 6 Number of Topics = 6** 
* **Length of words = 6 Number of Topics = 7** 
* **Length of words = 6 Number of Topics = 12** 
* **Length of words = 1 Number of Topics = 6**

### Case 1: Number of Topics = 7, Num of words = 4

I have changed 3 hyper parameters to modify the output. Some of the topics are overlapping in the given code. I have updated these hyper parameters:
* **iterations**= 50
* **passes**=10
* **eta**=0.50

`Coherence Score: 0.470`

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_6/Screenshots/Screen%20Shot%202021-03-01%20at%205.34.43%20PM.png)
<br>
![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_6/Screenshots/Screen%20Shot%202021-03-01%20at%205.20.44%20PM.png)

### Case 2: Number of Topics = 6, Num of words = 4

`Coherence Score: 0.375`

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_6/Screenshots/Screen%20Shot%202021-03-01%20at%205.20.59%20PM.png)

### Case 3: Number of Topics = 5, Num of words = 4

`Coherence Score: 0.395`

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_6/Screenshots/Screen%20Shot%202021-03-01%20at%205.21.13%20PM.png)

### Case 4: Number of Topics = 5, Num of words = 6

`Coherence Score: 0.370`

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_6/Screenshots/Screen%20Shot%202021-03-01%20at%205.21.39%20PM.png)

### Case 5: Number of Topics = 6, Num of words = 6

`Coherence Score: 0.402`

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_6/Screenshots/Screen%20Shot%202021-03-01%20at%205.23.39%20PM.png)

### Case 6: Number of Topics = 7, Num of words = 6

`Coherence Score: 0.399`

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_6/Screenshots/Screen%20Shot%202021-03-01%20at%205.25.56%20PM.png)

### Case 7: Number of Topics = 12, Num of words = 6

`Coherence Score: 0.422`

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_6/Screenshots/Screen%20Shot%202021-03-01%20at%205.30.41%20PM.png)

### Case 8: Number of Topics = 6, Num of words = 1

`Coherence Score: 0.392`

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_6/Screenshots/Screen%20Shot%202021-03-01%20at%205.32.17%20PM.png)

***

### Video Link: [https://youtu.be/NMIsiG5la7o](https://youtu.be/NMIsiG5la7o)


