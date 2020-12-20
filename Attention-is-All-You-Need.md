## Overview

The authors of the paper propose a model relying entirely on attention mechanism, completly renouncing on recurrencies or convolutions. This model called Transformer outperforms previous state-of-the-art models and is significantly faster to train (as it allows more parallelization). 

## Model Architecture
The transformer model consists of an encoding (left block) and a decoding part (right block), where both parts are built of N identical stacks of layers respectively. The encoder layer consists of two sub-layers: multi-head attention and a feed-forward network. Each of the sub-layers makes use of skip connections, followd by a normalization layer. The decoder layer consists of three sub-layers with an addidtional sub-layer compared to the encoder that performs multi-head attention on the encoder stack output. 
<p align="center">
 <img src=https://user-images.githubusercontent.com/62936465/102718847-d77ce880-42ea-11eb-9bf0-c9a90e93efcb.png>
</p>

## Scaled-Dot-Product Attention
<p align="center">
 <img src=https://user-images.githubusercontent.com/62936465/102719306-a5b95100-42ed-11eb-8233-ebad4a28f812.png>
</p>

## Multi-Head-Attention
<p align="center">
 <img src=https://user-images.githubusercontent.com/62936465/102719376-06e12480-42ee-11eb-8316-12bb7156b15d.png>
</p>

## References
* [Attention is All You Need (2017)](https://arxiv.org/abs/1706.03762)
* [Transformer model for language understanding](https://www.tensorflow.org/tutorials/text/transformer)
* [The illustrated Transformer](http://jalammar.github.io/illustrated-transformer)