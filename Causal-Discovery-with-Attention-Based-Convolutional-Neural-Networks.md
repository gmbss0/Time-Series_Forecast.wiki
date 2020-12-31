## Overview
The authors propose a deep learning framework for learning causal graph structure in observational time series data. The proposed framework, referred to as TCDF uses attention-based convolutional neural networks. The framework can be used not only for discoverig causal relations but also for determining the time-delay between cause and effect. TCDF consists of multiple CNN's, where each network recieves all input time series and each network is then trained to predict a different time series, based on all input time series. E.g. network 1 will predict feature 1 from features 1 to n, network 2 will predict feature 2 from feature 1 to n etc. 


## Framework
The framework consists of following steps:
1. Time-Series Prediction
2. Attention Interpretation
3. Causal Validation 
4. Delay descovery

Each time series prediction uses the same architecture but predicts a different target.  Here, a generic TCN architecture is chosen, where PReLU is used instead of ReLU. It is worth mentioning that the target time-series itself is used as input to each network to discover self-causation as well. Moreover, each input feature is passed individually through a different TCN. The output channels of each TCN are subsequently merged by using a 1x1 pointwise convolution. This is to be able to interpret the relation between individual inputs and target without mixing the inputs.  

<p align="center">
 <img src=https://user-images.githubusercontent.com/62936465/102787440-60565b80-43a1-11eb-89c2-9e63f5811abe.png>
</p>


The attention mechanism for each network (one per n target time-series) consists of an attention vector of dimension 1 x n that is elementwise multiplied with the n input time series (each feature is scaled by a an attention score a, where each network has an individual attention vector). Thus, the attention score can be used to interpret how much the nwtwork is attending to an input for predicting an output, where  a high attention score means that the target might be caused by the respective input. All attention scores are initialized with 1 and are trained using backprop by increasing or decreasing the attention scores. The attention scores are subsequently interpreted after training to identify potential causal relations. 

<p align="center">
 <img src=https://user-images.githubusercontent.com/62936465/102787661-b6c39a00-43a1-11eb-89d2-d2270994a9f0.png>
</p>

TCDF uses Permutation Importance for causal validation. This method asseses how much a an error score increases when the values of a variable are randomly permuted. Only if the loss of a network increases sifnificantly when a variable is permuted , the variable is regarded as a cause of the predicted variable. The delay discovery is done by interpreting the kernel weights of the network. Starting from the output convolutional layer, the algorithm traverses through the path with the highest kernel weights eventually ending up at the input time step at time t with the highest importance and indicating the time delay step.

<p align="center">
 <img src=https://user-images.githubusercontent.com/62936465/102787843-fee2bc80-43a1-11eb-8c46-5686e5d75a7c.png>
</p>

## References
* [Causal Discovery with Attention-Based
Convolutional Neural Networks](https://www.mdpi.com/2504-4990/1/1/19)
* [TCN](https://arxiv.org/pdf/1803.01271.pdf)