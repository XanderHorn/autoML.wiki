# Introduction

This tutorial will use a dataset found on www.kaggle.com called `ks-projects-201801.csv` which can be downloaded by following the link provided here: https://www.kaggle.com/kemical/kickstarter-projects

This dataset contains information about Kickstarter projects and more importantly, information about the end state of the project, i.e. did the project succeed, fail etc.

The data will be filtered to only include projects that had reached an end state with either "success" or "failure" listed. By filtering the data in this manner, a binary classification model can be developed to model the success of future projects.

# Data ingestion and exploration

Although `autoML` has a exploratory data analysis (EDA) function, `autoEDA` should rather be used for a bi-variate visual analysis of data. `autoEDA` is hosted on my GitHub account and is available for anyone to use.

```{r}
library(autoEDA)
library(autoML)
library(data.table)
library(caret)

set.seed(1991)

full <- fread("ks-projects-201801.csv",
              data.table = F,
              stringsAsFactors = F)

# Create binary target
full <- subset(full, full$state %in% c("failed","successful")) 

# Sample down for decrease in run time ~ 99k obs
full <- full[caret::createDataPartition(y = full$state, p = 0.3, list = F),]

# Quick tabular EDA
eda <- exploreData(x = full)

> names(eda)
 [1] "Feature"          "Class"            "RecommendedClass" "Type"            
 [5] "Missing"          "Unique"           "Constant"         "AllMissing"      
 [9] "Duplicated"       "MajorityMissing"  "LowerOutliers"    "UpperOutliers"   
[13] "LowPropCatLevels" "ImputationVal"    "OutlierClipVal"   "LowerOutlierVal" 
[17] "UpperOutlierVal"  "Min"              "Q1"               "Median"          
[21] "Mean"             "Q3"               "Max" 
```

By calling the `exploreData` function, a tabular EDA process will be kicked off and a summary dataset will be returned, housing interesting statistics about the dataset in question. It includes interesting statistics such as: 

* Number of constant, all missing and duplicated features
* Number of missing values per feature
* Summary statistics per feature
* Imputation values
* Much more...

Investigating the results, it can be observed that the dataset is relatively clean, only containing a few missing values that needs to be dealt with.

# autoML

Now that the data has been explored a bit, sampled down and a binary problem created, autoML can be called on the dataset.

autoML is a wrapper of a few functions contained in the library, these functions include:

* autoPreProcess - Automated data cleaning and feature engineering
* autoLearn - Automated modelling
* autoInterpret - Automated model interpretability

It can be considered as the flagship function of the library and will most probably see the most usage. The functions it wraps around enables a more flexible development environment for the user, i.e. the user can choose to use their own modelling methods but utilise the feature engineering and data cleaning module and so on.

```{r}
res <- autoML(train = full,
              target = "state",
              id = "ID",
              trainMode = "reduced",
              models = c("xgboost","randomforest"),
              modelInterpretability = F)
```

It should be noted that the code above is executed with default parameter settings, thus the user can control further options within `autoML` by specifying parameters. For more information on this call `?autoML::autoML`

# autoML output

`autoML` returns a list of objects. These objects includes a multitude of other objects, some data.frames, some lists etc. To properly utilise `autoML`, it is important to understand the output returned and know how to navigate through the output.

```
> names(res)
[1] "data"          "trainedModels" "result"       
> class(res)
[1] "list"
```

The output returned contains the following objects:

* data - training data.frame after data cleaning and feature engineering
* trainedModels - a list of objects
* result - data.frame object containing model performance results

Looking at the result data.frame:
```
> res$result
          Model Metric TrainMode  Train Validation Resamples ResamplesStDev   Test OverfitIndex
9  RandomForest    auc   reduced 0.9997     0.9992        NA             NA 0.9992       0.0005
10      XgBoost    auc   reduced 0.9994     0.9989        NA             NA 0.9993       0.0005
```

Calling `names` on trainedModels returns the following:
```
> names(res$trainedModels)
[1] "RandomForest_reduced" "XgBoost_reduced"   
```

Thus a list of models returned by model name and training type. 

# Using autoML models

Using the random forest model as an example to investigate the objects returned, the following can be seen from the list:

```
> names(res$trainedModels$RandomForest_reduced)
[1] "model"          "tuneData"       "performance"    "probCutoff"     "ProductionCode"
[6] "modelPlots" 
```

When diving deeper into a model object returned a list is returned with the following objects:

* model - `mlr` model object used for all predictions and `trainedModel` parameter arguments
* tuneData - `mlr` tuning data object returned. Can be visualised and used as shown on the [here](https://mlr.mlr-org.com/index.html)
* performance - the model's performance
* probCutoff - probability cutoff for maximised F1 score (only for classification)
* ProductionCode - a data.frame object containing code specifically produced for the model being referenced
* modelPlots - various plots specific to the model. Certain plots are only applicable to certain problems i.e. binary classification
 
Various other functions in the library requires an object to be passed to a parameter called `trainedModel`, it will be demonstrated below.

```
int <- autoInterpret(train = res$data,
                   trainedModel = res$trainedModels$RandomForest_reduced$model)
```

It is important to note that the model object contained deep within the list needs to be referenced else the function will fail. Thus the structure can be summarised as follows:

[object name output assigned to] > [trainedModels] > [ModelName_TrainingType] > [model]

# Save production code

To save the code generated within `autoML`, the user can utilise the `saveCode` function to generate a production prediction function, which can then be wrapped in an API to speed up the deployment phase.

```
saveCode(codeFrame = res$trainedModels$RandomForest_reduced$ProductionCode,
        path = getwd(),
        filename = "KS_SuccessfulProjects_ReducedRandomForest")

source(paste0(getwd(),"/KS_SuccessfulProjects_ReducedRandomForest.R"))
```

After the code has been saved, it can be sourced and predictions can be made using the trained model. Note that the final model should be saved as well in order to utilise the code. The best way to save objects is to use `saveRDS`. 

# Generating predictions

By default, the code generated, is wrapped within a function called `predict_autoML`, which can be used as shown below after sourcing the R script.

```
preds <- predict_autoML(trainedModel = res$trainedModels$RandomForest_reduced$model,
                        x = full[1:100,])
```