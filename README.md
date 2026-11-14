<div align="center">

# 🦁 K-Nearest Neighbors (KNN) — Interactive Masterclass & Visualizer
### **Lindenwood University — Interactive Data Science & Machine Learning Masterclass**

[![Live Interactive Lab](https://img.shields.io/badge/Launch_Interactive_Lab-Live_Demo-C5B358?style=for-the-badge&logo=googlechrome&logoColor=black)](https://sagarkalauni.github.io/knn/)
[![Course](https://img.shields.io/badge/Course-DSCI_35600-000000?style=for-the-badge&logo=academia&logoColor=C5B358)](#)
[![Author](https://img.shields.io/badge/Faculty-Sagar_Kalauni,_M.S.-1E293B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SagarKalauni)

</div>

---

## 📖 Overview

An interactive visual simulation of **K-Nearest Neighbors (KNN)**, a foundational non-parametric, instance-based learning algorithm. Students can drag query points across the 2D feature canvas, inspect the $K$ closest training neighbors, switch distance metrics, and observe how varying $K$ reshapes the decision boundary.

> 🔗 **Launch the Live Interactive Application:** [**https://sagarkalauni.github.io/knn/**](https://sagarkalauni.github.io/knn/)

---

### 📐 Mathematical Formulation

Given a query point $\mathbf{x}_q \in \mathbb{R}^d$, KNN identifies the set $\mathcal{N}_K(\mathbf{x}_q)$ of the $K$ closest training observations under a chosen Minkowski ($L_p$) distance metric:

$$d_p(\mathbf{x}_q, \mathbf{x}_i) = \left( \sum_{j=1}^{d} \left| x_{qj} - x_{ij} \right|^p \right)^{1/p}$$

- **Euclidean Distance ($p = 2$):** $d_2(\mathbf{x}_q, \mathbf{x}_i) = \sqrt{\sum_{j=1}^d (x_{qj} - x_{ij})^2}$
- **Manhattan Distance ($p = 1$):** $d_1(\mathbf{x}_q, \mathbf{x}_i) = \sum_{j=1}^d |x_{qj} - x_{ij}|$

**Posterior Class Probability & Prediction:**
$$\hat{P}(Y = c \mid \mathbf{x}_q) = \frac{1}{K} \sum_{\mathbf{x}_i \in \mathcal{N}_K(\mathbf{x}_q)} \mathbb{I}(y_i = c), \qquad \hat{y} = \underset{c}{\arg\max} \, \hat{P}(Y = c \mid \mathbf{x}_q)$$

---

## ✨ Key Interactive Features

- **Live Query Point Probing:** Drag the test point anywhere in the plane to see dynamic distance radii and neighbor links.
- **Hyperparameter $K$ Slider ($K=1$ to $N$):** Contrast fragmented, high-variance Voronoi islands at $K=1$ against smooth, high-bias boundaries at large $K$.
- **Distance Metric Comparison:** Switch between Euclidean ($L_2$), Manhattan ($L_1$), and distance-weighted voting.
- **Full Decision Region Tessellation:** Real-time background classification map.

---

## 🎓 Pedagogical & Course Context

- **Institution:** Lindenwood University (*College of Science, Technology, and Health*)
- **Course Curriculum:** DSCI 35600 — Machine Learning
- **Instructor & Author:** **Sagar Kalauni, M.S.** (*Full-Time Faculty in Data Science*)
- **Tech Stack:** HTML5, Tailwind CSS, **D3.js** (Dynamic Data Visualization), **MathJax** (LaTeX Mathematical Rendering), Vanilla ES6+ JavaScript (Zero-Dependency Client-Side Execution).

---

## 🚀 Running Locally

Because this visualizer is engineered as a self-contained, zero-build client-side application, you can run it immediately in any modern browser:

```bash
# Clone the repository
git clone https://github.com/SagarKalauni/knn.git

# Navigate into the project directory
cd knn

# Open index.html directly in your browser or serve locally:
python -m http.server 8000
```

---

## 🔗 Explore the Complete Interactive Masterclass Suite

| Module | Topic | Live Link |
| :--- | :--- | :---: |
| **Linear Regression** | Ordinary Least Squares & Residual Minimization | [Launch](https://sagarkalauni.github.io/linear-regression/) |
| **Logistic Regression** | Sigmoid Probabilities & Binary Cross-Entropy | [Launch](https://sagarkalauni.github.io/logistic-regression/) |
| **Regularization ($L_1 / L_2$)** | Lasso vs. Ridge Constraint Geometry | [Launch](https://sagarkalauni.github.io/Regularization/) |
| **K-Nearest Neighbors** | Instance-Based Learning & Distance Metrics | [Launch](https://sagarkalauni.github.io/knn/) |
| **Support Vector Machine** | Maximum-Margin Hyperplanes & Soft Margin $C$ | [Launch](https://sagarkalauni.github.io/support-vector-machine/) |
| **RBF Kernel SVM** | Non-Linear Kernel Trick & $(\gamma, C)$ Tuning | [Launch](https://sagarkalauni.github.io/rbf-kernel-svm/) |
| **Decision Tree (CART)** | Recursive Splitting, Gini & Entropy | [Launch](https://sagarkalauni.github.io/decision-tree/) |
| **Random Forest** | Bagging & Ensemble Variance Reduction | [Launch](https://sagarkalauni.github.io/random-forest/) |
| **Voting Classifier** | Hard Majority vs. Soft Probability Voting | [Launch](https://sagarkalauni.github.io/voting-classifier/) |
| **K-Means Clustering** | Lloyd's Algorithm, Voronoi & Elbow WCSS | [Launch](https://sagarkalauni.github.io/k-mean-clustering/) |
| **Confusion Matrix** | Precision, Recall, Specificity & $F_1$-Score | [Launch](https://sagarkalauni.github.io/confusion-matrix/) |
| **Confidence vs. Prediction Intervals** | Mean Response vs. Individual Uncertainty | [Launch](https://sagarkalauni.github.io/confidence-and-prediction-interval/) |
| **Bootstrapping** | Non-Parametric Resampling with Replacement | [Launch](https://sagarkalauni.github.io/bootstrap/) |
| **Q-Q Plot** | Gaussian Normality & Tail Diagnostics | [Launch](https://sagarkalauni.github.io/qq-plot/) |
| **Train-Test Split & CV** | Holdout Partitioning & $K$-Fold Cross-Validation | [Launch](https://sagarkalauni.github.io/split/) |
| **One-Hot Encoding** | Categorical Expansion & Dummy Variable Trap | [Launch](https://sagarkalauni.github.io/one-hot-encoding/) |

---

<div align="center">
  <sub>Developed with ❤️ for Data Science students by <a href="https://github.com/SagarKalauni">Sagar Kalauni</a> · <a href="https://sagarkalauni.github.io">Portfolio</a></sub>
</div>
