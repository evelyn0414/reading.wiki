**FedAvg** — [Communication-Efficient Learning of Deep Networks from Decentralized Data](http://proceedings.mlr.press/v54/mcmahan17a.html) Brendan McMahan, Eider Moore, Daniel Ramage, Seth Hampson, Blaise Agüera y Arcas, AISTATS 2017: 1273-1282

#### * Improve heterogeneity issues (Non-IID) *

**FedProx** — [Federated Optimization in Heterogeneous Networks](https://proceedings.mlsys.org/paper/2020/hash/38af86134b65d0f10fe33d30dd76442e-Abstract.html) MLsys 2020
 * Statistical Heterogeneity: add regularization to limit the impact of heterogeneous local updates
   * $\mu=0$ previous, $\mu > 0$ regularized
 * System Heterogeneity: incorporate partial updates instead of dropping stragglers
 * [GitHub repo](https://github.com/litian96/FedProx)

**FD and FAug** — [Communication-Efficient On-Device Machine Learning: Federated Distillation and Augmentation under Non-IID Private Data](https://arxiv.org/pdf/1811.11479.pdf)
* FAug corrects for lacking IIDness by locally running a generative model to fill in the gap.

***
#### Fairness
**q-FedAvg** — [Fair Resource Allocation in Federated Learning](https://arxiv.org/pdf/1905.10497.pdf)
* $q=0$ previous, $q=\infty$ maximum fairness
* [GitHub repo](https://github.com/litian96/fair_flearn)

***

#### Asynchronous
**FedBuff** — [Federated Learning with Buffered Asynchronous Aggregation](https://proceedings.mlr.press/v151/nguyen22b/nguyen22b.pdf)
* Buffered Asynchronous Aggregation

***
#### Optimization

[Adaptive Federated Optimization](https://arxiv.org/abs/2003.00295v5)

**FedAdam** — [Adaptive Federated Optimization using Adam (FedAdam)](https://arxiv.org/abs/2003.00295)

***
#### Multi-Task Learning
**MOCHA** — [Federated Multi-Task Learning](https://arxiv.org/pdf/1705.10467.pdf)
