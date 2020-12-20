## Overview

The authors of the paper propose a model relying entirely on attention mechanism, completly renouncing on recurrencies or convolutions. This model called Transformer outperforms previous state-of-the-art models and is significantly faster to train (as it allows more parallelization). 

## Model Architecture
The transformer model consists of an encoding and a decoding part, where both parts are built of N identical stacks of layers respectively. The encoder layer consists of two sub-layers: multi-head attention and a feed-forward network. Each of the sub-layers makes use of skip connections, followd by a normalization layer. The decoder layer consists of three sub-layers with an addidtional sub-layer compared to the encoder that performs multi-head attention on the encoder stack output. 
<p align="center">
 <img src=>
</p>

## Scaled-Dot-Product Attention



## Multi-Head-Attention

## References
* [Attention is All You Need (2017)](https://arxiv.org/abs/1706.03762)
* [The illustrated Transformer](http://jalammar.github.io/illustrated-transformer)