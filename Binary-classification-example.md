# Introduction

We begin this tutorial by grabbing some training data off of Kaggle, note that we are using the data file named `ks-projects-201801.csv` found in the following link: https://www.kaggle.com/kemical/kickstarter-projects.

# Data read and libraries

`library(autoML)`

`library(autoEDA)`

`library(data.table)`

`full <- fread("ks-projects-201801.csv",
              stringsAsFactors = F,
              data.table = F)`

# Creating a binary target

Next we create a binary target off of a categorical feature for illustration purposes of the autoML library.

`full$binary_target <- ifelse(full$state %in% c("failed","canceled","suspended","undefined"),"failed","Success")`

`full$state <- NULL`

# Running autoML

After having read in the dataset and creating the target feature, autoML can now be called on the data.

`res <- autoML(train = full,
              target = "binary_target",
              id = "ID",
              trainMode = "reduced",
              models = "xgboost", 
              modelInterpretability = TRUE)`

The above code snippet will call other functions contained in the autoML library, i.e. autoPreProcess, autoLearn, autoInterpret. 

These functions will clean and engineer your data, write production code, setup a machine learning training framework and train the models and finally run model interpret-ability post model training.