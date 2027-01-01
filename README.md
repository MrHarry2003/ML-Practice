# ML Practice

This repository contains machine learning projects evaluated on different datasets, plus a `Machine-Learning-Algorithms` folder for algorithms implemented from scratch. More projects will be added over time.

## Projects

- [Titanic survival prediction](./titanic-ml): A classification project using **Logistic Regression** to predict passenger survival. It explores the Titanic dataset, prepares features such as sex, age, passenger class, fare, and port of embarkation, then evaluates the model with a train/test split and cross-validation.

- [NYC Yellow Taxi Trips](./nyc-yellow-taxi-trips): An exploratory regression project using the **September 2026 NYC Yellow Taxi dataset** to predict taxi fare. The introductory `notebook.ipynb` focuses on Linear Regression, while `best-model-notebook.ipynb` expands on data cleaning and feature encoding, compares and tunes baseline models, and evaluates ensemble methods. Gradient Boosting achieves the best cross-validation RMSE.

- [Hotel booking demands](./hotel-booking-demands): An exploratory classification and data analysis project using the Hotel Booking Demand dataset to study reservation patterns, customer behavior, and booking cancellations.

- [Diabetes progression regression](./diabetes-regression): A regression project comparing **Linear, Ridge, Lasso and Elastic Net** models with degree-2 polynomial features to predict disease progression. It includes EDA, repeated k-fold cross-validation and coefficient comparison, showing how regularisation reduces overfitting.

## Machine Learning Algorithms

- [K-Nearest Neighbors (KNN)](./Machine-Learning-Algorithms/KNN.ipynb): Implemented KNN from scratch using NumPy, including Euclidean distance calculations, nearest-neighbor selection, and majority voting. Evaluated the classifier on Kaggle's breast cancer dataset.

- [K-Means Clustering](./Machine-Learning-Algorithms/K-means-clustering.ipynb): Implemented K-Means from scratch using NumPy, including Euclidean distance calculations, cluster assignment, and centroid updates. Evaluated it visually on a randomly generated dataset.

- [DBSCAN](./Machine-Learning-Algorithms/DBSCAN.ipynb): Implemented density-based clustering from scratch using NumPy, including eps-neighborhood searches, core-point detection, density-connected cluster formation, border-point handling, and noise identification. Evaluated it on a randomly generated two-moon dataset.

- [Hierarchical Clustering](./Machine-Learning-Algorithms/hierarchical-clustering.ipynb): Implemented agglomerative hierarchical clustering from scratch using NumPy, with Ward linkage, dendrogram construction, and silhouette-score evaluation. Evaluated it on a randomly generated blob dataset.

## Data Sources

- **Breast cancer diagnosis:** [Kaggle - Breast Cancer Wisconsin (Diagnostic) Data Set](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data)
- **Titanic:** [Kaggle - Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic)
- **NYC Yellow Taxi Trips:** [NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) - September 2026 Yellow Taxi trip records
- **Hotel booking demands:** [Kaggle - Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
- **Diabetes progression:** [scikit-learn - Diabetes dataset](https://scikit-learn.org/stable/datasets/toy_dataset.html#diabetes-dataset)