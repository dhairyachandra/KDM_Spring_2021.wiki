## ICP Tasks
* IE: Triplet Extraction Perform triplet extraction on input sentences of your choice.
* WordNet Task:(use the nltk wordnet library provided in the source code) Perform following lexical relations:
  * Hyponym (a more specific concept)
  * Hypernym (a more general concept)
  * Meronym (denotes a part of something)
  * Holonym (denotes a membership to something)
  * Entailment (denotes how verbs are involved)

## What you have learned from the ICP?

I have learned about triplet extraction using python libraries like spacy and plotted nodes of triplets using plotly. I have also learned about lexical relations using wordnet. 

## What the challenge you have faced?

I faced some error while doing triplet extraction using python libraries. In this task I have to create some custom codes to plot nodes of triplets. 

# Documentation

## Triplet Extraction using python libraries

I have implemented multiple functions to perform triplet extraction which are explained below:
* I have used Spacy library to implement triplet extraction.
* **getSentences()**: It is used to import text data and spliting the words
* **printToken()**: To print word and token Example: "Twenty -> nummod"
* **isRelationCandidate()**: To define all relation candidate which is used to define the given text input like: `"ROOT", "adj", "attr", "agent", "amod"`
* **isConstructionCandidate()**: To define all construction candidate which is used to define the given text input  like: `"compound", "prep", "conj", "mod"`

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_3/Screenshots/Screen%20Shot%202021-02-05%20at%2011.49.44%20AM.png)

* **processSubjectObjectPairs()**: It will pass subject, object, relation, subject construction and object contruction and print triplets of the sentence
* Printing the triplets of the given sentence.

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_3/Screenshots/Screen%20Shot%202021-02-05%20at%2011.49.54%20AM.png)

* **processSentence()**: It is used to return object pairs from the sentence by using NLP_model function. 
* **printGraph()**: used to plot node graph of triplets 

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_3/Screenshots/Screen%20Shot%202021-02-05%20at%2011.50.08%20AM.png)

### Output

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_3/Screenshots/Screen%20Shot%202021-02-05%20at%2011.50.18%20AM.png)

# WordNet Tasks

I have used Wordnet as wn to perform lexical relations tasks:

* Printed both ambiguous and unambiguous words
* Printed Lemma, definition and example of ambiguous words **Printer**

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_3/Screenshots/Screen%20Shot%202021-02-05%20at%2011.50.41%20AM.png)

* Printed name and lemma of word

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_3/Screenshots/Screen%20Shot%202021-02-05%20at%2011.50.49%20AM.png)

## Hyponym — a more specific concept

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_3/Screenshots/Screen%20Shot%202021-02-05%20at%2011.50.57%20AM.png)

## Hypernym — a more general concept

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_3/Screenshots/Screen%20Shot%202021-02-05%20at%2011.51.04%20AM.png)

## Meronym — denotes a part of something

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_3/Screenshots/Screen%20Shot%202021-02-05%20at%2011.51.11%20AM.png)

## Holonym — denotes a membership to something

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_3/Screenshots/Screen%20Shot%202021-02-05%20at%2011.51.20%20AM.png)

## Entailment — denotes how verbs are involved

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_3/Screenshots/Screen%20Shot%202021-02-05%20at%2011.51.27%20AM.png)

### Video Link: https://youtu.be/DYWaIWcWaaA