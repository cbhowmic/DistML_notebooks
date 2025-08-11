# Human Activity Recognition with Distributed Machine Learning

This repository contains two separate Jupyter notebooks implementing Human Activity Recognition (HAR) using:
- **Federated Learning (FL)**
- **Peer-to-Peer Learning (P2PL)**

Both approaches operate on the [UCI HAR dataset](https://archive.ics.uci.edu/ml/datasets/human+activity+recognition+using+smartphones), showcasing distributed learning paradigms for privacy-preserving activity classification.

---

### 1. `Exercise1_FL.ipynb`
- Implements a Federated Learning setup using multiple workers.
- Workers perform local updates and exchange models with the central server.
- Supports adversarial scenarios with attack types (`sign_flip`, `arbitrary`).
- Includes options for standard and resilient aggregation (e.g., average, median, trimmed mean).
- Logs global training/testing accuracy and loss per round.

Link to Exercise 1: https://colab.research.google.com/drive/1OWEUR_HHyAIpYCpqKlj7-to1LP_3a_OM?usp=sharing


### 2. `Exercise2_P2PL.ipynb`
- Simulates decentralized Peer-to-Peer learning.
- Workers exchange models with their neighbors and perform local updates.
- Supports adversarial scenarios with attack types (`sign_flip`, `arbitrary`).
- Includes options for standard and resilient aggregation (e.g., average, median, trimmed mean, adapAgg).
- Logs training/testing accuracy and loss per round for each worker.

Link to Exercise 2: https://colab.research.google.com/drive/1gyA7xuUsbStyR42aTQa3l9wpgdmg1-G2?usp=sharing

---

## ⚙️ Environment Setup

To run the experiments, create a conda environment using the following:

```bash
conda env create -f requirements.yml
conda activate DML_env
```

The notebooks can also be run on Google Colab. 