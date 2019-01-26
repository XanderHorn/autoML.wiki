## Available learners and metrics

To get a complete list of supported models/learners in autoML and autoLearn, run the following code:

```
availableLearners()


$`classifiers`
[1] "RandomForest" "XgBoost"      "Lasso"        "Ridge"        "MixtureModel" "Knn"          "NaiveBayes"  
[8] "Rpart"       

$regressors
[1] "RandomForest"  "XgBoost"       "LinearRegr"    "Mars"          "PenalizedRegr"

$cluster
[1] "kmeans" "cmeans" "em"
```

Note that when specifying a specific model, the library is not case sensitive, meaning you can reference `XgBoost` in anyway you want i.e. `Xgboost`, `xgboost`, `XgBoOst` etc.

For a complete list of performance measure supported in autoML and autoLearn, run the following code:

```
availableMetrics()

$`binary`
[1] "auc"              "accuracy"         "balancedAccuracy" "brier"            "f1"               "meanPrecRecall"  
[7] "logloss"         

$multiclass
[1] "auc"              "accuracy"         "balancedAccuracy" "brier"            "logloss"         

$regression
[1] "rsq"              "rmse"             "meanError"        "meanPercentError"

$cluster
[1] "db"         "dunn"       "silhouette" "fstat"     
```
Note that when specifying a specific performance metic, the library is not case sensitive, meaning you can reference `logloss` in anyway you want i.e. `LogLoss`, `logloss`, `LoGlOsS` etc.

## Using the available learners and metrics in the respective functions

Say for example we wanted to test autoML on the iris dataset and cluster the dataset, we can run the following code snippet:

```
res <- autoML(train = iris[,-5], 
              clusters = 3) # We know that iris has 3 clusters, thus find best learner according to number of clusters

res$result
   Model Metric TrainMode  Train Validation Resamples ResamplesStDev NrClusters OverfitIndex
1 kmeans   dunn      full 0.7370     0.7593    0.9009         0.1342          3       0.0303
2 cmeans   dunn      full 0.2190     0.7593    0.2938         0.1299          3       2.4671
3     em   dunn      full 0.2834     0.2147    0.4736         0.2936          3       0.2424

```

As default autoML uses the `dunn index` for assessing cluster performance, if we wanted to change this to the `silhouette index` metric and only wanted to run kmeans clustering, we can alter the code as follows:

```
res <- autoML(train = iris[,-5], 
              clusters = 3,
              models = "kmeans",
              perfMetric = "db")

res$result
   Model Metric TrainMode Train Validation Resamples ResamplesStDev NrClusters OverfitIndex
1 kmeans     db      full 0.558     0.5241    0.5235         0.0679          3       0.0608
```

