# Breast-Cancer-Diagnosis-Prediction-using-K-Nearest-Neighbors-KNN-and-K-Means-Clustering-
Problem Overview

The objective of this project is to classify breast cancer cases into benign and malignant categories using two machine learning techniques: K-Nearest Neighbors (KNN) for supervised classification and K-Means clustering for unsupervised pattern discovery.

Data Preprocessing Steps

To ensure the dataset was ready for accurate model training and analysis, several preprocessing steps were applied:

1. Encoding the Diagnosis Label

The diagnosis column, originally containing the labels “M” (malignant) and “B” (benign), was converted into numeric format for model compatibility:

Malignant → 1

Benign → 0

2. Removing Non-Contributory Columns

Two columns were eliminated from the dataset:

id — contains unique identifiers with no predictive value.

Unnamed: 32 — consisted entirely of null values and contributed no useful information.

3. Handling Missing Data

After cleaning the unnecessary columns, the dataset was inspected for missing entries. Any remaining rows or columns containing null values were removed to maintain the quality and reliability of the dataset.

4. Feature Scaling Using Min–Max Normalization

All feature columns (except the encoded diagnosis label) were normalized using the Min–Max method.
This technique scales values to the range 0 to 1, ensuring that:

All features contribute equally during distance calculations

Algorithms like KNN and K-Means, which rely heavily on distances, perform more effectively

5. Splitting the Dataset

The cleaned and normalized dataset was divided into:

80% training data — for learning patterns

20% testing data — for evaluating how well the model generalizes to unseen samples

Algorithms Applied
1. K-Nearest Neighbors (KNN) – Classification

KNN is a supervised learning method that assigns a class to a sample based on the majority label of its closest neighbors. It works well with normalized data and is effective for binary classification tasks like this one.

2. K-Means Clustering – Unsupervised Learning

K-Means groups samples into two clusters, aiming to uncover natural structure within the data. In this case, it helps visualize how well malignant and benign cases separate based on their feature similarities.

Model Performance

The KNN classifier was evaluated using the testing portion of the dataset. The results were:

Accuracy: 0.9649

Precision: 0.9535

Recall: 0.9535

F1-Score: 0.9535

The high values across all metrics show that the KNN model performs strongly, correctly identifying cancer cases with both precision and consistency. Additionally, K-Means clustering produced clear separation between benign and malignant groups, demonstrating that the dataset naturally supports this classification task.
