SVM from Scratch - Iris Dataset

Description:
Python implementation of a Support Vector Machine (SVM) classifier from scratch for binary classification (Setosa vs Non-Setosa) with decision boundary visualization. Validated against scikit-learn’s SVC.

Features:

Custom SVM class with gradient descent

Decision boundary plotting with matplotlib

Predict new samples

Compare results with scikit-learn SVM

Requirements:

pip install numpy matplotlib scikit-learn


Usage:

svm = SVM(lr=0.001, lam=0.01, n_iters=1000)
svm.fit(X, y)
plot_decision_boundary(X, y, svm)
predictions = svm.predict(new_samples)


Output Example:

Predictions: [-1  1]
