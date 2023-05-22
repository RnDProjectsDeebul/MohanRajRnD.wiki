## Overall Goal
* Study effect of quantisation on uncertainty estimation for classification
    * Subjective to quantisation relevant to hardware (oakd camera , google coral, raspberry pi)

### Research Question
1. List of quantisation techniques available and relevant to devices under test?
2. Impact of quantisation on uncertainty estimation for classification tasks 
   * EDL MSE
   * EDL LOG
   * EDL DIGAMMA
   * DUM
   * DUQ
   * Hardware execution/runtime
3. Impact of quantisation on dataset complexity (inter-class confusion, size)

----
* Metrics
    1. Classification metrics
        * Loss plot (training & validation)
        * Accuracy plot (training & validation)
        * Accuracy score (inference)
        * Precision score (inference)
        * Recall (inference)
        * F1 score (inference)
        * Confusion matrix (inference)
    2. Uncertainty metrics
        * Entropy plot (inference)
        * Calibration plot (inference)
    3. Other metrics
        * Accuracy plot for adversarial attack (inference)
        * Latency (inference)

---
## Key pending tasks
* Find loss deployment limitations on HW
* Add DUM loss function
* Add DUQ loss function
* Perform experiments with one more dataset

## 15 June 2023
* Add DUM loss function
* Add DUQ loss function
* Add robustness study
* Perform experiments with one more dataset
* Identify the classification issue towards first class for EDL_MSE with CIFAR10
* Revise plots
* Find conferences
* Add related work (first half)

## 15 April 2023
* Mid term report (30 Apr 2023) with MNIST
* Retrospective - Debug Accuracy of evidential loss
* Experiment robustness(adversial attack) and add to report
* Experiment with Exponential activation and add to report
* Retrospective - Improve evidential blog
* Retrospective - Improve loss visualization

## 15 March 2023
* Deploy quantised model on OAK-D & Coral
* Find the list of quantisation methods supported by hardware
(test for different quantisation methods)
----
* Retrospective - Improve evidential blog
* Retrospective - Improve loss visualization
* Retrospective - Debug Accuracy of evidential loss
* Experiment with Exponential activation and add to report
* Experiment robustness(adversial attack) and add to report
* Extract logits for cross entropy loss and perform entropy calculation without softmax

## 15 February 2023
* Blog for evidential loss function (the paper "Evidential Deep Learning to Quantify Classification Uncertainty" has three proofs on loss fucntion, what are they and why are they important)
* Test the loss function empirically
    * Give different outputs and labels and calculate the loss from the function 
    * Like unit testing - give inputs to a function and check the output
* Report for loss function comparison: Loss (train/validation), Confusion matrix, Entropy, Calibration plot
* Deployment of CIFAR 10 with RESNET on OAK-D
----
* Deployment of FOMO model on Google coral
* Deployment of CIFAR 10 with RESNET on coral
* Deployment of FOMO model on OAK-D



## 15 January 2023
* Retrospective - Make Evidential loss function work
* Blog on Quantization
* Comparison of loss functions between evidential and cross entropy
* Quantize and Comparison of loss functions between evidential and cross entropy
* Blog for evidential loss function (the paper "Evidential Deep Learning to Quantify Classification Uncertainty" has three proofs on loss fucntion, what are they and why are they important)
* Test the loss function empirically
    * Give different outputs and labels and calculate the loss from the function 
    * Like unit testing - give inputs to a function and check the output
* Deployment of CIFAR 10 with RESNET on Google coral and OAK-D
* Deployment of FOMO model on Google coral and OAK-D


## 15 December 2022
* Get approval for R&D proposal
* CIFAR 10, Cross Entropy and Evidential
* Write a blog on Evidential loss function

