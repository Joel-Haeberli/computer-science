tags: #msc #jmsc #ml #mathematics #math #linalg #decomposition #matrix #matrices 

# Decompositions

links: [[1100 MATH MOC|Math MOC]] - [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]

---

## General 

In general a decomposition of  a [[Matrices|matrix]] $A \in \mathbb{R}^{n \times m}$ decomposes the matrix into several matrices. There exist various decompositions. This list contains some, which I came across during my studies. A decomposition often describes the multiplication of matrices with a specific structure.

## Singular Value Decomposition (SVD)

The singular value decomposition is for a composed matrix $X_c \in \mathbb{R}^{m \times n}$ as follows:
$$
X_c = U \Sigma V^T \\ \\
U \in \mathbb{R}^{m \times m} \\
\Sigma \in \mathbb{R}^{m \times n} \\
V \in \mathbb{R}^{n \times n} $$
Geometrically $U, V$ are rotations and $\Sigma$ a scaling matrix. Geometrically SVD therefore means rotate, scale, rotate.
Also the $\Sigma$ is not randomly chosen. In the [[Distributions#Multivariate Normal Distribution|normal distribution]] $\Sigma$ refers to the covariance matrix. In SVD $\Sigma$ also describes "how variant" (co-variant) certain points (columns) are to each other. Remark that in SVD $\Sigma$  is always a [[Matrices#Diagonal|diagonal matrix]].

## LU Decomposition


## QR Decomposition


## Cholesky Decomposition



---
links: [[1100 MATH MOC|Math MOC]] - [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]