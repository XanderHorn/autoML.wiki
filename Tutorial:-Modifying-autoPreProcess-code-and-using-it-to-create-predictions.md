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

full$binary <- ifelse(full$state %in% c("canceled","failed","suspended","undefined"), 0, 1)
full$state <- NULL
```

# Cleaning and engineering 

```
res <- autoPreProcess(train = full,
                      target = "binary",
                      id = "ID")
```

Now that we have a dataset which is ready to be fed into a machine learning algorithm, we will feed it to `autoLearn`

# Modelling

```
models <- autoLearn(train = res$data,
                    target = "binary",
                    trainMode = "reduced",
                    models = "xgboost",
                    topFeatures = 10) # only train on top 10 most predictive features from random forest
```

Now that our model has been trained and we are satisfied with the results of the model, we can create the production code for the model.

# Modify code to be model specific

Using the `dataSummary` aka edaFrame and `code` aka codeFrame objects returned from `autoPreProcess` alongside any of the models trained in `autoLearn`, production code can be generated.

```
code <- modifyCode(trainedModel = models$trainedModels$XgBoost_reduced$model,
                   edaFrame = res$dataSummary,
                   codeFrame = res$code)
```

Next we save the code and then source it to create predictions.

```
saveCode(codeFrame = code,
         path = getwd(),
         filename = "XgBoost_Top10")

source("XgBoost_Top10.R")
```

# Predictions
By default the function name of code generated is `predict_autoML`. We will now use this function to create predictions for the first 100 observations in the original dataset. It is important to note, that you have to provide the original dataset or a new dataset that will have the original features as what was initially provided to `autoPreProcess`

```
preds <- predict_autoML(trainedModel = models$trainedModels$XgBoost_reduced$model,
                        x = full[1:100,])
```