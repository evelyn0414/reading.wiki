**FedAvg** — [Communication-Efficient Learning of Deep Networks from Decentralized Data](http://proceedings.mlr.press/v54/mcmahan17a.html) AISTATS 2017. Brendan McMahan, Eider Moore, Daniel Ramage, Seth Hampson, Blaise Agüera y Arcas.  

#### Improve heterogeneity issues (Non-IID)

<details><summary> **FedProx** — [Federated Optimization in Heterogeneous Networks](https://proceedings.mlsys.org/paper/2020/hash/38af86134b65d0f10fe33d30dd76442e-Abstract.html) MLsys 2020 | [code](https://github.com/litian96/FedProx)</summary>
 * Statistical Heterogeneity: add regularization in objective to limit the impact of heterogeneous local updates, $\mu=0$ previous, $\mu > 0$ regularized
 * System Heterogeneity: incorporate partial updates instead of dropping stragglers
</details>
**FD and FAug** — [Communication-Efficient On-Device Machine Learning: Federated Distillation and Augmentation under Non-IID Private Data](https://arxiv.org/pdf/1811.11479.pdf)
* FAug does data augmentation by running a GAN to locally reproduce the data samples of all devices (require uploading local samples)
* FD exchanges not the model parameters but the per-label model output, and see mean model output as teacher's output for distillation

#### Fairness
**q-FedAvg** — [Fair Resource Allocation in Federated Learning](https://arxiv.org/pdf/1905.10497.pdf) | [code](https://github.com/litian96/fair_flearn)
* q in objective tunes the amount of fairness: $q=0$ -> previous, $q=\infty$ -> maximum fairness

#### Asynchronous
**FedBuff** — [Federated Learning with Buffered Asynchronous Aggregation](https://proceedings.mlr.press/v151/nguyen22b/nguyen22b.pdf)
* Buffered Asynchronous Aggregation, Buffer Size = K

#### Optimization

[Adaptive Federated Optimization](https://arxiv.org/abs/2003.00295v5)

**FedAdam** — [Adaptive Federated Optimization using Adam (FedAdam)](https://arxiv.org/abs/2003.00295)


