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

```
full$binary <- ifelse(full$state %in% c("canceled","failed","suspended","undefined"), 0, 1)
full$state <- NULL
```

We create the same binary target again for demonstration purposes. 

The main reason for not utilising `autoML` in this scenario is to provide more flexibility to the user. The user can thus decide if they want to do the modelling or the data cleaning and feature engineering on their own. The user can also choose to use both `autoPreProcess` and `autoLearn` but would like to get a better idea of the data before the models are trained and potentially add/remove a feature or two.

# Calling autoPreProcess

Next up we call `autoPreprocess` to clean up and engineer the dataset. 

```
res <- autoPreProcess(train = full,

```