## What this contains: 
This program currently uses a Long Short Term Memory Recurrent Neural Network for a Univariate Time Series Analysis and forecasting. The stock opening price for HDFCBANK is predicted using 17 years of daily opening data and tested on 9 months of test data. 
From experimentation it has been configured that  multivariate LSTMs do not produce as efficient a result as univariate LSTM, the only variable feature being Opening price. The point of using a LSTM for a single variable was that LSTM RNN gives much better accuracy as compared to the other supervised approaches such as Logistic Regression and Support Vector Machines.

