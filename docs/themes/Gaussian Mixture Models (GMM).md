tags: #msc #jmsc #ml #unsupervised #clustering #gauss #gaussian-mixture-models

# Gaussian Mixture Models (GMM)

links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]

---

## Idea

The idea of the Gaussian Mixture Model is that each class / cluster contains elements distributed like a [[Distributions#Normal|Gaussian]]. We then model each class as Gaussian distributed variable. The Gaussian Mixture Model defines how to use all these Gaussian to model $k$ classes and therefore represent a clustering algorithm. The algorithm relies on the [[Expectation-Maximization (EM)]] algorithm.

## Definition

1. Define unobserved labels using the [[Distributions#Categorical|categorical distribution]] like $$z^{(i)} \sim Categorical(\phi_1,...,\phi_k) \\ \phi_j \geq 0, \sum_{j = 1}^k \phi_j = 1$$ where the two properties are self-explanatory due to their nature being distributions.
2. Assume $x^{(i)} | z^{(i)} = j \sim \mathcal{N}(\mu_j,\Sigma_j)$
	1. Which means that each $p(x^{(i)}, z^{(i)}) = p(x^{(i)} | z^{(i)})p(z^{(i)})$ ([[Probabilities#Joint Probabilities|joint probability]])
	2. "The probability of $x$ given a class $z = j$ is normally distributed"
3. We use the [[Expectation-Maximization (EM)|EM algorithm]] to find the optimal classes / clusters by estimating the best $\phi, \mu$ and $\Sigma$.

---
links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]]  - [[themes/000 Index|Index]]