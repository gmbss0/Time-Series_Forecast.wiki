## Overview
Attention is being extensively studied to understand and investigate the linguistic capabilities of Transformers. So far, interpretation approaches are purely based on the attention weights produced by the model. The authors however show that attention weights alone are only one part that determines the output of a Transformer, the other being the norm of the transformed input vectors. 

## Why vector norms?
The assumption behind analysing solely the attention weights is that a high attention weight automatically reflects in a high contribution to the output. The authors show that this is not the case. To compute an output Transformers perform a weighted sum of the input (values *V*) scaled with the attention weights. This may lead to a scenario where an input with a very low attention weight may still be the input carrying most information, if its norm is substantially larger than of the other inputs.

<p align="center">
 <img src="https://user-images.githubusercontent.com/62936465/102789776-e031f500-43a4-11eb-984a-7a6068728451.png" width=400>
</p>

## Results
Thus, the authors propose not to analyse the attention weights, but the norm of the weighted transformed vector: || a*f(x)|| . The authors compare previous attention analysis of BERT with their norm-based approach and show:
1. The value of the norm ||f(x)|| varies between 0.78 and 1.22 of the average ||f(x)|| and thus highly affects the real importance of an input for the prediction.
2. Previous results seem to show that BERT puts high attention on specific tokens like [CLS], [SEP] and punctuations. The norm-based approach shows that this is actually not the case at all, demonstrating that the norm of f(x) is controlled by BERT in order to control the overall contribution of an input. Contrary, the authors were able to show that attention and norm can even cancel each other out like for the tokens [CLS] and [SEP] (negative Spearman's correlation between attention weights and norm).
3. The self-attention regulates the contribution of highly frequent tokens like [SEP] by adjusting ||f(x)|| and not the attention weights *a* (0.7 Spearman Correlation between frequency rank of word and ||f(x)|| while 0.06 correlation with a).
4. The alignments betwen source-target attention are considerably improved by the norm-based attention analysis approach, with alignments being more reasonable compared to weights-based approaches.

## References
* [Attention is Not Only a Weight: Analyzing Transformers with Vector Norms](https://arxiv.org/abs/2004.10102)
* [My summary of the Transformer model](https://github.com/gianmarcobesso/Time-Series_Forecast/wiki/Attention-is-All-You-Need)
* [BERT](https://arxiv.org/abs/1810.04805)