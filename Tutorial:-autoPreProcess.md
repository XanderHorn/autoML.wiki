# Dataset

We will be using the `ks-projects-201801.csv` Kickstarter dataset off of www.kaggle.com (https://www.kaggle.com/kemical/kickstarter-projects) to demonstrate the functionality of `autoPreProcess`. The aim of providing `autoPreProcess` as a stand alone function, is to increase flexibility in the library and is intended to be used with `autoLearn`. 

`autoPreProcess` can to a degree be used for general quick cleaning of data for reporting and analysis when all feature engineering and some cleaning functions are turned off, but it is not it's intended use.

# Project Setup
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

Before running `autoPreProcess` let's investigate the dimensions of the dataset.

```
dim(full)

> dim(full)
[1] 378661     15
```
# autoPreProcess
```
res <- autoPreProcess(train = full,
                      id = "ID",
                      target = NULL)

```

Note that I did not specify a target feature in the code above, when a target feature is specified, that feature is kept unchanged throughout the entire `autoPreProcess` process else all features in the dataset will be cleaned and engineered.

# Objects returned from function

* data - Cleaned and engineered dataset
* dataSummary - Exploratory data analysis frame, great for understanding the dataset. Can be passed as an additional parameter in `autoLearn` as  `edaFrame`
* code - Pre-processing function to be used in conjunction with `autoLearn`

After `autoPreProcess` completed, the dimensions of the dataset changed considerably:
```
> dim(res$data)
[1] 378661    109
```

The function created a bunch of new features from the original dataset, granted not all might be useful but when combined with `autoLearn` a few "golden" features might appear. A total of 94 additional features were created.
