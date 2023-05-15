## Overall Goal
* Study effect of quantisation on uncertainty estimation for classification
    * Subjective to quantisation relevant to hardware (oakd camera , google coral, raspberry pi)

### Research Question
1. List of quantisation techniques available and relevant to devices under test?
2. Impact of quantisation on uncertainty estimation for classification tasks 
   2.1 EDL MSE
   2.2 EDL LOG
   2.3 EDL DIGAMMA
   2.4 DUM
   2.5 DUQ
   2.6 Hardware execution/runtime
3. Impact of quantisation on dataset complexity (inter-class confusion, size)



----
* Configuration
    * Quantisation technique: PTQ static, PTQ Dynamic, QAT (only if compatible with hardware) 

* Comparison
    * ResNet18, CIFAR10, Cross entropy loss
    * Quantised ResNet18, CIFAR10, Cross entropy loss
    * ResNet18, CIAFR10, Evidential loss
    * Quantised ResNet18, CIFAR10, Evidential loss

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

