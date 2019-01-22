
# Introduction

Welcome to the Wiki of autoML, we do hope you enjoy your time here! 

Whilst you are here, consider checking out my other library `autoEDA` here: https://github.com/XanderHorn/autoEDA

# Support my work

Please take a moment and consider contributing to the future development and support of `autoML`, `autoEDA` and any future work by checking out my Paypal and Patreon accounts.

**Patreon:** https://patreon.com/XanderHorn

**PayPal:** https://www.paypal.me/XanderHorn

# Library overview

Welcome to the Wiki of autoML. This library aims to automate various aspects of the traditional machine learning cycle. In a nut shell, the library automatically performs the following actions on any dataset:

* Data cleaning
    1. Encoding of incorrect missing values i.e. Unknown => NA
    2. Removal of duplicate observations
    3. Removal of constant, duplicate and features only containing missing values
    4. Correcting of feature/variable names
    5. Formatting of features/variables i.e. character => numeric
* Feature engineering
    1. Imputation and outlier clipping
    2. Categorical features sparse categories correction
    3. Categorical feature engineering i.e. one hot encoding, proportional encoding
    4. Flagging/Tracking features i.e. keeps track where missing data was observed
    5. Date and text feature engieering 
    6. Numerical feature transformations i.e. square root transformation
    7. Numerical feature interactions i.e. x1 / x2
    8. Unsupervised feature creation using k-means clustering
* Model training
    1. Automated target generation i.e. regression, unsupervised learning
    2. Automtated test and validation set creation
    3. Resampling of tuned models i.e. k-fold cross validation
    4. Tuning of models i.e. random search
    5. Different training targets i.e. balanced vs original vs reduced features
    6. Optimization of various performance metrics i.e. auc, brier
    7. Training plots i.e. learning curve, threshold 
    8. Parallel processing / multicore processing
    9. Various models included i.e. xgboost, lasso, knn
* Model interpretation
    1. Partial dependence plots
    2. Feature importance plots
    3. Local model interpretable plots
    4. Model feature/variable interaction plots
* Code generation 
    1. Code is generated whilst functions executes
    2. Code is adapted to each model that is trained and ready for production
    3. Code easily interpreted to lessen the black-box feeling
* Lower level functionality
    1. Most functions utilized in the main functions available for more flexibility