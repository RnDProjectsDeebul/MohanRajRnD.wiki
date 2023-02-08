Problem Definition: The standard neural network with softmax output models only the empirical risk and outputs point estimates for predictions. This leads to over confident predictions for OOD test data.

Motivation: The distribution of the likelihood parameters can be learnt by modelling bayes risk to capture uncertainty. Learning this distribution directly is called evidential deep learning and is a higher order distribution of the likelihood distributions parameters. 

Evidential Deep Learning to Quantify Classification Uncertainty\
Murat Sensoy, Lance Kaplan, Melih Kandemir\
https://arxiv.org/abs/1806.01768

### Methodology
By replacing the standard softmax output layer in the neural network with an output layer that outputs parameters of a Dirichlet distribution. Given a k mutually exclusive classes of training data
* Replace the softmax layer with a ReLU layer to obtain evidences $e_{1}$, $e_{2}$, $e_{3}$,..... $e_{K}$
* The Dirichlet distribution parameters $\alpha_{1}$, $\alpha_{2}$, $\alpha_{3}$,..... $\alpha_{K}$ are then set to $\alpha_{i}$ = $e_{i}$ + 1
* Dirichlet strength, S = $\sum\limits_{i=1}^K$ $\alpha_{i}$
* From subjective logic interpretation, the belief mass for the k classes are from $b_{1}$, $b_{2}$, $b_{3}$,..... $b_{K}$ and is computed for a single class by $b_{i}$ = $\frac{e_{i}}{S}$ where $b_{k}$ $\geq$ 0
* The uncertainty score is denoted by u and is $\geq$ 0
* u + $\sum\limits_{k=1}^K$ $b_{k}$ = 1

**Evidential Loss (Bayes risk with squared loss)** 
* $L_{i}(\theta)$ = $\sum\limits_{j=1}^K$ ( $y_{ij}$ - E[ $p_{ij}$]) $^2$ + $Var(p_{ij}$)
* $L_{i}(\theta)$ = $\sum\limits_{j=1}^K$ $L_{ij}^{err}$ + $L_{ij}^{var}$              


Proposition 1: For any $\alpha_{ij}$ $\geq$ 1, the inequality $L_{ij}^{var}$ < $L_{ij}^{err}$ is satisfied.\
i.e. The loss prioritizes data fit over variance estimation

Proposition 2: For a given sample i with the correct label j, $L_{i}^{err}$ decreses when new evidence is added to $\alpha_{ij}$ and increases when evidence is removed from $\alpha_{ij}$\
i.e. The loss has a tendency to fit to the data

Proposition 3: For a given sample i with the correct class label j, $L_{i}^{err}$ decreases when some evidence is removed from the biggest dirichilet parameter $\alpha_{ij}$ such that $l \neq$ j.\
i.e. The loss performs learned loss attenuation


**Classification**
* y ~ Categorical(p)
    * y is class label
    * Categorical is likelihood function
    * p is distribution parameters (probabilities)
* The learning of the likelihood distribution parameters for classification task in evidential deep learning are $p$ 
* p ~ Dirichlet( $\alpha$)
    * p is distribution parameters 
    * Dirichlet is evidential prior
    * $\alpha$ is model parameters
* Data x ----> Neural Network ----> Classification ( $\alpha$)

**Regression**
* y ~ Normal( $\mu$, $\sigma^2$)
    * y is target label
    * Normal is likelihood function
    * $\mu$, $\sigma^2$ are distribution parameters
* The learning of the likelihood distribution parameters for regression task in evidential deep learning are $\mu$, $\sigma^2$ 
* $\mu$, $\sigma^2$ ~ NormalInvGamma( $\gamma, \nu, \alpha, \beta$)
    * $\mu$, $\sigma^2$ are distribution parameters
    * NormalInvGamma is Evidential prior
    * $\gamma, \nu, \alpha, \beta$ are model parameters
* Data x ----> Neural Network ----> Regression ( $\gamma, \nu, \alpha, \beta$)

|  | Classification | Regression |
|---|---|---|
|Targets| y $\in$ {1,...,k} | y $\in$ $\mathbb{R}$ | 
|Likelihood | y ~ Categorical(p) | y ~ Normal( $\mu$, $\sigma^2$) |
|Evidential distribution| p ~ Dirichlet( $\alpha$) | $\mu$, $\sigma^2$ ~ NormalInvGamma( $\gamma, \nu, \alpha, \beta$)|

Normal Inverse Gamma and Dirichlet are the selected evidential distributions, because they are called conjugate priors. Their form makes the analytical computation for loss tractable.