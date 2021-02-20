## ICP Tasks
* Create 5 separate text files containing text data (blogs,news articles etc)and perform the following Tasks:
  * Find out the top10 TF-IDF words for the above input
  * Find out the top10 TF-IDF words for the lemmatized input
  * Find out the top10TF-IDF words for the n-gram based input
* Write a simple spark program to read a dataset and find the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words
  * Try without NLP
  * Try with Lemmatization
  * Try with NGrams

## What you have learned from the ICP?

I have learned about TFIDF and spark programming. 

## What the challenge you have faced?

I faced some error while doing triplet extraction using python libraries. In this task I have to create some custom codes to plot nodes of triplets. 

# Documentation

## Create 5 separate text files containing text data (blogs,news articles etc) and perform the following Tasks:

### Importing 5 text files (Blogs, Articles, etc) and reading them 
Created 5 text file and stored them in variable: DocumentA, DocumentB ... DocumentE

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.36.14%20PM.png)

## 1. Find out the top10 TF-IDF words for the above input

* Splitting string into words to create bag of words for all 5 documents: bagOfWordsA, bagOfWordsB, .... bagOfWordsE
* I have printed bagOfWordsA of first document.

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.36.25%20PM.png)

* I have removed all duplicate words from all 5 text documents using set and union
* After removing all duplicate words we have 658 unique words

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.36.33%20PM.png)

* I have created dictionary of words for all 5 documents 

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.36.38%20PM.png)

* **Term Frequency (TF):** The number of times a word appears in a document divded by the total number of words in the document. Every document has its own term frequency.
* I have removed all stopwords using NLTK stopwords library 
* Used computeTF function to compute term frequency of all 5 documents and storing them in variable. 
* Printed Term Frequency (TF) of all 5 documents

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.36.53%20PM.png)
![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.37.00%20PM.png)

* **Inverse Data Frequency (IDF):** The log of the number of documents divided by the number of documents that contain the word w.

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.37.07%20PM.png)

* Printing top TF-IDF words for the above input 
* I have used dataframe to display TF-IDF value

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.37.17%20PM.png)

## 2. Find out the top10 TF-IDF words for the lemmatized input

* Used same 5 documents which are used above
* Used word tokenizer to tokenize words in all 5 documents 
* WordNetLemmatizer() is used to lemmatize all words in all 5 wordslist which is generated after word tokenizer
* After this I have splitted the strings into words as did in task 1

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.37.36%20PM.png)

* Removed all duplicate words, We have 598 unique words now.
* Created a dictionary of words using unique words and bag of words 
* Used ComputeTF function to find the TFIDF Value 

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.37.44%20PM.png)

* Calculated the TFIDF values of lemmatized text data
* Displayed the final result in form of data frame (df)

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.37.52%20PM.png)

## 3. Find out the top10 TF-IDF words for the n-gram based input

* Converting all documents as list 
* Created n-grams of all 5 input lists
* Removed all duplicate words and printed only unique words: 1121 words

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.38.03%20PM.png)

* Calculated TF-IDF value of n-grams
* Displaying result in form of data frame

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.38.17%20PM.png)

***

## Write a simple spark program to read a dataset and find the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words

## 1. Try without NLP

* Importing necessary libraries 
* Importing the text document as SparkContext
* After this I have calculated the TF-IDF of the given document
* Stoped the Spark Context by using `sc.stop()` and displayed the result

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.39.04%20PM.png)

## 2. Try with Lemmatization

* Created a spark environment 
* Imported the text document using SparkContext
* Used WordNet Lemmatizer for lemmatizing the words in document
* Stored the text document data in a new file "Data1.txt"
* Calculated the TF-IDF value of the given document and displayed the result

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.39.20%20PM.png)
![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.39.29%20PM.png)

## 3. Try with n-Grams

* Imported necessary libraries
* Imported the text document
* Removed all special characters from the text document
* Created n-grams using vectorizer and printed all features
* By using `TfidfVectorizer()` I have printed the scores of the given n-grams
* Finally, I have calculated the top 10 ranking features with term and rank.
* Displayed the results

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.39.43%20PM.png)

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.39.51%20PM.png)

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_5/Screenshots/Screen%20Shot%202021-02-19%20at%207.39.59%20PM.png)

***

## Video Link: https://youtu.be/2tkXsogmxWk