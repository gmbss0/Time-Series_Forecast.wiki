## Overview

The paper proposes several new strategies on how to improve state-of-the-art results in neural machine translation (NMT). The work builds on previous work (among others [Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473) by making use of the attentional mechanism. The paper investigates two different approaches: a global and a local attention. While the global approach attends to all inputs from the source sequence, the local approach only attends to a subset of the input source.  The results of this paper show that attentional models outperform non-attentional. 

## Model architecture
The general model architecture is shown in the image below, where an encoder-decoder recurrent arrchitecture is used. The encoder is shown in blue and the decoder in red. The implementation of the paper is independent from the choice of the actual recurrent cell (classic RNN, GRU, LSTM...).
![NMT Architecture](https://user-images.githubusercontent.com/62936465/102717235-47867100-42e1-11eb-9e0b-83318a6a4296.png)

When predicting the output word at time step *t* a so called context vector is computed from the decoder hidden state *h_t* and all input encoder hidden states *h_s*. This context vector is computed as a weighted sum of the hidden encoder states. The weights used for this sum are the attention weights. These attention weights are determined by taking the softmax of so-called alignment scores (one alignment score per encoder hidden state). The authors examine three different alignment scores in their experiments:


![Attention](https://user-images.githubusercontent.com/62936465/102717273-8caaa300-42e1-11eb-911d-95d688128d40.png)

![Input-Feeding](https://user-images.githubusercontent.com/62936465/102717308-c24f8c00-42e1-11eb-809e-158220aaaa99.png)
## Alignment function

## References
* [Effective Approaches to Attention based Neural Machine Translation](https://arxiv.org/abs/1508.04025)
* [Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473)