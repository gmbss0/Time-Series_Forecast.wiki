## Overview
In the past years, RNN's have long been regarded as the natural choice when dealing with sequence modeling. The authors of this paper started claiming that this concept should be changed and convolutional architectures should instead be seen as the go-to choice for sequence modeling. To argue for their claim the authors systematically evaluate the performance of CNN's and RNN's on a series of sequence tasks. The model proposed by the authors is a so-called temporal convolutional network (TCN).
## Architecture
TCN is a 1D-Fully-Convolutional-Network with causal convolutions. Moreover, following WaveNet (see [Wavenet](https://arxiv.org/abs/1609.03499)) the authors employ dilated convolutions to increase the receptive field of the model. Dilation is increased exponentially by the authors leading to the desired receptive field. Below, you see an image of the exponentially increasing dilation.

<p align ="center">
 <img src=https://user-images.githubusercontent.com/62936465/111792156-4525ba00-88c4-11eb-954c-c55dc4afae42.png>
</p>

To increase the receptive field TCN needs to become deeper, which complicates training. Thus, the authors make use of residual connections.The computation in each residual block is: two causal convolutions each followed by weight normalization, ReLU and Dropout. Here, Weight normalization normalizes the activation to a layer batch-wise. The residual block of the TCN architecture is summarised below, together with the concept of exponentially increasing dilation. Finally, a TCN is constructed by stacking n residual blocks with increasing dilation. 


<p align ="center">
 <img src=https://user-images.githubusercontent.com/62936465/111792437-8cac4600-88c4-11eb-80fe-6487b4c1ba00.png>
</p>

## Results
The results presented in this paper show that TCN's outperform generic RNN architectures like GRUs and LSTMs on a variety of tasks. Furthermore, TCN's exhibit longer memory, in the sense of being able to deal with long-range dependencies, than recurrent architectures with same capacity.

## References
* [TCN paper](https://arxiv.org/pdf/1803.01271.pdf)
