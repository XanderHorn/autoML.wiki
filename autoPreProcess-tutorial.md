# Dataset

We will be using the `ks-projects-201801.csv` Kickstarter dataset off of www.kaggle.com (https://www.kaggle.com/kemical/kickstarter-projects) to demonstrate the functionality of `autoPreProcess`. The aim of providing `autoPreProcess` as a stand alone function, is to increase flexibility in the library and is intended to be used with `autoLearn`. 

`autoPreProcess` can to a degree be used for general quick cleaning of data for reporting and analysis when all feature engineering and some cleaning functions are turned off, but it is not it's intended use.

# Code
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

After reading in the data and loading the required libraries, the dataset can now be quickly prepared for analysis and modelling.

```
res <- autoPreProcess(train = full,
                      id = "ID",
                      target = NULL)

```

Note that I did not specify a target feature in the code above, when a target feature is specified, that feature is kept unchanged throughout the entire `autoPreProcess` process.