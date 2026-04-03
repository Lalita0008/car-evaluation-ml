# 🚗 Car Evaluation Prediction using Decision Tree Classifier

## 📌 Project Overview

This project focuses on building a **Machine Learning model** to predict car evaluation categories using the **Decision Tree Classifier**.

The model is trained on the **Car Evaluation dataset**, where different features of cars (like buying price, maintenance cost, safety, etc.) are used to classify the car into categories.

---

## 🎯 Objective

* To understand and implement **Decision Tree Classifier**
* To compare **Gini Index vs Entropy**
* To evaluate model performance and check **overfitting/underfitting**
* To visualize decision trees for better understanding

---

## 📂 Dataset Information

The dataset contains the following features:

* **buying** → Buying price of the car
* **maint** → Maintenance cost
* **doors** → Number of doors
* **persons** → Capacity of persons
* **lug_boot** → Luggage boot size
* **safety** → Safety level
* **class** → Target variable (Car Evaluation)

---

## ⚙️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 🔄 Project Workflow

### 1. Data Loading

* Loaded dataset using Pandas
* Checked shape, structure, and null values

### 2. Data Preprocessing

* Renamed columns
* Checked categorical value distribution
* Handled data types

### 3. Feature Engineering

* Split dataset into:

  * **Features (X)**
  * **Target (y)**

### 4. Train-Test Split

* Used `train_test_split`
* 67% training, 33% testing

### 5. Encoding

* Applied **Label Encoding** on categorical features

### 6. Model Building

#### 🌿 Decision Tree with Gini Index

* Criterion: `gini`
* Max Depth: 3

#### 🌳 Decision Tree with Entropy

* Criterion: `entropy`
* Max Depth: 3

---

## 📊 Model Evaluation

* Accuracy Score (Training & Testing)
* Comparison of:

  * Training Accuracy
  * Testing Accuracy
* Overfitting/Underfitting Analysis

---

## 🌲 Visualization

* Visualized decision trees using:

  * `sklearn.tree.plot_tree()`
* Helps in understanding:

  * Decision rules
  * Feature importance

---

## 📈 Results

* Both **Gini** and **Entropy** models were tested
* Performance compared based on accuracy
* Observed model generalization using training vs testing scores

---

## 🚀 How to Run the Project

1. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

2. Run the notebook:

```bash
jupyter notebook Decision_tree_classifier.ipynb
```

---

## 📌 Key Learnings

* Difference between **Gini vs Entropy**
* Handling **categorical data**
* Detecting **overfitting**
* Visualizing decision trees

---

## 🔮 Future Improvements

* Try other models like:

  * Random Forest 🌲🌲
  * Logistic Regression
* Hyperparameter tuning
* Use cross-validation for better accuracy

---

## 🙋‍♀️ Author

**Lalita Jhapate**

---

💡 “Turning data into decisions using Machine Learning.”
