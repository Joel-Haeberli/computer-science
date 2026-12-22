tags: #msc #jmsc #ml #classification #svm #support-vector-machine

# Support Vector Machines (SVM)

links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]

---

## Support Vector Machines (SVM)

Goal: SVM allow us to learn decision boundaries which are not linear, by expanding the input vector $x$ using a function $\phi(x)$. The function $\phi$ is called a *feature map*. The original input $x$ is called *attributes*, while the expanded form $\phi(x)$ using the feature map is called the *features variables*.

## Notation

To discuss SVM we need a little different notation to write classifiers and we will no longer classify classes to labels $y^{(i)} \in \{0,1\}$ but instead to $y^{(i)} \in \{-1, 1\}$ :

$$
h_{w,b}(x) = g(w^T + b)

\\
\\
\\
\\

g(z) = 1,\ if\ z \geq 0

\\
\\

g(z) = -1,\ if\ z < 0\ (otherwise)

\\
\\

b\ is\ the\ previous\ \theta_0 = 1\ (x_0 = 1)

\\
\\

w = [\theta_1...\theta_d]^T
$$



## Margin classifiers

A margin classifier is a function which tries to classify inputs using minimal distances to a predefined decision boundary.
### Functional margin

The functional margin is the information of "how well / accurately" a classification function is able to classify an input $x$. A bigger margin indicates a better separation of classes, because the distance from the boundary to the nearest elements is bigger and therefore the classification is more clear.

Given a hypothesis $h(\theta^T x+b), \theta, x \in \mathbb{R}^n, b \in \mathbb{R}$, the functional margin of $y^{(i)}$ and $(\theta,b)$ with respect to $(x^{(i)}, y^{(i)})$ being a training sample,  is defined as:

$$
\hat{\gamma}^{(i)} = y^{(i)} (w^T x^{(i)} + b)
$$
Be aware that $w^T x+b$ is a hyperplane and therefore separates classes.

### Optimal margin classifier

The overall functional margin over all training samples is defined to be the smallest function margin of all individual margins:

$$
\hat{\gamma} = \min_{i = 1,...,n} \hat{\gamma}^{(i)}
$$
### Geometric margin classifier


## Separable vs. Inseparable
### Separable Case

Classes do not mix and can be separated using a decision boundary using a hyperplane.

### Inseparable Case

Classes do mix and a hyperplane does not properly install / represent a decision boundary.

---
links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]