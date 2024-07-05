### Health-related
[PneumoLLM: Harnessing the Power of Large Language Model for Pneumoconiosis Diagnosis](https://arxiv.org/pdf/2312.03490)

* Input: Chest Radiography
* Method: finetuning adaptors
* Use a pre trained CLIP model for both text and image encoder (CLAP in audio case)
* Add adaptor, trainable prompt, classifier, three part trainable
* mask attention for prompt, unidirectional attention 

[A foundation model for generalizable disease detection from retinal images](https://www.nature.com/articles/s41586-023-06555-x.pdf) nature 2023
* Input: retinal images
* Method: fine-tuning entire
* curate open datasets to train two modalities 2 models
* 8 datasets, three groups of evaluation tasks, fine-tuning, including external evaluation (fine tune on A test on B)
* MAE and 4 contrastive methods
* interpretability through a tool using salient map
* some analysis on distribution shift

[Large Language Models for Cuffless Blood Pressure Measurement From Wearable Biosignals](https://arxiv.org/abs/2406.18069)
* Data: handcrafted features from ECG and PPG
* Way: prompt designing & finetuning
* context-enhanced prompts, domain knowledge + user information
* compared 10 LLMs, compared size of training data needed

### method
[AutoLoRa: An Automated Robust Fine-Tuning Framework](https://openreview.net/pdf?id=09xFexjhqE)  ICLR 2024 | [code](https://github.com/GodXuxilie/RobustSSL_Benchmark/tree/main/Finetuning_Methods/AutoLoRa)
* challenge: divergence between adversarial and natural objectives
* introduce a low-rank (LoRa) branch that disentangles RFT into two distinct components: optimizing natural objectives via the LoRa branch and adversarial objectives via the feature extractor