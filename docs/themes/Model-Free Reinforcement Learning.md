tags: #msc #jmsc #ml #reinforcement #reinforcement-learning #rl #model-free

# Model-Free Reinforcement Learning

links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]

---

## Motivation

What if we for some reason cannot use an [[Markov Decision Processes|MDP]] to model our reinforcement process? This might be the case when we do not know the transition probabilities $P_{sa}$ or even the reward $R$ could be unknown.

In this scenario we can leverage methodologies such as the Monte Carlo simulation or Temporal-Difference Learning method which work with approximations of these aspects using Measurements of test runs.

## Monte Carlo (MC)

Be reminded of the [[Markov Decision Processes#Value Function|MDP Value Function]] $V^{\pi}$. Wrap this function into a the function $G(s_0)$ so we get:

$$
V^{\pi}(s) = E[G(s_0) | s_0 = s]
$$
The **Monte Carlo (MC)** method uses the expectation $E$ to replace it with the empirical mean (which means we run the model and observe its states, then using these counts to describe the mean) as follows:

$$
\hat{V}^{\pi}(s) = \frac{S(s)}{N(s)}
$$
where $N(s)$ counts the number of times encountering $s \in S$ the first time and $S(s)$ being the sum of all $G(s)$ collected on these encounters. For $N(s) \to \infty$ the approximation of the value function $\hat{V}^\pi(s)$ converges to the real value function $V^\pi(s)$:

$$
\lim_{N(s) \to \infty} \hat{V}^\pi(s) = V^\pi(s)
$$

### Learning with MC

As in MDP in Monte Carlo we also want to learn the optimal policy $\pi$. Therefore MC offers two options: **On-Policy** and **Off-Policy** learning.

#### On-Policy

This means we try to change the policy $\pi$ until it is optimal. In MDP we do this by using the Value function and adjusting the policy under used (called [[Markov Decision Processes#Policy Iteration|Policy Iteration]]). Since we do not have the MDP we must use the so called **action-value function**:

$$
Q^\pi(s, a) = \mathbb{E}[G(s_0) | s_0 = s, a_0 = a]
$$

According to this the **optimal action-value function** is defined as

$$
Q^*(s,a) = \max_\pi Q^\pi(s,a)
$$

For all states $s \in S$ and actions $a \in A$.

#### Off-Policy

We use another policy $\mu$ and try to learn our policy $\pi$ from this policy $\mu$.

## Temporal-Difference (TD)

What if we cannot try the entire model or only a certain part? What if the sequence of action is theoretically infinite? Then we cannot use Monte Carlo methods. Instead we can leverage the **Temporal Difference (TD)** learning method.

---
links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]]  - [[themes/000 Index|Index]]