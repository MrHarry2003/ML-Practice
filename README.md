# ML Practice

This repository is where I practice machine learning. More projects will be added over time.

## Projects

- [Titanic survival prediction](./titanic-ml): A classification project using **Logistic Regression** to predict passenger survival. It explores the Titanic dataset, prepares features such as sex, age, passenger class, fare, and port of embarkation, then evaluates the model with a train/test split and cross-validation.

- [NYC Yellow Taxi Trips](./nyc-yellow-taxi-trips): An exploratory regression project using the **September 2026 NYC Yellow Taxi dataset** to predict taxi fare. The introductory `notebook.ipynb` focuses on Linear Regression, while `best-model-notebook.ipynb` expands on data cleaning and feature encoding, compares and tunes baseline models, and evaluates ensemble methods. Gradient Boosting achieves the best cross-validation RMSE.

- [Hotel booking demands](./hotel-booking-demands): An exploratory classification and data analysis project using the Hotel Booking Demand dataset to study reservation patterns, customer behavior, and booking cancellations.

- [Diabetes progression regression](./diabetes-regression): A regression project comparing **Linear, Ridge, Lasso and Elastic Net** models with degree-2 polynomial features to predict disease progression. It includes EDA, repeated k-fold cross-validation and coefficient comparison, showing how regularisation reduces overfitting.

## Data Sources

- **Titanic:** [Kaggle - Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic)
- **NYC Yellow Taxi Trips:** [NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) - September 2026 Yellow Taxi trip records
- **Hotel booking demands:** [Kaggle - Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
- **Diabetes progression:** [scikit-learn - Diabetes dataset](https://scikit-learn.org/stable/datasets/toy_dataset.html#diabetes-dataset)