tags: #msc #jmsc #ml #kernels #kernel

# Kernel

links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]

---
## Kernels

The motivation for kernels is the improvement of performance when we have [[Supervised Learning#Cost function / Objective function / Loss function|Loss Function]] which can be reduced to a dot product. Then we can replace the actual dot product (in a potentially very high dimensional space) with a Kernel which allows to calculate the loss faster (because it transforms the high dimensional problem to a low dimensional one). This can matter a lot in [[1400 ML MOC|ML]] since the loss will be calculated over and over again (see [[Principles of Estimation Optimization Methods#Gradient Descent|GD]]).

Mathematically: Don't choose features manually. Calculate a classifier over a theoretically infinite set of features $\phi(x) \in \mathbb{R}^{\infty}$ and choose the optimal transformation for feature attributes $x$. We will now see a overloading of $K$. $K$ can be a *kernel function* or a *kernel matrix*. 

### Kernel Function

$$
K: \mathcal{X} \times \mathcal{X} \to \mathbb{R}, \mathcal{X} \in \mathbb{R}^d \ the\ input\ space
$$
This means a kernel function is a function over the input vector producing a real valued number. There are several frequently used kernel functions. The Kernel function is also called **Mapping function**, or **Feature mapping**.

#### Homogeneous Polynomial Kernel

$$
K(x, z) = (x^T z)^2 = \langle \phi(x), \phi(z) \rangle
$$

#### Inhomogeneous Polynomial Kernel

$$
K(x, z) = (x^T z+c)^k, k \in \mathbb{N_+}\ the\ degree, c \in \mathbb{R} \geq 0
$$

#### Gaussian Kernel

$$
K(x,z) = exp(-\frac{||x-z||^2}{2 \sigma^2})
$$

It is interesting to see that this kernel function can represent similarity of two input vectors $x,z$. When they are very similar, the exponent becomes bigger (take care about the minus in front). If the input vectors are less similar, the exponent becomes smaller.

### Kernel Matrix

A kernel matrix is a matrix $K$ which represents the results of a kernel function $K(x,z) = K(x_i, x_j)$. The kernel matrix is therefore defined as:

$$
K_{ij} = K(x^{(i)}, x^{(j)}), i,j = 1,...,n
$$

A often used kernel matrix is the [[Special Matrices#Gram Matrix|Gram Matrix]].

Which kernels are valid kernels?

1. $K \in \mathbb{R}^{n \times n}$ is symmetric 
2. $K \in \mathbb{R}^{n \times n}$ is positive semidefinite (PSD)
### Mercer's Theorem

Mercer's theorem states that a symmetric (kernel) function $K: \mathcal{X} \times \mathcal{X} \to \mathbb{R}$ admits a feature map $\phi(x)$ which satisfies $K(x,z) = \langle \phi(x), \phi(z) \rangle$ exactly when for every $x^{(i)}, i = 1,...,n$ the [[Special Matrices#Gram Matrix|Gram Matrix]] is positive semidefinite (PSD).

---
links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]]  - [[themes/000 Index|Index]]