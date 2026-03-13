# Machine Learning Lab Work

A comprehensive collection of machine learning implementations and experiments covering fundamental algorithms and techniques. Each lab includes detailed explanations, implementations from scratch, and comparisons with standard library implementations.

## 📚 Labs Overview

### 1. Decision Tree Classification
**Directory:** `DecisionTree/`

Comparative study of Decision Tree classifiers using both built-in and custom implementations.

- Binary and multi-class classification
- Gini Impurity and Information Gain splitting criteria
- Feature importance analysis
- Tree visualization and pruning
- **Datasets:** Bank Marketing, Car Evaluation

### 2. PCA & K-Means Clustering
**Directory:** `PCA_Kmeans/`

Dimensionality reduction and unsupervised clustering analysis.

- Principal Component Analysis (PCA) for 10D, 3D, and 2D projections
- K-Means clustering with varying k values
- Elbow method and silhouette score for cluster selection
- Distance metric comparison (Euclidean, Manhattan, Mahalanobis)
- **Datasets:** Taiwanese Bankruptcy Prediction, Mice Protein Expression

### 3. Feature Selection
**Directory:** `FeatureSelection/`

Techniques for identifying and selecting relevant features to improve model performance.

- Filter, wrapper, and embedded methods
- Feature importance ranking
- Dimensionality reduction strategies

### 4. Naive Bayes Classification
**Directory:** `NaiveBayes/`

Probabilistic classification using Bayes' theorem.

- Gaussian, Multinomial, and Bernoulli Naive Bayes
- Text classification applications
- Probability estimation and smoothing

### 5. Linear Regression
**Directory:** `LinearRegression/`

Regression analysis for continuous target prediction.

- Simple and multiple linear regression
- Gradient descent optimization
- Model evaluation metrics (MSE, R², RMSE)
- Regularization techniques

### 6. Perceptron
**Directory:** `Perceptron/`

Single-layer neural network for binary classification.

- Perceptron learning algorithm
- Weight updates and convergence
- Linear separability analysis

### 7. Multi-Layer Feed-Forward Neural Network (Part 1)
**Directory:** `MLFFNN-1/`

Introduction to deep learning with multi-layer networks.

- Network architecture design
- Backpropagation algorithm
- Activation functions
- Training and validation

### 8. Multi-Layer Feed-Forward Neural Network (Part 2)
**Directory:** `MLFFNN-2/`

Advanced neural network concepts and optimization.

- Advanced optimization techniques
- Hyperparameter tuning
- Overfitting prevention
- Performance optimization

### 9. Gaussian Mixture Models - Classification
**Directory:** `GMM_classification/`

Probabilistic model for classification tasks.

- EM algorithm implementation
- Mixture component estimation
- Soft clustering and classification

### 10. Gaussian Mixture Models - Clustering
**Directory:** `GMM_clustering/`

Unsupervised learning with GMM for clustering.

- Cluster discovery in unlabeled data
- Model selection (number of components)
- Comparison with K-Means

## 🛠️ Technologies Used

- **Python 3.x**
- **NumPy** - Numerical computing
- **Pandas** - Data manipulation
- **Scikit-learn** - Machine learning library
- **Matplotlib** - Data visualization
- **Jupyter Notebook** - Interactive development

## 📋 Prerequisites

```bash
pip install numpy pandas scikit-learn matplotlib jupyter
```

## 🚀 Getting Started

1. Clone the repository:
```bash
git clone <repository-url>
cd <repository-name>
```

2. Navigate to any lab directory:
```bash
cd DecisionTree
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook
```

4. Open the `.ipynb` file and run the cells sequentially.

## 📊 Datasets

Most datasets are sourced from the **UCI Machine Learning Repository**, ensuring reproducibility and standard benchmarking. Each lab directory contains:
- Jupyter notebook with implementation
- PDF documentation with theoretical background
- Dataset files or links to download them

## 🎯 Learning Objectives

- Understand core machine learning algorithms from theory to implementation
- Compare library implementations with custom-built solutions
- Analyze model performance using appropriate metrics
- Visualize data patterns and model behavior
- Apply ML techniques to real-world datasets

## 📝 Lab Structure

Each lab typically includes:
1. **Objective** - Problem statement and goals
2. **Dataset Description** - Features, target variables, and characteristics
3. **Methodology** - Step-by-step implementation approach
4. **Built-in Implementation** - Using standard libraries
5. **Custom Implementation** - From-scratch coding
6. **Evaluation** - Performance metrics and comparison
7. **Visualization** - Plots and interpretations

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for improvements or additional implementations.

## 📄 License

This project is open source and available for educational purposes.

## 📧 Contact

For questions or suggestions, please open an issue in the repository.

---

**Note:** Each lab includes detailed PDF documentation explaining the theoretical concepts, mathematical foundations, and implementation details.
