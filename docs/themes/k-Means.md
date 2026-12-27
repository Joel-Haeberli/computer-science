tags: #msc #jmsc #ml #unsupervised  #clustering #k-mean #k-means

# k-Means

links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]

---

## Idea

The idea of the k-Means algorithm is that we can link each data-point to a class by assigning the data-point to the nearest cluster / class (centroid). k-Means is besides being a popular clustering algorithm also one of the most basic ones. 

## Algorithm

1. Initialize the cluster centroids $\mu_1, ..., \mu_k \in \mathbb{R^d}$: Each of the centroids mirror one class. So a k-Means instance instantiated with 10 $\mu_i, i = 1,...,10$ will give you 10 classes / clusters.
2. Until the stopping criterion is met, do two steps
	1. Assign each $x^{(i)}$ input the nearest centroid $\mu_i$ like $$c^{(i)} \gets \arg \min_{j \in \{1,...,k\}} ||x^{(i)} - \mu_j||^2_2, i = 1,...,n$$
	2. Then for each non-empty cluster, update the centroid itself like $$\mu_j \gets \frac{\sum_{i = 1}^n \mathbb{1}\{c^{(i)} = j\} x^{(i)}}{\sum_{i = 1}^n \mathbb{1}\{c^{(i)} = j\}}, j = 1,...,k$$
Be aware that the centroids $\mu_i \in \mathbb{R}^d$ have the same dimension as the input $x^{(i)} \in \mathbb{R}$. This becomes logic when thinking of the $\mu_i$ as the center-point of a cluster of some $x_i^{(i)} \in X_i, i = 1,...,k$ and $X_i \subseteq X$. Geometrically this means that the centroid of the cluster is the point with the least squared error over all points belonging to the cluster. This also explains first steps which simply is the least square algorithm assigning the centroid which is closest to the point by calculating its least square error (which geometrically speaking represents a distance - [[Vectors#Magnitude / Norm / Length of a vector $ vec{a}$|length of a vector]] - therefore representing the distance to the nearest centroid).
### Stopping Criterion

k-Means stops, when centroids do not move / improve significantly anymore. What this exactly means, may depend on the specific data at hand. Think of it as some configurable threshold $\epsilon$. Theoretically you could also define it as the point where from one iteration to the next, the class-assignment map from step 1 does not change anymore. Then the model might have problems considering the general case and therefore suffer from underfitting.

---
links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]]  - [[themes/000 Index|Index]]