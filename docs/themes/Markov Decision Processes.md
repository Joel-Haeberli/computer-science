tags: #msc #jmsc #ml #reinforcement #reinforcement-learning #markov #bellman #dynamic-programming

# Markov Decision Processes

links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]

---

## Markov Decision Processes (MDP)

The Markov Decision Process Model is defined as tuple $(S,A,P,R,\gamma,\rho_0)$:

- $S$: the set of **states**
- $A$: the set of **actions**
- $P$: transition distribution $P_{sa} = P(\cdot |s, a)$, describing the probability for each next state given the current state $s$ and an action $a$.
- $R: S \times A \to \mathbb{R}$: reward function describing which what an action on a specific state means for the process towards the goal. A often used special case are the state-only reward functions defining $R: S \to \mathbb{R}$
- $\gamma \in [0, 1]$: The discount factor. How important is a future decision? $\gamma = 0$ indicates that the only decision that matters is the current. $\gamma = 1$ indicates that each future decision after the current is equally important.
- $\rho_0$: The distribution of the initial state.

## Policy

Policies $\pi$ define how decisions and inherent actions in the MDP impact the overall evaluation of the modell (does it get better or worse?). A policy can be deterministic or probabilistic

### Deterministic Policy

When a policy is deterministic, the policy is defined by a map

$$
\pi: S \to A
$$

which indicates that the model being in a certain state $s\in S$ will always lead to the model to decide for action $a \in A$ due to its deterministic nature. The state $s$ *determinse* the action $a$ to take.

### Probabilistic Policy

A probabilistic policy is defined as [[Distributions|distribution]] like

$$
\pi(a | s)
$$

This means that the model will decide for an action $a \in A$ with only a probability and *not* deterministically. When the probability for some action $a \in A$ converges to $1$ then a probabilistic policy becomes asymptotically like a deterministic policy.

## Value Function

The Value function describes the expected value of certain state $s$ considering it's immediate reward $R(s_i)$ and its future discounted rewards $\gamma R(s_{i + 1}) + \gamma^2 R(s_{i + 2}) + ... + \gamma^{\infty} R(s_{i + \infty})$ as follows:

$$
V^{\pi}(s) = \mathbb{E}[R(s_0) + \gamma R(s_{i + 1}) + \gamma^2 R(s_{i + 2}) + ...\ | s_0 = s, \pi]
$$

**Remark** that a Value Function $V^{\pi}$ depends on a [[#Policy|policy]]. Changing the policy also changes the values. What a surprise...

## Bellman Equation

The Bellman Equation is a foundation of MDP in the way, that it describes an recursive, discounted equation allowing optimization over its unknowns. The Bellman Equation is a technique rooted in dynamic programming and for MDP defined like 

$$
V^{\pi}(s) = R(s) + \gamma \sum_{s' \in S} P_{s \pi(s)}(s')V^{\pi}(s')
$$
So the Bellman Equation is the Value Function for a fixed policy $\pi$. The reward $R(s)$ is also called the immediate rewards denoting the reward we get by simply starting at position $s$. So a good starting point is rewarded and *can* play a role when it comes to how fast we can reach a certain goal.

## Optimal Value Function

The optimal value function is defined as the function of finding the "maximal" or maybe better optimal policy $\pi$, yielding the maximal possible value $V^*$:

$$
V^*(s) = \max_\pi V^{\pi} (s)
$$
Expanding the value function with the Bellman Equation we get:

$$
V^*(s) = R(s) + \max_{a \in A} \gamma \sum_{s' \in S} P_{s \pi(s)}(s')V^*(s')
$$
Remark that the $P_{s' \pi(s)}$ distribution means $P_{s'a'}$ due to the fact that $\pi(s)$ yields an action $a \in A$ for each state $s \in S$

## Optimal Policy

To describe the optimal $\pi^*$ we can define $\pi^* : S \to A$ as follows:

$$
\pi^*(s) \in \arg \max_{a \in A} \sum_{s' \in S} P_{s a}(s')V^*(s')
$$

## How to improve the model?

Knowing and understanding all this should now help to understand two different approaches of finding the best parameters for our Reinforcement Learning Models: Value Iteration and Policy Iteration. As the names suggest, it is about changing either the values yielded by the Value function or changing the Policy in a controlled way to find an optimal parameterization for the model at hand.

### Value Iteration 

1. Initialize $V(s) = 0$ for every $s \in S$
2. Until convergence update for every $s$ 
$$V(s) \gets R(s) + \max_{a \in A} \gamma \sum_{s' \in S} P_{s a}(s')V(s')$$
Value iteration converges when the process of the update is smaller than some negligible threshold: $\epsilon \geq V(s_{n}) - V(s_{n-1})$. 

### Policy Iteration

1. Initialize a deterministic policy $\pi: S \to A$
2. repeat until the policy is unchanged:
	1. Evaluate the current policy using Bellman equations for $V^{\pi}$ and set $V \gets V^{\pi}$
	2. For every state $s$ improve the policy $\pi$ like 
$$\pi(s) \in \arg \max_{a \in A} \sum_{s' \in S} P_{s a}(s')V(s')$$
Policy iteration converges (for deterministic policies), when the map $\pi: S \to A$ does not change anymore. This means that there is no better action $a \in A$ from every state $s \in S$ and the best policy therefore was found. In reality the algorithm is about finding the best possible action for every state and writing this selection as map $\pi$. 


---
links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]]  - [[themes/000 Index|Index]]