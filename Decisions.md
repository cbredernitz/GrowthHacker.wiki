* In the end, we dropped the metadata feature column (“hits”) which had some of the behavioral information on how the user interacted with the webpage. This contained information we wanted to use, however there just was not enough time with a large amount of data contained to process all of it and fail through to get the model we ended with.

* The model we ended up finishing with was a Gradient Boosting Regression Tree to predict outcome variable (totalTransactionRevenue).

* In order to drastically improve our predicted scores we capped the outliers to 3*std-dev from distribution of total revenue from customers. This was due to the fact our dataset only contained 1% of actual transactions. With this in mind, we needed to cap the predictions to make sure that the `whale` customer behavior was not pulling the predictions in an abnormal manner.

[Home](https://github.com/cbredernitz/GrowthHacker/wiki) &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;
[Next](https://github.com/cbredernitz/GrowthHacker/wiki/Results)
