## Large Dataset (~30 GB total)

The dataset we used contains ~2.1M data rows x 70 features all flattened out. Additionally, the dataset was not fully complete and needed to be pre-processed to convert data types, clean out nulls, etc.

## Feature Engineering

With a large number of features contained in the dataset, we needed to engineer our model to only use the ones that were deemed important and were not fully `null`.

## Retrieving additional data contained in the dataset (`Hits`)

One of the columns we wanted to explore further was `Hits`. This contained information about each `hit`(interaction) performed by the user.  This contained more specific information such as exactly which 'click' generated the transaction, what the item was, the page that leads there, etc. Ultimately, we needed to forgo this idea and move away from it as the time necessary to flatten everything and add it back into our dataset was too great.

## Overfitting

In the beginning, we had a severe overfitting issue. This was due to the data being heavily skewed to non-transactions and using a Decision Tree Model. Once we moved to a more complex model (Gradient Boosted Tree Regression), we had less overfitting to account for.

## Model and parameter selection

Selecting the type of model we wanted to use was difficult at first. We tried a number of different approaches through the project including Linear Regression (Baseline), Decision tree regression, Gradient Boosted Tree Regression, and Random Forrest Regression. We ended up performing a Grid Search for parameter tuning on the best model which was Gradient Boosted Tree Regression as our final model.

[Home](https://github.com/cbredernitz/GrowthHacker/wiki)&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;
[Next](https://github.com/cbredernitz/GrowthHacker/wiki/Decisions)
