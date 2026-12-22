tags: #msc #jmsc #ml #supervised #supervised-learning #deep-learning #neural-networks

# Deep Learning

links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]

---

## Non-linear models

In [[Model selection and Regression|Regression]] models the [[Supervised Learning#Hypothesis Function|hypothesis function]] is linear in the parameters. What happens if they become **non-linear**? When we have non-linear [[Supervised Learning#Hypothesis Function|hypothesis function]] we need to start using different techniques to train our models. Neural networks come into play which represent a family of nonlinear parameterizations $\bar{h}_\theta(x)$. The output of such a non-linear model $\bar{h}_\theta$ is called *logit*.

## Neural Networks

We categorize neural networks in roughly two categories:

1. Regression Models: $h_\theta = \bar{h}_\theta$ (predicts a value)
2. Classifications (predicting a class)
	1. Binary: $h_\theta(x) = \frac{1}{1+exp(-\bar{h}_\theta(x))}$, $\bar{h}_\theta$ a logit
	2. Multiclass: $h_\theta(x) = softmax(\bar{h}_\theta(x))$, $\bar{h}_\theta$ a vector of logits

From this representation of a neural network we can see that neural networks can be represented like a simple linear hypothesis. A often referred to example of a neural network is the "Transformer Architecture" from the infamous ["Attention is All You Need"](https://arxiv.org/abs/1706.03762)-Paper. It is - very simplified - stacking neurons on top of each other in a specific way.
### Neurons

A neuron is one layer inside a neural network and therefore is a elementary building block. A neuron is simply a function (also called the [[#Activation Function]]) taking an input $x \in \mathbb{R}^n$ an producing an output $y \in \mathbb{R}^m$ for $m,n \in \mathbb{N}\backslash\{0\}$. When "stacking" these neurons on top of each other (give the output of neuron A as input to neuron B), it is important to make sure that the dimensions fit. Sometimes a normalization is required to do so. This is implementation specific.
### Activation Function

The activation function $\sigma: \mathbb{R} \to \mathbb{R}$ describes and characterizes a neuron. The functions

### Modules $MM$

In modern neural networks well-known and established so called Modules are reused to build more powerful architectures such as the transformer architecture. These modules were designed to be reused. The act of defining a new architecture is more of an art than exact science and often takes a lot of time and trial-and-error.

#### What is a Module?
#### MLP

#### Res

#### ResNet-S

#### LN

#### RMSNorm

#### Conv1D-S

#### Conv2D


## Backpropagation

### Why?

Estimating/Learning a gradient (cheaper than calculating it for high dimensional spaces). 

### Forward-Pass

### Backward-Pass


## Vectorization - How to represent Trainingdata

---
links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]]  - [[themes/000 Index|Index]]