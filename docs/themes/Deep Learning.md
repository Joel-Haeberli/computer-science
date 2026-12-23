tags: #msc #jmsc #ml #supervised #supervised-learning #deep-learning #neural-networks

# Deep Learning

links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]] - [[themes/000 Index|Index]]

---

## Non-linear models

In [[Model selection and Regression|Regression]]-models the [[Supervised Learning#Hypothesis Function|hypothesis function]] is linear in the parameters. What happens if they become **non-linear**? When we have non-linear [[Supervised Learning#Hypothesis Function|hypothesis function]] we need to start using different techniques to train our models. Neural networks come into play which represent a family of nonlinear parameterizations $\bar{h}_\theta(x)$. The output of such a non-linear model $\bar{h}_\theta$ is called *logit*.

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

The activation function $\sigma: \mathbb{R} \to \mathbb{R}$ describes and characterizes a neuron. There are a lot of activation functions. They all have the same contract (input and output) and therefore are  interchangeable, changing the results of a neural network. A few common activation functions are:

- $ReLU(t) = max\{t, 0\}$
- $ReLU^2(t) = max\{t, 0\}^2$
- $sigmoid(t) = \frac{1}{1 + e^{-x}}$
- $tanh$
- $leaky\ ReLU$
- $Swish_{\beta}$
- $GELU$
- $Softplus$
### Modules $MM$

In modern neural networks well-known and established so called Modules are reused to build more powerful architectures such as the transformer architecture. These modules were designed to be reused. The act of defining a new architecture is more of an art than exact science and often takes a lot of time and trial-and-error.

#### What is a Module?
#### MLP

The Mulitlayer Perceptron (MLP) is a module which represents a **M**atrix-**M**ultiplication as linear combination chained together using arbitrary many activation functions $\sigma$ as follows:

$$
MM_{W,b}(z) = Wz + b
$$
A matrix multiplication (MatMul) with $W$ being the weight matrix (or the parameters $\theta$) and $b$ the bias vector. $z$ is the input vector. Then these multiplications are chained together like:

$$
MLP(x) = (MM_{W^{[r]},b^{[r]}} \circ \sigma \circ MM_{W^{[r-1]},b^{[r-1]}} ...\ \sigma \circ MM_{W^{[1]},b^{[1]}})(x)
$$
Assumptions: The input and output dimensions always fit. Here $MM_{W^{[r]},b^{[r]}}$ is the output of the module and $MM_{W^{[1]},b^{[1]}}$ the input multiplication of the module taking the original $x$ as input.

#### Other Modules:

- Res (Residual connections): $Res(x) = x + \sigma(MM(\sigma(MM(x))))$
- LN (Layer Normalization): $LN(x) = \gamma \odot \hat{x} + \beta, \gamma, \beta \in \mathbb{R}^m$
	- $\odot$ here is the [[Vectors#Hadamard Product / Elementwise Multiplication|Hadamard product]] (elementwise multiplication)
	- $\hat{x} = \frac{x_i - \mu(x)}{\sqrt{v(x) + \epsilon}}, \epsilon > 0$
	- $\mu(x) = \frac{1}{m} \sum_{i=1}^{m} x_i$
	- $v(x) = \frac{1}{m} \sum_{i=1}^{m} (x_i - \mu(x))^2$
- RMSNorm
- Conv1D-S
- Conv2D

## Backpropagation

### Why?

Backpropagation is an algorithm which allows to compute the gradient of the [[Supervised Learning#Cost function / Objective function / Loss function|loss function]] $J(\theta)$ efficiently. It is required because computing the gradient of$J$ in case of a very high dimensional $\theta$ becomes incredibly expensive.

To understand the Backpropagation-Algorithm and the [[Special Matrices#Jacobian Matrix|Jacobian Matrix]] it is important to understand [[Multi Variable Functions#Partial Derivative|partial derivatives]].
### Backpropagation in General

Backpropagation computes derivatives without explicitly calculating the Jacobian matrix. A Neural networks can be thought of as compositions of [[#Modules $MM$|modules]]. These compositions can be viewed as a function $f : \mathbb{R}^n \to \mathbb{R}^m$. Here $n$ defines the input dimension (input to the first modul of the composition) and $m$ the output dimension (output of the last modul of the composition) of the network. To calculate the change of a module in respect to some input $x$ we want to calculate the gradient of these steps and the accumulated gradient of the composition. This requires us to calculate the gradients of arbitrary many steps (as [[Special Matrices#Jacobian Matrix|Jacobian Matrix]]) and therefore would be extremely expensive for high dimensional in- and outputs.

The change in the output $y$ caused by an input $x$ can be written as follows:
$$
J = M_k(M_{k-1}(\dots M_1(x)))
$$
Here $M_k$ denotes the $k$-th [[#Modules $MM$|module]] of the composition and $x$ is the original input vector. The composition represent the loss and this is why the entire composition is also denoted with $J$. To compute the loss of such a composition using backpropagation, the algorithm goes as follows:

0. Initialize Algorithm
	1. Count the number of chained modules $k$ ($k$-layered module)
	2. Initialize a map $U$ with $k$ entries mapping the result of the $k$-th module from $1$ to $k$
	3. Initialize a map $G$ with $k$ entries for the gradient of each module
		1. be aware that each gradient depends on the previous gradient. This becomes very easily clear by thinking about the composition and how each submodule adds to the overall change a module of the composition produces given an input $x$
1. Forward-Pass: 
	1. Compute the result of each submodule $M_i, i \in \{1,..., k\}$ sequentially
	2. Per step $i$ compute (moving backward):
		1. pre-activation $z_i = W_i + b_i$ ($b$ the bias and $W$ the weights of the layer/step)
		2. activation $a_i = y_i = \sigma(z_i)$ (representing the input for the next layer $i+1$)
	3. In the last step (output layer $k$) store the prediction $\hat{y}$ and the loss using $L(\hat{y})$
2. Backward-Pass
	1. First compute the gradient of the Loss-Function $J$ with respect to the last layers output $z_k = \hat{y}$. This gives $\frac{\partial J}{\partial z_k}$. Note: From here on we have closed-form solutions for every gradient and we can use our cached results. Like this computing every intermediate gradient becomes cheap and fast.
	2. Then "walking backwards" for $s = k-1, k-2, ..., 0$ calculate the gradient of the loss w.r.t the pre-activations (parameter gradients - weights $W$ and bias $b$): $$\frac{\partial J}{\partial W^{[k+1]}} = \frac{\partial J}{\partial z^{[k+1]}} y^{[i]T} \\ \\ \frac{\partial J}{\partial b^{[k+1]}} = \frac{\partial J}{\partial z^{[k+1]}}$$ , the gradient of the loss w.r.t to the activations (activation gradients): $$\frac{\partial J}{\partial y^{[k]}} = (W^{[k+1]})^T \frac{\partial J}{\partial z^{[k+1]}} \\ \\ \frac{\partial J}{\partial z^{[k]}} = \sigma'(z^{[k]}) \odot \frac{\partial J}{\partial y^{[k]}}$$
	3. As example for the second last layer $s = k-1$ we get
		1. $\frac{\partial J}{\partial W^{[k]}} = \frac{\partial J}{\partial z_k} \hat{y}^T$ (note $z_k$ and $\hat{y}$ **we know** from step 1, no derivation needed)
		2. $\frac{\partial J}{\partial b^{[k]}} = \frac{\partial J}{\partial z_k}$ (**we know** $z_k$ from step 1)
		3. $\frac{\partial J}{\partial y^{[s]}} = (W^{[k]})^T \frac{\partial J}{\partial z^{[k]}}$ (**we know** $W^{[k]}$ and $\frac{\partial J}{\partial z_k}$)
		4. $\frac{\partial J}{\partial z^{[s]}} = \sigma'(z^{[s]}) \odot \frac{\partial J}{\partial y^{[s]}}$ (**we know**  all the components at this point)
		5. **Note**: When computing all gradients in the right order, we don't need to calculate the gradients explicitely but we can exploit the [[Derivatives#Chain Rule|chain rule]], which makes backpropagation work.

## Vectorization - How to represent data for ML

In order to leverage all this nice matrix multiplication based tools, we must know how to turn data into matrices which can be used as input to this algorithms. Therefore the act of the vectorization of data we want to use for machine learning is crucial. The representation depends on the library we are using. Here shall just be noted that when implementing a model, thinking of how to vectorize the data is important.

---
links: [[1400 ML MOC|ML MOC]] - [[1000 MSC MOC|MSc MOC]]  - [[themes/000 Index|Index]]