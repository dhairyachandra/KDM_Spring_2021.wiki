# What was the task?
I have to perform these NLP tasks: 
* Part-of-speech (POS) tagger
* Named entity recognizer (NER)
* Co-reference resolution
* Lemmatization
* Parsing 

***

# What I have learned ?
I have learned regarding Spacy package, TextBlob, Wordnet, neuralcoref and parsing.

***

# Documentation

***

I have used given input text

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_2/Documentation/Screen%20Shot%202021-01-31%20at%204.11.29%20PM.png)

### Task 1: Part-of-speech (POS) tagger

* I have used NLTK WordTokenize for word tokenizer
* After that I have used NLTK package, pos_tag for returning part of speech.

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_2/Documentation/Screen%20Shot%202021-01-31%20at%204.11.54%20PM.png)

### Task 2: Named entity recognizer (NER)

* I have used en_core_web_sm function to get named entity recognizer
* I have printed word and entity type : `(X, X.ent_type_)`

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_2/Documentation/Screen%20Shot%202021-01-31%20at%204.12.05%20PM.png)

### Task 3: Lemmatization

* I have used TextBlob for text processing
* lemmatize function is used to lemmatize words and used for loop to print lemmatized text

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_2/Documentation/Screen%20Shot%202021-01-31%20at%204.12.29%20PM.png)

### Task 4: Co-Reference Resolution

* I have used neuralcoref library to get co-reference
* In output I have printed Name and co-reference of input text.
* Then I have printed pronouns and their references

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_2/Documentation/Screen%20Shot%202021-01-31%20at%204.12.41%20PM.png)
![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_2/Documentation/Screen%20Shot%202021-01-31%20at%204.12.53%20PM.png)

* I have also used direct function `coref_clusters` to print coreference

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_2/Documentation/Screen%20Shot%202021-01-31%20at%204.13.00%20PM.png)

### Task 5: Parsing

* I have tried to run code which was given in class on the new given input text.

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_2/Documentation/Screen%20Shot%202021-01-31%20at%205.58.26%20PM.png)

* I tried to run benepar package to parse the given text which is used for constituency parsing

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_2/Documentation/Screen%20Shot%202021-01-31%20at%206.02.24%20PM.png)


***

Video: https://youtu.be/vcRv5yUXQp4