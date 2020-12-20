## Overview

The paper proposes several new strategies on how to improve state-of-the-art results in neural machine translation (NMT). The work builds on previous work (among others [Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473) by making use of the attentional mechanism. The paper investigates two different approaches: a global and a local attention. While the global approach attends to all inputs from the source sequence, the local approach only attends to a subset of the input source.  The results of this paper show that attentional models outperform non-attentional. 

## Model architecture
![NMT Architecture](https://user-images.githubusercontent.com/62936465/102717235-47867100-42e1-11eb-9e0b-83318a6a4296.png)

![Attention](https://user-images.githubusercontent.com/62936465/102717273-8caaa300-42e1-11eb-911d-95d688128d40.png)

![Input-Feeding](https://user-images.githubusercontent.com/62936465/102717308-c24f8c00-42e1-11eb-809e-158220aaaa99.png)
## Alignment function

## References
* [Effective Approaches to Attention based Neural Machine Translation](https://arxiv.org/abs/1508.04025)
* [Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473)