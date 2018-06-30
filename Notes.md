## Ideas and conclusions

- Treat `log` of target rather than the direct value as the required prediction
    - Target variable is highly right-skewed. People [seem to think](https://www.kaggle.com/sudalairajkumar/simple-exploration-baseline-santander-value#345195) this will cause error if we simply take RMSE. Suggestion to use RMSLE (RMS Log Error) has been given.
- Feature importance can be understood by seeing correlations of columns (in training data) versus the target variable
- This seems to be [time series data](https://www.kaggle.com/mortido/digging-into-the-data-time-series-theory) which means techniques that relate to time series data should be used, I guess

### Questions to answer

1. Since 95% of values are zero and this is banking data, could it be that the values in each column represent daily transactions?


## Data

- Number of features: 4992 (some zero features in training data, but none in testing 🤷🏽‍♂️)
- Target feature: 1 (numerical)



### Data Split

4459 training, 49342 testing 

1. More than 95% of the values in the training set are zeroes
2. The log of the target has a much nicer distribution than the target value itself.


### Feature importance



## Kaggle Kernels

### BEST

Located [here](https://www.kaggle.com/tunguz/yaeda-yet-another-eda). Many useful insights on the data.
### scirpus "Cut and Run"

Located [here](https://www.kaggle.com/scirpus/cut-and-run) 

* Useful as a starting point for an actual prediction

### NanoMathias' "Exploration of training vs testing data"

Located [here](https://www.kaggle.com/nanomathias/distribution-of-test-vs-training-data).

1. Uses [t-SNE](https://lvdmaaten.github.io/tsne/) for analysis. This is the first I'm hearing about t-SNE, but it seems like it's a way to make sense of very high-dimensional data

### sudalairajkumar does some cool work

Located [here](https://www.kaggle.com/sudalairajkumar/simple-exploration-baseline-santander-value) 

Useful quote: "The distribution is **not actually normal (Gaussian), but they say it is okay since the plot of log target looks much more informative than the old one (where you do not actually see the shape of the distribution, only the fact that there are a lot of small values)**. As I understand, the tree-based feature importance estimation techniques are useful for feature selection for further usage of tree-based methods, which is widely used Gradient Boosting over Decision Trees, for example. There are many other approaches to estimate feature importance, for example, one can fit linear model and look into coefficients, apply l1 regularizer, etc."