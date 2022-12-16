**Objective:**  Probabilistic learning with deep neural networks for uncertainty estimation <br>
**Motivation:**  Traditional deep learning model tend to propagate biases from training and are often susceptible to failures on brand new OOD data, meaning it is assumed that the training data is drawn from the same distribution as test data<br>
**Result:** Model that can reliably and quickly estimate uncertainty in input data as well as model predictions<br>
**Outcome:** Though the acuracy of model is slightly lower, the evidence for when to trust the model must be available<br>


# Deterministic Neural Networks
## Classification
* Given an input data x and discrete target classes y, the model predictions are E[y]
* Outputs: Discrete - Real numbers
## Regression (continuous - Natural numbers)
* Given an input data x and target real number y, the model predictions are E[y]
* Outputs: Continuous - Natural numbers

 
Probability distributions: Softmax (discrete) & Gaussian (continuous)

|Name| loss function | uncertatinty| output | distribution |
|---|---|---|---|---|
|Deterministic Regression| mean square error| not modeled| $\hat{y}$| - |
|Likelihood Regression | Maximum likelihood estimation | data| $\hat{y}$, $\sigma^2$| Normal |
|Evidential Regression | Maximum likelihood estimation | data + model| $\hat{y}$,$\alpha$, $\beta$, $\lambda$  | Normal inverse gamma|

Determinsitc NN: <br>
Bayesian NN: <br>
Evidential deep learning: Learning when the output of trained NN can be trusted and interpret when the model is uncertain or not confident in it's prediction <br>
