# Support Vector Machines (SVM) Project

## Project Overview
This project applies **Support Vector Machines (SVM)**, a supervised learning algorithm used for classification tasks, to the famous **Iris dataset**. The main objective is to classify iris flowers into three species: **Setosa, Versicolor, and Virginica** based on sepal and petal measurements.

The Iris dataset contains **150 samples** (50 per species) with the following features:

- Sepal length (cm)  
- Sepal width (cm)  
- Petal length (cm)  
- Petal width (cm)  

---

## Methodology

### 1. Exploratory Data Analysis
Visualization was performed to understand the data distribution and relationships between features:

- **Pairplot** to observe feature correlations and separability of species.  
- **KDE plot** for Setosa flowers to visualize the distribution of sepal dimensions.

These plots highlighted that **Setosa** is easily separable, while Versicolor and Virginica overlap in some dimensions.

### 2. Train-Test Split
The dataset was split into training and testing sets to evaluate model performance. This ensures that the model is tested on unseen data.

### 3. Model Training
A basic **SVM classifier** was trained on the training data. SVM works by finding an optimal hyperplane that separates classes with maximum margin. 

### 4. Model Evaluation
Predictions were evaluated using a **confusion matrix** and **classification report**, providing insight into:

- Accuracy  
- Precision  
- Recall  
- F1-score  

Initial results showed **good performance**, with most classes correctly classified. The Versicolor class had slightly lower recall due to some overlapping points with Virginica.

### 5. Hyperparameter Tuning with GridSearch
To improve model performance, **GridSearchCV** was used to tune the parameters:

- `C` values: [0.1, 1, 10, 100]  
- `gamma` values: [1, 0.1, 0.01, 0.001]  

This allowed the model to select the best combination of parameters for separating the classes effectively.

### 6. Retraining and Evaluation
The SVM was retrained with the optimal parameters found via GridSearchCV. Predictions on the test set were evaluated again using the confusion matrix and classification report.

---

## Results and Conclusion

- The initial SVM achieved **~89% accuracy**, with perfect classification for Setosa and slightly lower performance for Versicolor and Virginica.  
- Hyperparameter tuning with GridSearch improved the model to **96% accuracy**, with more balanced precision and recall across all classes.  
- SVM effectively handled this multi-class classification problem, and the model successfully distinguished between the three iris species.  
- The project demonstrates that SVM, combined with careful **parameter tuning**, can produce highly accurate classification models even for small datasets.

**Key Takeaways:**

1. Visual exploration helps identify easily separable classes and overlapping regions.  
2. SVM is robust for multi-class classification tasks.  
3. Hyperparameter tuning is essential to optimize performance without overfitting.  
4. Confusion matrices and classification reports are critical for evaluating classifier performance.
