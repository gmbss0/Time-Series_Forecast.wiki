## Overview

The authors of the paper propose a model relying entirely on attention mechanism, completly renouncing on recurrencies or convolutions. This model called Transformer outperforms previous state-of-the-art models and is significantly faster to train (as it allows more parallelization). 

## Model Architecture
The transformer model consists of an encoding (left block) and a decoding part (right block), where both parts are built of N identical stacks of layers respectively. The encoder layer consists of two sub-layers: multi-head attention and a feed-forward network. Each of the sub-layers makes use of skip connections, followd by a normalization layer. The decoder layer consists of three sub-layers with an addidtional sub-layer compared to the encoder that performs multi-head attention on the encoder stack output. 
<p align="center">
 <img src=https://user-images.githubusercontent.com/62936465/102718847-d77ce880-42ea-11eb-9bf0-c9a90e93efcb.png>
</p>

## Scaled-Dot-Product Attention
The attention described by the authors is computed as a weighted sum of the values *V*. The attention weights are calculated using the queries *Q* and the keys *K*. Values, keys and queries are linear projections of the input embeddings into a d-dimensional space. The projections are learned during training together with other model parameters. The attention function is identical to the dot-product attention of [Effective Approaches to Attention-based Neural Machine Translation](https://arxiv.org/abs/1508.04025) with an additional scaling by the square-root of the keys dimension *d_k*:

<p align="center">
 <img src=https://user-images.githubusercontent.com/62936465/102719678-9b985200-42ef-11eb-8969-1b68de70e0fe.png>
</p>

The scaled-dot-product attention outperforms the unscaled function especially for large *d_k*. The authors suspect that for large values of *d_k* the dot-product grows large in magnitude pushing the softmax into regions, where the gradient will be very small.

<p align="center">
 <img src=https://user-images.githubusercontent.com/62936465/102719306-a5b95100-42ed-11eb-8233-ebad4a28f812.png>
</p>

## Multi-Head-Attention
The authors had sucess linearly projecting the queries, keys and values not only one time but *h* different times. Subsequently, scaled-dot-product attention is performed in parallel for every differnt head *h*. This is described as Multi-Head-Attention and allows the model to attend from different representation sub-spaces at different positions. 
<p align="center">
 <img src=https://user-images.githubusercontent.com/62936465/102719376-06e12480-42ee-11eb-8316-12bb7156b15d.png>
</p>

The outputs of the *h* different heads are concatenated and passed through a linear layer to project it back to the required dimension. The dimension *d_h* of each head is calculated with *d_h = d/h* in order to keep the computational cost similar to using only one head.

<p align="center">
 <img src=https://user-images.githubusercontent.com/62936465/102720058-2f6b1d80-42f2-11eb-9d0c-05272fbe5869.png>
</p>

## References
* [Attention is All You Need (2017)](https://arxiv.org/abs/1706.03762)
* [Transformer model for language understanding](https://www.tensorflow.org/tutorials/text/transformer)
* [The illustrated Transformer](http://jalammar.github.io/illustrated-transformer)