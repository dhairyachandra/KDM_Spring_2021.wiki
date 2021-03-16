## Introduction

This ICP is about using the tool Protege, which is used for creating ontologies. It is a free platform to construct domain models and knowledge-based applications.

## ICP Tasks

1. Take Three Text Abstract online (news articles, blogs, etc). Perform triplet extraction on the Abstracts by using python and have Triplets ready for ontology <S,P,O>. 

2.  Create an ontology using Protege tool and:

* Report the entities.
* Report the predicates.
* Report the triplets.

3. Display the ontology using VOWL (http://www.visualdataweb.de/webvowl/)

## What you have learned from the ICP?

Learned basics of ontology and web schematics. Also learned about Protege software.

## What the challenge you have faced?

I have not faced any challenge.

# Documentation 

For this ICP we need to extract three text abstracts from online news articles, blogs, etc. I saved random three articles text in file input1.txt, input2.txt, and input3.txt

Then using a similar program from previous ICP where using spacy we can tokenize and label whether the word is a verb, noun subject, object, etc. From this data and using textacy library we can get sub, predicate, obj triplet pairs.

### Text 1

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_8/Screenshots/Screen%20Shot%202021-03-15%20at%205.13.17%20PM.png)

### Text 2

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_8/Screenshots/Screen%20Shot%202021-03-15%20at%205.13.25%20PM.png)

### Text 3

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_8/Screenshots/Screen%20Shot%202021-03-15%20at%205.13.32%20PM.png)

## Protege Tool

Using Protégé, I will render both the subjects and objects as class objects, while the verbs will function as object and data properties. 

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_8/Screenshots/Screen%20Shot%202021-03-15%20at%205.11.31%20PM.png)

## WebVowel

After defining the objects and properties, and linking them via their triplet relationships, the resulting ontological web looks like this. This is an awesome visualization of the abstract. An ontology created from an entire paper would appear much denser. I think for the architecture to be as accurate as possible, a weighing system should consider the number of times a particular triplet appears, and give more frequent triplets more importance (similar to LDA).

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_8/Screenshots/Screen%20Shot%202021-03-15%20at%205.11.13%20PM.png)

***

## Video Link: [https://youtu.be/szcfUfQQi-M](https://youtu.be/szcfUfQQi-M)
