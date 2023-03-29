
survey — [Towards Personalized Federated Learning](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9743558)
<img src="https://pic2.zhimg.com/80/v2-aa0e4e1b0311cad2eedca3c18aed3a4d_1440w.jpg" width="600" >


FedBN — [FedBN: Federated Learning on non-IID Features via Local Batch Normalization](https://openreview.net/forum?id=6YEQUn0QICG) ICLR 2021

* keep local BN layers 

FedAP — [FedAP: Adaptive Personalization in Federated Learning for Non-IID Data](https://arxiv.org/pdf/2112.00734.pdf)

* upon FedBN: calculate similarity pairwise matrix as weights, single model for each client in server aggregation

### Regularization-based pFL

pFedMe — [Personalized Federated Learning with Moreau Envelopes](https://papers.nips.cc/paper/2020/hash/f4f1f13c8289ac1b1ee0ff176b56fc60-Abstract.html) NeurIPS 2020

Ditto — [Ditto: Fair and robust federated learning through personalization](https://proceedings.mlr.press/v139/li21h.html) ICML 2021 [code](https://github.com/litian96/ditto)
* Each client keep a global model (for aggregation and regularization) and a local model (for personalization)
* In each round train the global model first, and train the local model with regularization similar to FedProx.


### Transfer Learning

Fed-health — [Fed-health: A federated transfer learning framework for wearable healthcare](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9076082)

### Meta-learning

Per-FedAvg (MAML) — [Personalized Federated Learning with Theoretical Guarantees: A Model-Agnostic Meta-Learning Approach](https://proceedings.neurips.cc/paper/2020/hash/24389bfe4fe2eba8bf9aa9203a44cdad-Abstract.html) NeurIPS 2020

### Multi-Task Learning
MOCHA — [Federated Multi-Task Learning](https://arxiv.org/pdf/1705.10467.pdf)

### User clustering

[Three Approaches for Personalization with Applications to Federated Learning](https://arxiv.org/pdf/2002.10619.pdf) | [code](https://github.com/sheetalreddy/Three-Approaches-for-Personalization-with-Applications-to-FederatedLearning)

ClusterFL — [ClusterFL: A Similarity-Aware Federated Learning System for Human Activity Recognition](https://dl.acm.org/doi/pdf/10.1145/3458864.3467681)

ClusteredFL — [Clustered federated learning: Model- agnostic distributed multitask optimization under privacy constraints](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9174890)

### Personalized aggregation

APFL — [Adaptive Personalized Federated Learning](https://arxiv.org/pdf/2003.13461.pdf)
* three models for each client: global, local and personalized mixture of global and local models with an $\alpha$
* adaptively update the alpha using gradient descent | [code](https://github.com/MLOPTPSU/FedTorch/blob/b58da7408d783fd426872b63fbe0c0352c7fa8e4/fedtorch/comms/utils/flow_utils.py#L240)

FedALA — [FedALA: Adaptive Local Aggregation for Personalized Federated Learning](https://arxiv.org/pdf/2212.01197.pdf) | [code](https://github.com/TsingZ0/FedALA)
* adaptively learning element-wise aggregation weights

FedFomo — [Personalized Federated Learning with First Order Model Optimization](https://openreview.net/forum?id=ehJqJQk9cw) ICLR 2021
* client download multiple models from server and approximate weights for aggregation

FedPHP — [FedPHP: Federated Personalization with Inherited Private Models](https://link.springer.com/chapter/10.1007/978-3-030-86486-6_36) ECML PKDD 2021
* use temporal ensembling (?) of a client' historical personalized models to supervise the personalization process in the next global round

FedAMP — [Personalized **Cross-Silo** Federated Learning on non-IID Data](https://ojs.aaai.org/index.php/AAAI/article/view/16960) AAAI 2021

APPLE — [Adapt to Adaptation: Learning Personalization for Cross-Silo Federated Learning](https://www.ijcai.org/proceedings/2022/301) IJCAI 2022

### Feature (representation) 

FedPer — [Federated Learning with Personalization Layers](https://arxiv.org/pdf/1912.00818.pdf)
* base + personalization layer

FedRep — [Exploiting Shared Representations for Personalized Federated Learning](http://proceedings.mlr.press/v139/collins21a.html) ICML 2021
* shared data representation across clients and unique local heads for each client