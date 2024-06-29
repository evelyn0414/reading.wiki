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
* similar to BYOL, but target is the cross-relation matrix, push it towards identity matrix


[Contrastive Clustering](https://arxiv.org/pdf/2009.09687.pdf) AAAI2021 [code](https://github.com/Yunfan-Li/Contrastive-Clustering/tree/main)
* 每个feature dimension对应一个cluster，（在他们的任务中）对应一个class
* 两部分contrastive loss：instance-level 和cluster-level，让cluster之间不同
* 矩阵的row是instance的representation，column可以看成cluster的representation (distribution on the dataset)
* 是不是可以用这个方法来让每个feature dimension包含不同的信息？能有更明显的cluster？

### Audio

survey - [Audio Self-supervised Learning: A Survey](https://www.cell.com/patterns/pdf/S2666-3899(22)00241-0.pdf) Patterns Review 2022
* 

Wav2vec (2.0) - Facebook
* Audio wave based contrastive learning (CNN first)
* contrast between before transformer and after transformer 

HuBERT - Facebook 2021
* predict K-means clustering sudo label

BigSSL-CAP 2022 Google
Wav2vec loss on mel-spectrogram


COLA - [Contrastive learning of general-purpose audio representations](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9413528) ICASSP 2021 | Google | [code](https://github.com/google-research/google-research/tree/master/cola)
* same audio as positive pair, others in batch as negative

BYOL-Audio - [BYOL for Audio: Self-Supervised Learning for General-Purpose Audio Representation](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9534474) | [code](https://github.com/nttcslab/byol-a)
* employed normalization and augmentations to modify BYOL for audio SSL
* might be useful: lots of parameters mentioned in the paper

M2D - [Masked Modeling Duo: Learning Representations by Encouraging Both Networks to Model the Input](https://arxiv.org/pdf/2210.14648) | [code](https://github.com/nttcslab/m2d)
* MAE in the way of BYOL (non reconstruction, let the masked and unmasked input has the same representation directly)
* Maximize the similarity between masked ground truth (from target network) and generated patches (p + online network)

CLAR - [Contrastive Learning of Auditory Representations](https://proceedings.mlr.press/v130/al-tahan21a/al-tahan21a.pdf) AISTATS 2021 [code](https://github.com/haideraltahan/CLAR)
* time-frequency audio features is better than 1D; no contrast between them
* **semi-supervised**: using supervised CE and contrastive learning CL simultaneously while training
* baseline: CE, SupCon, SimCLR

[Multi-Format Contrastive Learning of Audio Representations](https://arxiv.org/pdf/2103.06508.pdf) Google Deepmind | Self-Supervised Learning for Speech and Audio Processing Workshop @ NeurIPS 2020
* similar to time-frequency consistency
* maximizing the agreement between the raw audio and its spectral representation

ATST [Self-Supervised Audio Teacher-Student Transformer for Both Clip-Level and Frame-Level Tasks](https://arxiv.org/pdf/2306.04186) | [code](https://github.com/Audio-WestlakeU/audiossl)
* Teacher-student (BYOL architecture), 
* Clip+Frame, combine together through distillation

[SSAST: Self-Supervised Audio Spectrogram Transformer](https://arxiv.org/pdf/2110.09784) AAAI 2022 | MIT
* joint discriminative and generative masked spectrogram patch modeling using unlabeled audio from AudioSet and Librispeech
* two MLP heads for contrastive/reconstruction

[MAE-AST: Masked Autoencoding Audio Spectrogram Transformer](https://www.isca-archive.org/interspeech_2022/baade22_interspeech.pdf) Interspeech 2022 | [code](https://github.com/YuanGongND/ssast)
* improve upon SSAST in efficiency and outperform

Audio-MAE [Masked Autoencoders that Listen](https://openreview.net/pdf?id=MAMOi89bOL)  | Meta & CMU | NeurIPS 2022 | [code](https://github.com/facebookresearch/AudioMAE)

[uaMix-MAE: Efficient Tuning of Pretrained Audio Transformers with Unsupervised Audio Mixtures](https://arxiv.org/pdf/2403.09579) | [code](https://github.com/PLAN-Lab/uamix-MAE)
* use contrastive learning to tune MAE pretrained model, with the idea from CV [contrastive tuning](https://arxiv.org/pdf/2304.10520)
* employ mixup to enhance the efficiency, using less unlabeled data in CL


### Using additional information

[Supervised contrastive learning](https://proceedings.neurips.cc/paper/2020/file/d89a66c7c80a29b1bdbab0f2a1a94af8-Paper.pdf) NIPS2020 [code](https://github.com/google-research/google-research/tree/master/supcon) [pytorch](https://github.com/HobbitLong/SupContrast) google


[Contrastive learning of heart and lung sounds for label-efficient diagnosis](https://www.sciencedirect.com/science/article/pii/S2666389921002671) Patterns [code](https://github.com/stanfordmlgroup/selfsupervised-lungandheartsounds/blob/main/utils/loss.py) Stanford + Harvard
* 用metadata (sex, age, recording location)来进行positive和negative sample 的选择, supervised contrastive loss
* diagnosing heart and lung diseases through heart and lung sound recordings
* linear(representation evaluation) 和finetuning (initialization evaluation) 都evaluate了

[Weakly Supervised Contrastive Learning](https://arxiv.org/abs/2110.04770) ICCV2021 [code](https://github.com/mingkai-zheng/WCL)
* first head: instance discrimination, infoNCE (NT-Xent) loss
* second head: weak label based on the connected component labeling process, supervised contrastive loss

#### Lung sounds

[Patch-Mix Contrastive Learning with Audio Spectrogram Transformer on Respiratory Sound Classification](https://arxiv.org/pdf/2305.14032.pdf) InterSpeech 2023 [code](https://github.com/raymin0223/patch-mix_contrastive_learning/blob/main/method/patchmix_cl.py)
* architecture: Audio Spectrogram Transformer (AST)
* mixup patches and contrast similarity of both

[Stethoscope-guided Supervised Contrastive Learning] ICASSP 2024
* promoting similarity in the same class, 包括不同domain的
* stop-gradient of target representation proves useful
* 其实还是supcon？

#### combining language models / LLM

CLIP - [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/pdf/2103.00020.pdf) ICLR2021 openAI [open implementation](https://github.com/mlfoundations/open_clip/blob/main/src/open_clip/loss.py#L66)
* 同时train text和vision encoder， 让同一对pair的相似 其他的不相似 
* 问题：有false negative pairs

CLAP - [Learning audio concepts from natural language supervision](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10095889) Microsoft ICASSP2023 [code](https://github.com/microsoft/CLAP)
* Zero-Shot, Frozen, Finetuning evaluation都做了
* downstream: sound event classification, speech emotion recognition

MedCLIP - [MedCLIP: Contrastive Learning from Unpaired Medical Images and Text](https://arxiv.org/pdf/2210.10163.pdf) EMNLP2022 [code](https://github.com/RyanWangZf/MedCLIP/blob/main/medclip/losses.py)
* two challenges:
    1. Limited medical paired data, mostly only label, no reports
    2. False negatives. Different pairs can be similar.
* method: Decouple Image-Text Pairs with Medical Knowledge Extractor: map label/report to a vector of 14 entities using MetaMap
* differentiate samples via their semantic similarities, and define similarity soft targets, a Semantic Matching Loss
* 那我们直接用symptom的向量算similarity试一下呢？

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
