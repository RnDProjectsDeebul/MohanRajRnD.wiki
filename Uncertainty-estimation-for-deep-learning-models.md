**Objective:**  Probabilistic learning with deep neural networks for uncertainty estimation <br>
**Motivation:**  Traditional deep learning model tend to propagate biases from training and are often susceptible to failures on brand new OOD data, meaning it is assumed that the training data is drawn from the same distribution as test data<br>
**Result:** Model that can reliably and quickly estimate uncertainty in input data as well as model predictions<br>
**Conclusion:** Though the acuracy of model is slightly lower, the evidence for when to trust the model must be available<br>


# Deterministic Neural Networks
Determinsitic neural networks model the expectation of our target, which results in the point estimate of prediction. <br>
Input data x, Target y -> Prediction E[y] <br>

**Classification**
* Targets: Discrete - Natural numbers 
* Given an input data x and discrete target classes y, the model predictions are E[y]

**Regression**
* Targets: Continuous - Real numbers
* Given an input data x and target real number y, the model predictions are E[y]

The drawbacks are point estimate lacks the understanding of how spread or uncertain the predictions are. So insted of just predicting the expectation of y, the model must also estimate the variance of y. <br>
Input data x, Tragte y -> Prediction _Var_[y] <br>


# Likelihood
The probability distribution of the targets

**Classification**
* Probability distribution over discrete class categories
* Activation function outputs distribution parameters p (probabilities)
* Uses softmax activation function to satisfy two constraints: each probability outputs had to be greater than 0 and sum all class probabilities are normalized to 1.
* Uses negative log likelihood of predicted _multinomial_ distribution to match the ground truth category distribution (cross entropy loss)
* y ~ Categorical(p)
    * y is class label
    * Categorical is likelihood function
    * p is distribution parameters (probabilities)

**Regression**
* Probability distribution over the entire real number line
* Activation function outputs distribution parameters $\mu$ (mean), $\sigma$ (standard deviation)
* Uses exponential activation function to satisfy one constraint: standard deviation must be strictly positive
* Uses negative log likelihood of predicted _normal_ distribution to match the ground truth normal distribution (Gaussian loss)
* y ~ Normal( $\mu$, $\sigma^2$)
    * y is target label
    * Normal is likelihood function
    * $\mu$, $\sigma^2$ are distribution parameters


|Name| loss function | uncertatinty| output | distribution |
|---|---|---|---|---|
|Deterministic Regression| mean square error| not modeled| $\hat{y}$| - |
|Likelihood Regression | Maximum likelihood estimation | data| $\hat{y}$, $\sigma^2$| Normal |
|Evidential Regression | Maximum likelihood estimation | data + model| $\hat{y}$,$\alpha$, $\beta$, $\lambda$  | Normal inverse gamma|

Determinsitc NN: <br>
Bayesian NN: <br>
Evidential deep learning: Learning when the output of trained NN can be trusted and interpret when the model is uncertain or not confident in it's prediction <br>
