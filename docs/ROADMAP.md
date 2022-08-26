<a id="readme-top"></a>

# Roadmap

## Implementations

- [x] Scalers
    - [x] [StandardScaler](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [MinMaxScaler](https://github.com/jacksoon0804/tensorflow-stock-predict)
- [ ] Regularizations
    - [x] [L1](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [L2](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [ ] Batch Normalization
- [x] Activation functions
    - [x] [Sigmoid](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [ReLU](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [Linear](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [Softmax](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [TanH](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [ELU](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [Leaky ReLU](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [SoftPlus](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [SELU](https://github.com/jacksoon0804/tensorflow-stock-predict)
- [x] Loss functions
    - [x] [Binary Cross Entropy](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [Cross Entropy](https://github.com/jacksoon0804/tensorflow-stock-predict)
- [x] Metrics
    - [x] Regression Metrics
        - [x] [Mean Squared Error (MSE)](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [Root Mean Squared Error (RMSE)](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [Mean Absolute Error (MAE)](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [Median Absolute Error (MedAE)](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [Mean Absolute Percentage Error (MAPE)](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [Mean Squared Logarithmic Error (MSLE)](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [Max Error (ME)](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [R Squared (R2)](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] Classification Metrics
        - [x] [Accuracy](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [Precision](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [Recall](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [F1-Score](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [Confusion Matrix](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [ROC AUC Score](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [False Positive Rate (FPR)](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [True Positive Rate (TPR)](https://github.com/jacksoon0804/tensorflow-stock-predict)
- [x] Distances
    - [x] [Euclidean](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [Manhattan](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [Chebyshev](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [Minkowski](https://github.com/jacksoon0804/tensorflow-stock-predict)
- [x] Encoders
    - [x] [One-hot Encoding](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [Label Encoding](https://github.com/jacksoon0804/tensorflow-stock-predict)
- [x] Splitters
    - [x] [KFold](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [Stratify KFold](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [Train Test Split](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [Split Into Batches](https://github.com/jacksoon0804/tensorflow-stock-predict)
- [ ] Models
    - [ ] Isolation Forest
    - [ ] AdaBoost
        - [ ] AdaBoost Regressor
        - [ ] AdaBoost Classifier
    - [x] [Linear Regression](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [Logistic Regression](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] SVM
        - [x] [SVC](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [SVR](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] KNN
        - [x] [KNN Classifier](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [KNN Regressor](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [Naive Bayes](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] Random Forest
        - [x] [Random Forest Classifier](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [Random Forest Regressor](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] Decision Tree
        - [x] [Decision Tree Classifier](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [Decision Tree Regressor](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [Perceptron](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] MLP
        - [x] [MLP Classifier](https://github.com/jacksoon0804/tensorflow-stock-predict)
        - [x] [MLP Regressor](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [KMeans](https://github.com/jacksoon0804/tensorflow-stock-predict)
    - [x] [PCA](https://github.com/jacksoon0804/tensorflow-stock-predict)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Known Issues

- [x] Binary Labeling Issue in Perceptron Model
- [x] CI Unit test workflow not working (Numpy version error)
- [ ] MLP not working properly when dealing with a multiclass classification problem (I think it's a vanishing gradient problem)
- [ ] Sometimes the Logistic Regression model gets stuck (I think it's a vanishing gradient problem)
- [ ] Recursion error when max depth is None in the Decision Tree model
- [ ] Zero Division Warning in the Decision Tree code

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Enhancement

- [ ] Create visualization plots for all models (including for the training step)
- [ ] Create a function to print the Decision Tree and Random Forest Tree
- [ ] Optimize KNN code (looping functions and distance metrics taking too long)
- [ ] Improve testings (exclude redudant tests and add tests for model parameters)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
