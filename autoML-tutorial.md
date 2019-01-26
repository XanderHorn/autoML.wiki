# Dataset

We will be using the `ks-projects-201801.csv` Kickstarter dataset off of www.kaggle.com (https://www.kaggle.com/kemical/kickstarter-projects) to demonstrate the functionality of `autoML`

# Project setup
```
library(data.table)
library(autoML)
library(autoEDA)

set.seed(1991)
options(scipen = 999)

full <- fread("ks-projects-201801.csv",
              data.table = FALSE,
              stringsAsFactors = FALSE)
```

After reading in the data and loading the required libraries, a binary target will be created for this tutorial.

# Temporary target creation
```
full$binary <- ifelse(full$state %in% c("canceled","failed","suspended","undefined"), 0, 1)
full$state <- NULL
```

Now that we have created a target and dropped the feature that we used to create the target we can utilise `autoML`. I do not create a train and test set as the function will automatically create those, however a pre-created testing and training set can also be fed into the function.

# autoML
```
res <- autoML(train = full,
              target = "binary",
              id = "ID",
              trainMode = "reduced",
              models = c("xgboost","randomforest"),
              modelInterpretability = TRUE)
```

Note that I limit the models to only train XgBoost and RandomForest models on a reduced training mode. The reduced training mode will only use the top N features identified by a different RandomForest model.

Also note that the ID feature has been specified, this will trigger `autoML` to use that feature to search for any duplicate observations and remove them accordingly.

If no target feature is specified both `autoML` and `autoLearn` will run in unsupervised mode. The number of clusters are searched for automatically by optimizing a performance metric, but the number of clusters can also be specified in the function.

# autoML results summary
```
res$result
          Model Metric TrainMode  Train Validation Resamples ResamplesStDev   Test OverfitIndex
9  RandomForest    auc   reduced 0.9985     0.9911        NA             NA 0.9934       0.0074
10      XgBoost    auc   reduced 0.9942     0.9907        NA             NA 0.9933       0.0035
```

`autoML` returns a summary table of model performance, it also states percentage wise how badly the model over fitted on the training set compared to the validation set. Note that the resampling performance statistics are missing, that is due to the fact that I did not toggle `performResampling` to `TRUE`. When this parameter is set to TRUE either K-fold cross validation or bootstrapped resampling will be used to asses model performance. 

# Objects returned from the function

The results are saved in an object called `res` which is a list containing multiple other objects:

* data - dataset on which the models were trained after `autoPreProcess` was run
* trainedModels - a list of objects ordered by model name
  1. model - model object used for prediction
  2. tuneData - tuning data for analysis
  3. performance - Model performance table
  4. probCutoff - Probability cutoff for classification problems
  5. ProductionCode - Code frame object specific to the model 
  6. modelPlots - plots generated during training of models, varying dependent on problem type
  7. modelInterpretability - a list of plots that is generated when `modelInterpretability` is set to TRUE
* result - a results frame showing the performance of different models

To navigate the returned list to the feature importance plot of the random forest model, see the example below:
```
names(res)
[1] "data"          "trainedModels" "result"

res$trainedModels$RandomForest_reduced$modelInterpretability$featureImportance
```

Because I toggled `modelInterpretability` to `TRUE`, all models that are trained will contain a list of interpretability plots.

# Producing model specific production code
Now that all models have been trained and the results have been interpreted, the final model's code can be saved to create the production prediction function.

```
saveCode(codeFrame = res$trainedModels$XgBoost_reduced$ProductionCode,
         filename = "XgBoost_KickStarter_Prod",
         path = getwd())
```

The code snippet above will thus produce the production prediction function specifically for the reduced XgBoost model.

# Generating predictions

By default the function name of code generated is `predict_autoML`. We will now use this function to create predictions for the first 100 observations in the original dataset. It is important to note, that you have to provide the original dataset or a new dataset that will have the original features as what was initially provided to `autoPreProcess` or `autoML`

```
source("XgBoost_KickStarter_Prod.R")

preds <- predict_autoML(trainedModel = models$trainedModels$XgBoost_reduced$model,
                        x = full[1:100,])
```

# Console output

```
> res <- autoML(train = full,
+               target = "binary",
+               id = "ID",
+               trainMode = "reduced",
+               models = c("xgboost","randomforest"),
+               modelInterpretability = TRUE)

autoPreProcess | Removed 0 duplicate observations based on ID feature(s) 
autoPreProcess | Correcting encoding of missing values 
autoPreProcess | Removed 0 constant features 
autoPreProcess | Removed 0 features containing only missing values 
autoPreProcess | Removed 0 duplicated features 
autoPreProcess | Identifying features 
autoPreProcess | Exploratory data analysis 
  |============================================================================================| 100%
 
autoPreProcess | Engineering text features 
autoPreProcess | Engineering date features 
autoPreProcess | Cleaning features 
  |============================================================================================| 100%

autoPreProcess | Scaling relevant features 
autoPreProcess | Encoding categorical features 
autoPreProcess | Transforming numerical features 
  |============================================================================================| 100%

autoPreProcess | Selecting best feature solution 
autoPreProcess | Computing interactions 
  |============================================================================================| 100%

autoPreProcess | Creating unsupervised features 
  |============================================================================================| 100%

autoPreProcess | Checking data 
autoPreProcess | Production code generated 
autoLearn | Test set created 
autoLearn | Binary classification task generated 
Loading required package: kknn

Attaching package: ‘kknn’

The following object is masked from ‘package:caret’:

    contr.dummy

autoLearn | Learners generated 
autoLearn | Hyper parameters generated 
autoLearn | Performance metric generated as: auc
autoLearn | Tune control generated 
autoLearn | Validation set generated 
autoLearn | Reduced task generated with top features 
autoLearn | Training learners 
autoLearn | Reduced features RandomForest tuned and trained 
autoLearn | Reduced features XgBoost tuned and trained 
autoInterpret | Model interpretability: RandomForest_reduced 
autoInterpret | Model interpretability: XgBoost_reduced 

> saveCode(codeFrame = res$trainedModels$XgBoost_reduced$ProductionCode,
+          filename = "XgBoost_KickStarter_Prod",
+          path = getwd())

Code generated to path: '/Users/xander.horn/Documents/Personal' 
```