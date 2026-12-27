tags: #msc #jmsc #ml #unsupervised

# Unsupervised Learning

links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]

---

## Finding $P(x, \theta)$

In contrast to [[Supervised Learning|supervised learning]], in **un**supervised learning we *do not get* labels. All we get is the inputs $X$. The task of unsupervised learning is then to find patterns in order to predict $y$ by finding or modelling a good $P(x, \theta)$.

## Clustering - Intuition

The idea of clustering is to group data points into so called clusters which are close to one another. Like this we can classify to which group a certain data-point belongs and like this we can implement classification models based on the locations of data-points. A data-points belongs to the class / group / cluster which's center lies next to it. For this each data point is assigned a center which designates its class. Each class has its own center. To which center / class belongs, is decided by comparing the distance of a data-point to all the centers. The data-point belongs to the class with the lowest distance to its center.

Clustering is a technique used in [[Unsupervised Learning|unsupervised learning]], where we try to classify data when we only get the input values, but don't know which are accurate predictions (outputs) for the respective inputs.

The two clustering techniques  discussed are [[k-Means]] and [[Gaussian Mixture Models (GMM)]] which differ in the way of how they measure the distance of a point to the centers (which is also the interesting factor in clustering techniques).

---
links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]]  - [[themes/000 Index|Index]]