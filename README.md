# K-Nearest-Neighbours
# 📍 Classification with K-Nearest Neighbors (KNN)

This repository demonstrates the implementation of the **K-Nearest Neighbors (KNN)** algorithm. KNN is a non-parametric, lazy learning algorithm used for classification that works by finding the most similar data points (neighbors) to a new input and assigning a label based on majority consensus.

---

## 🛠️ The Classification Stack
* **Python**: Core logic.
* **Scikit-Learn**: For the `KNeighborsClassifier`, the **Iris dataset**, and performance metrics.
* **Pandas & NumPy**: For data manipulation and feature engineering.
* **Matplotlib & Seaborn**: To visualize the data distribution and the **Confusion Matrix**.

---

## 🧠 Key Concepts Implemented

### 1. The Distance Metric
KNN relies on calculating the distance between points to determine similarity. In this project, I used:
* **Euclidean Distance:** The "straight-line" distance between two points in Euclidean space.
* **K-Value Selection:** Experimented with the number of neighbors ($K$) to find the balance between underfitting and overfitting.

### 2. Feature Visualization
* Visualized the Iris dataset using **Scatter Plots** to observe how different species (Setosa, Versicolor, Virginica) naturally cluster based on sepal and petal measurements.

### 3. Performance Evaluation
* **Model Accuracy:** Achieved high precision by training the model on the labeled Iris dataset.
* **Confusion Matrix:** Implemented a heatmap to see exactly where the model succeeded and where it misclassified samples.
* **Classification Report:** Generated detailed metrics including **Precision**, **Recall**, and **F1-Score** for each class.

---

## 📈 Why use KNN?
KNN is highly intuitive and effective for:
* **Recommendation Systems:** Finding similar users or products.
* **Pattern Recognition:** Identifying handwriting or images based on similar training examples.
* **Simplicity:** It requires no "training" phase in the traditional sense, as it uses the entire dataset to make predictions.



---

## 🚀 How to Run

1. **Clone the repo:**
   ```bash
   git clone [https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git](https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git)
