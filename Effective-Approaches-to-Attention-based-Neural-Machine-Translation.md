## Overview

The paper proposes several new strategies on how to improve state-of-the-art results in neural machine translation (NMT). The work builds on previous work (among others [Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473)) by making use of the attentional mechanism. The paper investigates two different approaches: a global and a local attention. While the global approach attends to all inputs from the source sequence, the local approach only attends to a subset of the input source.  The results of this paper show that attentional models outperform non-attentional. 

## Model architecture
The general model architecture is shown in the image below, where an encoder-decoder recurrent arrchitecture is used. The encoder is shown in blue and the decoder in red. The implementation of the paper is independent from the choice of the actual recurrent cell (classic RNN, GRU, LSTM...).

<p align ="center">
 <img src=https://user-images.githubusercontent.com/62936465/102717235-47867100-42e1-11eb-9e0b-83318a6a4296.png>
</p>

When predicting the output word at time step *t* a so called context vector is computed from the decoder hidden state *h_t* and all input encoder hidden states *h_s*. This context vector is computed as a weighted sum of the hidden encoder states. The weights used for this sum are the attention weights. 

<p align ="center">
 <img src=https://user-images.githubusercontent.com/62936465/102717273-8caaa300-42e1-11eb-911d-95d688128d40.png>
</p>


These attention weights are determined by taking the softmax of so-called alignment scores. Here, one alignment score between decoder state and each of the individual encoder states is calculated. The authors examine three different alignment scores in their experiments (see paper for detailed results of different alignment functions):

<p align ="center">
 <img src=https://user-images.githubusercontent.com/62936465/102717924-97ffcd80-42e5-11eb-801e-9c53585a6952.png>
</p>

The context vector *c_t* is subsequently concatenated with the hidden decoder state *h_t* and fed into a dense layer with tanh activation. This so-called attentional vector is finally fed into a softmax layer to predict the word to output at the current time step. Moreover, the attentional vector is fed into the input decoder state at the next time step *t+1*.

<p align ="center">
 <img src=https://user-images.githubusercontent.com/62936465/102717308-c24f8c00-42e1-11eb-809e-158220aaaa99.png>
</p>

## Comparison to [Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473)
The work done by the authors differs from Bahdanau et al. (2015) in following points:
* use only top-layer encoder and decoder states
* simplify computation pathby using current hidden state *h_t* instead of previous state *h_t-1*
* experiment with more alignment functions

## References
* [TensorFlow implementetation of Luong's attention](https://www.tensorflow.org/addons/api_docs/python/tfa/seq2seq/LuongAttention)
* [TensorFlow implementetation of Bahdanaus's attention](https://www.tensorflow.org/addons/api_docs/python/tfa/seq2seq/BahdanauAttention)
* [Effective Approaches to Attention based Neural Machine Translation](https://arxiv.org/abs/1508.04025)
* [Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473)