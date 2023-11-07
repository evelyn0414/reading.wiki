### COX-based

Cox Survival model [Youtube](https://www.youtube.com/watch?v=aETMUW_TWV0&list=PLqzoL9-eJTNDdnKvep_YHIwk2AMqHhuJ0&index=8)
* combination of Kaplan miler and exponential model
* assume that hazard changes over time, but hazard ratio is proportional
* can only estimate hazard ratio of factors, cannot predict survival itself

[Optimizing Survival Analysis of XGBoost for Ties to Predict Disease Progression of Breast Cancer](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9091245)
* method: EXSA XGBoost + Cox, based on selected features
* data: 12119 breast cancer patients
* task: risk score, grouping

### RNN/LSTM

T-LSTM

[Recurrent neural networks for multivariate time series with missing values]. Scientific reports 2018.
* Imputation-based: GRU-Simple and GRU-D

[ATTAIN: Attention-based Time-Aware LSTM Networks for Disease Progression Modeling](https://www.ijcai.org/proceedings/2019/0607.pdf) IJCAI-19
* 结合了之前分开有用过的attention和time-aware, added time interval to the attention

### ODE

Neural ODE [Neural Ordinary Differential Equations](https://proceedings.neurips.cc/paper_files/paper/2018/file/69386f6bb1dfed68692a24c8686939b9-Paper.pdf) NeurIPS 2018 | [YouTube](https://www.youtube.com/watch?v=AD3K8j12EIE)
* consider NN not as discrete layers but as a continuous function, a whole big block
* not specifying depth of the network, let it learn by itself
* better than RNN because: 1. more efficient 2. better at irregular time series
* add ODE solver in the forward propagation

ODE2VAE [ODE2VAE: Deep generative second order ODEs with Bayesian neural networks] NeurIPS 2019 

GRU-ODE-Bayes [GRU-ODE-Bayes: Continuous modeling of sporadically-observed time series] NeurIPS 2019 [code](https://github.com/edebrouwer/gru_ode_bayes)

[Integrating Expert ODEs into Neural ODEs: Pharmacology and Disease Progression](https://proceedings.neurips.cc/paper/2021/file/5ea1649a31336092c05438df996a3e59-Paper.pdf) NeurIPS 2021 | [code](https://github.com/ZhaozhiQIAN/Hybrid-ODE-NeurIPS-2021)
* combine (explainable but limited) expert knowledge with ML latent representative power

<img width="992" alt="image" src="https://github.com/evelyn0414/reading/assets/61721952/1a47efdf-ab15-48ee-b51a-9d589fbd040b">



### SSL-based 
[Longitudinal self-supervised learning](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8184636/pdf/nihms-1695311.pdf) 
* dataset: neuroimaging of Alzheimer (2641 of 811 patients) and alcohol dependence (1499 of 274+329)
* Factor disentanglement: one dimension can be explained by a specific factor (brain age), invariant to other factors (e.g. gender, ethnicity)`
<img width="838" alt="Screenshot 2023-10-27 at 18 08 13" src="https://github.com/evelyn0414/reading/assets/61721952/473ccda1-c586-46c2-a9f1-f1996beb7f6f">
* added a cosine loss while training auto-encoder

[Modeling Disease Progression In Retinal OCTs With Longitudinal Self-Supervised Learning](https://arxiv.org/pdf/1910.09420) 19年一个workshop
* dataset: 3308 scans from 221 patients
* pretext task: predict the time interval between two scan images of the same patient
* transfer task: intermediate state -> advanced stage ? by adding a classifier and fine-tune

[Self-Supervised Pretraining and Transfer Learning Enable
Flu and COVID-19 Predictions in Small Mobile Sensing Datasets](https://proceedings.mlr.press/v209/merrill23a/merrill23a.pdf) Conference on Health, Inference, and Learning (CHIL) 2023 | [code](https://github.com/behavioral-data/FluStudy) [data](https://www.synapse.org/#!Synapse:syn22803188/wiki/609492) on request
* dataset: Homekit Flu Monitoring Study: 591k user-days of Fitbit data, 5196 participants, 6 months
* pretext task: same user, reconstruct data, predict Domain Inspired Features (best!)
* transfer task: infer positive / symptoms