<h2> Data Exploration </h2>
This was an important step for the project as the data was huge, messy and had correlated or insignificant variables. In this step, we performed the following: 
- Looked at the distributions of different variables 
- Looked at the distribution of outcome variable (Log transform of the total revenue per customer) 
- Performed Correlation Analysis of certain variables that we thought were important in predicting total revenue from customers. For example, the number of page views, time spent on the site, number of visits made on the site per customer, etc.
- Data Exploration gave us insights into how the variables were related to the outcome variable. 

<h2> Data Cleaning and Preprocessing </h2>
Again since the dataset that we were dealing with was messy and in raw form, there was some cleaning required before we input our features into the machine learning model. We performed the following steps: 
- Prepared data for input into model(s)
- Split the dataset into a training set (~1.7 M) and a testing set(~400K) based on the timeline.
- Detected outliers and handled them by capping the maximum value of total revenue distribution to 3 times the standard deviation from the mean value. This was a useful trick as we found later that it improved our predictions by an order of 10<sup>-1</sup>.

<h2> Feature Engineering </h2>
<h3> Feature Selection </h3>
Since we had ~70 variables in the dataset for each transaction log, we thought that it might be useful to do an
aggressive feature selection. We did the following:
- ChiSquare Tests on every categorical feature to get the significant ones and used only those in our final feature set.
- Removed the insignificant features with just one value.
After that, we were left with close to 40 features.

<h3> Label Encoding </h3>
There were a few features which were categorical in nature and could not be directly fed into the model. We could not convert everything to dummy variables as there it would have just increased the dimensionality of the dataset. We used label encoding instead to encode our categorical variables.  


<h2> Model Engineering </h2>
<h3> Model Exploration </h3>
We tried Linear Regression, Regression Trees, and Gradient Boosting Regression Tree on sample data (~100K)
Selected LR as the baseline.

<h3> Model Selection </h3>
- Selected GBRT as the final model as it took care of the overfitting issue. 
- Built three different models (LR, DT, and GBRT) and trained the data on all three.
- Predicted on test data using all three models to compare performance.

<h3> Hyperparameter Tuning </h3> 
We ran the grid search method with 5-fold cross-validation on the GBRT model to find the best set of parameters 

<h2> Model Interpretation and Drawing Insights</h2>
Gradient Boosting Regression Trees was a black box for us and interpretation was important to understand why our model predicts what it predicts at the end. We did the following:
- Sampled the top 50 errors each from the samples that had high, low, and accurate predictions from the actual value. 
- Picked out features with most variance.
- Drew insights from interpretation. You can look at the interpretations at [Error Analysis](Error-Analysis.md) part of this document. 

<h2> Results </h2>
Root Mean Squared Error was calculated for each predicted transaction using the equation:

![](https://github.com/cbredernitz/GrowthHacker/blob/master/img/CodeCogsEqn%20(1).gif)


We compared different models on the metric RMSE. We calculated in-sample RMSE and out-sample RMSE for each model to understand which models were overfitting. 

[Home](https://github.com/cbredernitz/GrowthHacker/wiki) &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;
[Next](https://github.com/cbredernitz/GrowthHacker/wiki/Challenges)



