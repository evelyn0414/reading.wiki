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

Barlow twins - [Barlow twins: Self-supervised learning via redundancy reduction](https://proceedings.mlr.press/v139/zbontar21a/zbontar21a.pdf) PMLR | [code](https://github.com/facebookresearch/barlowtwins)
*


### Audio

survey - [Audio Self-supervised Learning: A Survey](https://www.cell.com/patterns/pdf/S2666-3899(22)00241-0.pdf) Patterns Review 2022
* 

COLA - [Contrastive learning of general-purpose audio representations](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9413528) ICASSP 2021 | Google | [code](https://github.com/google-research/google-research/tree/master/cola)
* same audio as positive pair, others in batch as negative

BYOL-Audio - [BYOL for Audio: Self-Supervised Learning for General-Purpose Audio Representation](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9534474) | [code](https://github.com/nttcslab/byol-a)
* employed normalization and augmentations to modify BYOL for audio SSL
* might be useful: lots of parameters mentioned in the paper



### Health domain

#### Time series

**Neighborhood-based**

NCL - [Neighborhood Contrastive Learning Applied to Online Patient Monitoring](https://proceedings.mlr.press/v139/yeche21a/yeche21a.pdf) ICML 2021 | [code](https://github.com/ratschlab/ncl)

TNC - [Unsupervised Representation Learning for Time Series with Temporal Neighborhood Coding](https://arxiv.org/pdf/2106.00750.pdf) ICLR 2021 | [code](https://github.com/sanatonek/TNC_representation_learning)

[Self-Supervised Pretraining and Transfer Learning Enable
Flu and COVID-19 Predictions in Small Mobile Sensing Datasets](https://proceedings.mlr.press/v209/merrill23a/merrill23a.pdf) Conference on Health, Inference, and Learning (CHIL) 2023 | [code](https://github.com/behavioral-data/FluStudy) [data](https://www.synapse.org/#!Synapse:syn22803188/wiki/609492) on request
* dataset: Homekit Flu Monitoring Study: 591k user-days of Fitbit data, 5196 participants, 6 months
* pretext task: same user, reconstruct data, predict Domain Inspired Features (best!)
* transfer task: infer positive / symptoms

Step2Heart

SelfHAR 

CLOCS
