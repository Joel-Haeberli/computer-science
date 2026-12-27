tags: #msc #jmsc #ml #unsupervised

# Expectation-Maximization (EM)

links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]

---

## Motivation

The Expectation-Maximization Algorithm is an algorithm which allows to find estimates of latent/unobserved variables. This makes the algorithm interesting for unsupervised learning, because we are working with only the input and do not have the respective outputs. The input variables are unobserved, hence unsupervised. The algorithm is also loosely related to [[Clustering]]
and even resembles to [[k-Means]] because it yields the probabilities that a certain input belongs to a certain class or cluster.

## Informal Explanation of the Algorithm

The algorithm tries to find optimal parameters for the problem at hand (maximal likelihood), until they do not become better anymore (they converge). Since a likelihood is best described by a distribution, it means the algorithm finds the optimal (maximized) parameters for the distribution at hand. In case of a [[Gaussian Mixture Models (GMM)|Gaussian Mixture Model]] this means maximizing the parameters of the [[Distributions#Normal|Gaussian Distribution]]. To maximize the parameters, the algorithm iterates over two steps (**E** and **M**), until it converges (meaning the next step does not improve the parameters significantly). In the script the Gaussian distribution in context of Gaussian Mixture Models is used to explain the algorithm (meaning that the parameters are $\mu$, $\Sigma$ and because of the [[Gaussian Mixture Models (GMM)]] context also $\phi$ which denotes a mapping between the inputs and classes/clusters)
 
### E-Step (for GMM)

In the **E** step we calculate the expected value using the current parameters. Therefore we calculate the expected values using the distribution, parameters and inputs. Storing the respective results (here also explained in context of the Gaussian Mixture Model):
$$
w_j^{(i)} \gets p(z^{(i)} = j | x^{(i)}; \phi, \mu, \Sigma)
$$
These probabilities are called the **posterior probabilities** using [[Probabilities#Bayes rule|Bayes rule]]. Again in context of the Gaussian Mixture this means:
$$
p(z^{(i)} = j | x^{(i)}; \phi, \mu, \Sigma) = \frac{
p(x^{(i)} | z^{(i)} = j; \mu, \Sigma) p(z^{(i)} = j; \phi)
}{
\sum_{l=1}^k [p(x^{(i)} | z^{(i)} = l; \mu, \Sigma) p(z^{(i)} = l; \phi)]
}
$$
### M-Step (for GMM)

In the **M**-Step its about maximizing and updating the parameters of this posterior probabilities. Therefore the parameters are:
$$
\phi_j \gets \frac{1}{n} \sum_{i = 1}^n w_j^{(i)} \\ \\
\mu_j \gets \frac{\sum_{i = 1}^n w_j^{(i)}x^{(i)}}{\sum_{i = 1}^n w_j^{(i)}} \\ \\
\Sigma_j \gets \frac{\sum_{i = 1}^n w_j^{(i)} (x^{(i)} -\mu_j)(x^{(i)} - \mu_j)^T}{\sum_{i = 1}^n w_j^{(i)}}
$$

## Jensen's inequality

The general EM algorithm is based heavily on Jensen's inequality. To understand the inequality it is crucial to understand [[Functions#Convexity|convexity]] and its counterpart [[Functions#Concavity|concavity]]. Also the definition of the [[Random Variables#Expected Value $ mathbb{E}[X]$|expected value]].

Given a **convex** function $f$, Jensen's inequality is defined as:
$$
\mathbb{E}[f(X)] \geq f(\mathbb{E[X]})
$$

## Evidence Lower Bound (ELBO)

Another important building block of the general EM algorithm is the Evidence Lower Bound (ELBO). The ELBO defines a specific formula containing a distribution $Q(z) = p(z|x; \theta)$ ($\theta$ being the parameters required by the respective [[Distributions|distribution]]):

$$
ELBO(x; Q, \theta) = \sum_z Q(z) log \frac{p(x,z;\theta)}{Q(z)} = \sum_z p(z|x; \theta) log \frac{p(x,z;\theta)}{p(z|x; \theta)}
$$
## EM

The general EM-Algo is defined as follows
### E-Step

For every $i$ set
$$
Q_i(z^{(i)}) \gets p(z^{(i)} | x^{(i)}; \theta)
$$
So for each target "class" / "label" / "cluster" $z^{(i)}$ the distribution probability is calculated. Summing these $Q_i$ up should yield 1 according to the definition of the [[Distributions#General|density function]].
### M-Step

In the M-Step we maximize $\theta$ by using $ELBO$  and Jensen's inequality.

The step is defined as

$$
\theta \gets \arg \max_{\vartheta} \sum_{i = 1}^n ELBO(x^{(i)}; Q_i, \vartheta)
$$
This works, because we leverage the fact that when using $ELBO$ as assignment to $\ell(\theta^{(i)})$ (Log-Likelihood). This gives us the guarantee that maximizing $\ell(\theta^{(i)})$ (hence maximizing $ELBO$) yields parameters which are at least as good as the old ones (if not better). When the parameters do not change significantly anymore, the algorithm converges and we found our optimal / maximized parameters. 

---
links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]]  - [[themes/000 Index|Index]]