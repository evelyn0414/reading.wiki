Patterns - Dimitris

review Chowdhury et al.

### Vision

SimCLR — [A Simple Framework for Contrastive Learning of Visual Representations](https://proceedings.mlr.press/v119/chen20j/chen20j.pdf) ICML 2020 | [code](https://github.com/google-research/simclr)
* contrastive learning with cropping and color as augmentations
* maximizes agreement between differently transformed views of the same sample via a contrastive cosine similarity loss in the latent space

BYOL - [Bootstrap Your Own Latent
A New Approach to Self-Supervised Learning](https://proceedings.neurips.cc/paper_files/paper/2020/file/f3ada80d5c4ee70142b17b8192b2958e-Paper.pdf) NeurIPS 2020
* not contrastive, done without negative pairs
* iteratively update the representations, use exponential history mean network as the target


### Audio

BYOL-Audio - [BYOL for Audio: Self-Supervised Learning for General-Purpose Audio Representation](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9534474)
* employed normalization and augmentations to modify BYOL for audio SSL
* might be useful: lots of parameters mentioned in the paper



### Health domain

#### Time series

**Neighborhood-based**

NCL - [Neighborhood Contrastive Learning Applied to Online Patient Monitoring](https://proceedings.mlr.press/v139/yeche21a/yeche21a.pdf) ICML 2021 | [code](https://github.com/ratschlab/ncl)

TNC - [Unsupervised Representation Learning for Time Series with Temporal Neighborhood Coding](https://arxiv.org/pdf/2106.00750.pdf) ICLR 2021 | [code](https://github.com/sanatonek/TNC_representation_learning)



Step2Heart

SelfHAR 

CLOCS
