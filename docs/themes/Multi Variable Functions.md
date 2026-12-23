tags: #msc #jmsc #linalg #math #basics #vectors

# Multi Variable Functions

links: [[1100 MATH MOC|Mathematics]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]

---

## Multi Variable Functions

A multivariable function can be a function explicitely accepting multiple input variables or a function accepting a vector, matrix or tensor as input. 

## Partial Derivative

The partial derivative of a multi variable function allows to calculate the gradient with respect to the input variables at a given point. The point here is an exact parameterization of a multi variable function. The partial derivatives give the gradients at this exact point of the function. Only when all partial derivatives exist at the given point the function is [[Functions#Differentiability|differentiable]] in this point. This also leads to the fact, that with higher dimensions, the computation becomes more complex and expensive, since the number of required calculations increases. 

Example with a two variable function $f$:
$$
f : \mathbb{R} \times \mathbb{R} \to \mathbb{R} \\
f : \mathbb{R}^2 \to \mathbb{R} \\
f : (x,y) \to z, x,y,z \in \mathbb{R}
$$
With two variables or unknowns we need to derive the function w.r.t. each of the input variables. Let's say the function $f$ is defined as:

$$
f(x,y) = x^2 + y^2
$$
We need to derive this function with respect to $x$ and $y$. We write:

$$
\frac{\partial f}{\partial x} = \nabla_x f(x,y) = 2x 
\\
\\
\frac{\partial f}{\partial y} = \nabla_y f(x,y) = 2y 
$$
Writing the derivative as resulting vector

$$
\nabla f(x,y) = \nabla x^2 + y^2 =
\begin{pmatrix}
\frac{\partial f}{\partial x}
\\
\frac{\partial f}{\partial y}
\end{pmatrix}
=
\begin{pmatrix}
2x \\ 2y 
\end{pmatrix}
$$

When a function has an output of $\mathbb{R}^m, m > 1$, the result of the partial derivation is the [[Special Matrices#Jacobian Matrix|Jacobian Matrix]]. For the second-order partial derivatives of such a function, there exists the [[Special Matrices#Hessian Matrix|Hessian Matrix]].

---
links: [[1100 MATH MOC|Mathematics]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]