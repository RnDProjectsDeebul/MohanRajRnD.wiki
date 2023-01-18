# Evidential Deep learning
Instead of sampling to learn posteriors such as in ensemble methods, the distribution of the likelihood parameters can be learnt directly and are called as evidential deep learning. This distribution is a higher order distribution of the likelihood distributions parameters and evidential deep learning directly estimates both aleatoric and epistemic uncertainty.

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