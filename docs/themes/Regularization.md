
tags: #msc #jmsc #ml #unsupervised

# Regularization

links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]

---

## Prevent Overfitting

When training a model, overfitting must be prevented. This is the point where Regularization comes into play. Regularization is very simplified described as adding a Regularizer $R(\theta)$ to the [[Supervised Learning#Cost function / Objective function / Loss function|objective function]] $J(\theta)$ like:

$$
J_\lambda(\theta) = J(\theta) + \lambda R (\theta)
$$
We call $J_\lambda(\theta)$ the regularized loss and $\lambda \geq 0$ the regularization parameter. The regularizer $R(\theta)$ is usually nonnegative. $\lambda$ controls "how much" the objective $J(\theta)$ is regularized. When $\lambda$ is zero the objective is not regularized at all, when $\lambda$ becomes large or very large the objective is on the other hand strongly regularized. The regularizer can also be seen as a penalty or penalty function, preventing the loss to become too extreme and therefore overemphasize a certain data point and therefore lead to overfitting.

## Ridge Regression - $\ell_2$ Regularization

The $\ell_2$ regularization is the most common regularization and for [[Principles of Estimation Optimization Methods#Gradient Descent|GD]] given as:

$$
R(\theta) = ||\theta||^2_2
$$
$$
J_\lambda(\theta) = J(\theta) + \lambda R(\theta) = J(\theta) + \frac{\lambda}{2}||\theta||^2_2
$$
The update is given by: 

$$
\theta_{t+1} = (1 - \eta\lambda)\theta_t - \eta \nabla J(\theta_t)
$$
The $\ell_2$ regularization is also called **Ridge Regression**

## Lasso Regression - $\ell_1$ Regularization

While $\ell_2$ regularization is the most commonly used, a common relaxation is to use $\ell_1$ regularization also called the **Lasso Regression**:
$$
R(\theta) = ||\theta||
$$
$$
J_\lambda(\theta) = J(\theta) + \lambda R(\theta) = J(\theta) + \lambda||\theta||
$$

---
links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]]  - [[themes/000 Index|Index]]