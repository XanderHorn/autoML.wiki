# Introduction

`autoML` uses the aforementioned `mlr` library to train models and thus all model objects returned are `mlr` class model objects. Because the automated modelling functions in the library returns a list of objects, it is important to reference the relevant object when it is required to create predictions or use the model object for model interpretability.

# Model objects

The functions `autoML` and `autoLearn` returns a list of objects. Some of these objects are lists contained in lists, which can make navigating a bit confusing. 