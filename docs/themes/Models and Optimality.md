tags: #msc #jmsc #linalg #math #probabilistic #proba #distribution #optimality #models

# Models and Optimality

links: [[1100 MATH MOC|Mathematics]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]

---

## Choosing the right distribution / model

How do we now if a certain model meets our requirements for a given problem? We need to test the model and compare with others by using defined metrics. This page describes such metrics.

## RSS, SSR or SSE

Residual Sum of Squares (RSS), Sum of Squared Residuals (SSR) and Sum of Squared Errors (SSE) all describe the same metric: The deviation of a prediction from an expected value, squared and summed over all tested values $x_i$ and expectations $y_i$ where $i = 1,...,n$:

$$
RSS = \sum^n_{i=1} (y_i - f(x_i))^2
$$
$f(x)$ can be a [[Distributions|distribution]] or some prediction model. The semantic meaning of $f$ is just that it is a function trying to predict $y_i$ given an input $x_i$ as close a possible. Meaning that a low squared error means that the prediction is good and a higher squared error means that the prediction is off by a large number. RSS therefore punishes large errors more than small ones (due to the square property).

---
links: [[1100 MATH MOC|Mathematics]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]