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

# Calling autoML

Now that our dataset has been ingested into R, we can call `autoML` in unsupervised mode. To speed up the process we only run clustering on the first 1000 of observations, for demonstration purposes only.

```
res <- autoML(train = full[1:1000,],
              id = "ID")

```

As mentioned before, when no target is specified `autoML` will run in unsupervised mode. Notice that the `clusters` argument has not been given a value, thus `autoML` will search for the number of clusters which returns the best performance. 

This can be problematic and is generally not recommended to leave the `clusters` argument as NULL, since the more clusters specified the better the performance will be. It is also important to notice that generally when a user performs unsupervised learning, that the user already has a number of clusters in mind. 

# Clustering results

```
res$result
   Model Metric TrainMode  Train Validation Resamples ResamplesStDev NrClusters OverfitIndex
1 kmeans   dunn      full 0.1033     0.1125    0.1743         0.0085          2       0.0891
2 cmeans   dunn      full 0.0938     0.0989    0.1472         0.0216          9       0.0544
3     em   dunn      full 0.0856     0.0813    0.1019         0.0194          2       0.0502
```

When looking at the results of `autoML`, we immediately see that two of the algorithms identified two clusters in the data whilst the third identified nine clusters in the data. As mentioned above, it is best practice to set the number of clusters before running `autoML` in unsupervised mode. It is also important to limit the amount of data for clustering as objects might become too large to store in memory and fail.
