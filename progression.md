### ODE

Neural ODE [Neural Ordinary Differential Equations](https://proceedings.neurips.cc/paper_files/paper/2018/file/69386f6bb1dfed68692a24c8686939b9-Paper.pdf) NeurIPS 2018 | [YouTube](https://www.youtube.com/watch?v=AD3K8j12EIE)
* consider NN not as discrete layers but as a continuous function, a whole big block
* not specifying depth of the network, let it learn by itself
* better than RNN because: 1. more efficient 2. better at irregular time series
* add ODE solver in the forward propagation

[Integrating Expert ODEs into Neural ODEs: Pharmacology and Disease Progression](https://proceedings.neurips.cc/paper/2021/file/5ea1649a31336092c05438df996a3e59-Paper.pdf) NeurIPS 2021 | [code](https://github.com/ZhaozhiQIAN/Hybrid-ODE-NeurIPS-2021)
* combine (explainable but limited) expert knowledge with ML latent representative power

<img width="992" alt="image" src="https://github.com/evelyn0414/reading/assets/61721952/1a47efdf-ab15-48ee-b51a-9d589fbd040b">


### COX

### LSTM

[ATTAIN: Attention-based Time-Aware LSTM Networks for Disease Progression Modeling](https://www.ijcai.org/proceedings/2019/0607.pdf) 
* 结合了之前分开有用过的attention和time-aware, added time interval to the attention