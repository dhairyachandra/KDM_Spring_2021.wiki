## Introduction

**Long short-term memory (LSTM)** is an artificial recurrent neural network (RNN) architecture used in the field of deep learning. Unlike standard feedforward neural networks, LSTM has feedback connections. It can not only process single data points (e.g. images), but also entire sequences of data (such as speech or video inputs). LSTM models are able to store information over a period of time. In order words, they have a memory capacity. Remember that LSTM stands for Long Short-Term Memory Model. This characteristic is extremely useful when we deal with Time-Series or Sequential Data. When using an LSTM model we are free and able to decide what information will be stored and what discarded. We do that using the “gates”.

In this ICP we have used LSTM technique to predict stocks price.

## ICP Tasks

* For this ICP we used a text data to train the model for text generation, however RNN (including LSTM) are well known for time series data.
* Find a time series data (for example a company’s stock report etc.) and create an RNN (or LSTM) to train on that data and make predictions (for example predicting the stocks for that company).
* This will be a supervised regression problem, so compare the model prediction with actual values and report on model performance (accuracy and other evaluation parameters).     

## What challenge you have faced?

I have not faced challenge in fetching data from Yahoo but I resolved that issue using stackoverflow. 

# Documentation 

In this ICP I used `yfinance and yahoofinancials library `to download stock data of AAPL (Apple). Also used other libraries i.e. sklearn, keras (LSTM, sequential etc).

Download stock data directly in pd data frame is really easy using the yahoo finance library's download function. It takes parameters of the start date, end date, and stock name. Below is shown how to download data and data I used for training.

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_12/Screenshots/Screen%20Shot%202021-04-26%20at%207.57.36%20PM.png)

I configured the LSTM model of 4 layers with 20% dropout after each layer. Then the model is complied using sgd optimizer and loss with mean squared error. Training model for 30 epochs with batch_size of 16.

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_12/Screenshots/Screen%20Shot%202021-04-26%20at%207.57.48%20PM.png)

Once model training is complete, download next year i.e. **2018-2019 Apple stock** data for testing. Also preprocess that data by joining data in 60 size.

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_12/Screenshots/Screen%20Shot%202021-04-26%20at%208.01.33%20PM.png)

Finally, Here is final output comapring predicted stock price close and actual stock input. Here we can see prediction don't have sudden peak and lows but real data have. Also prediction data tents to follow to actual data in smooth curve is 1 or 2 day of lag in prediction.

![](https://github.com/dhairyachandra/KDM_Spring_2021/blob/main/ICP_12/Screenshots/Screen%20Shot%202021-04-26%20at%207.58.06%20PM.png)

***

### Video Link: [https://youtu.be/uxbhiuLxiLE](https://youtu.be/uxbhiuLxiLE)