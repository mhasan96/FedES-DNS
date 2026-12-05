<div align="center">

# FedES: Federated DNS Traffic Analysis
### Ensemble learning and homomorphic encryption for DNS traffic management

**Federated learning · Random Forest · MLP · Paillier encryption · DNS analytics**

[Method](#method) · [Results](#results) · [Deployment](#deployment) · [Result tables](results/)

</div>

We developed FedES to analyze DNS query logs across distributed clients and predict browsing categories. The project combines Random Forest and multilayer perceptron models with federated learning and partially homomorphic encryption. We also built FedMLP as an MLP-only comparison and tested the traffic-management workflow on a small Ubuntu virtual machine.

![FedES architecture](assets/architecture.png)

*Local data processing, federated model updates, and ensemble prediction.*

## What we did

- Collected one month of DNS logs from an office network serving approximately 200 users.
- Consolidated **6,715,309 records and 29 columns** with SQL and Google BigQuery.
- Engineered time and domain features, including office hours, weekday, domain length, entropy, and character counts.
- Integrated Paillier partially homomorphic encryption into the data-processing design.
- Compared local MLP, GBM, XGBoost, and Random Forest models.
- Developed FedMLP and the RF–MLP FedES ensemble across **five clients**.
- Evaluated communication rounds, ensemble prediction, cross-validation, and CPU utilization.

## Data collection and features

NXFilter runs in a Linux container on Proxmox as the network's DNS resolver and logger. The core router directs DNS requests to NXFilter. Daily logs are merged in BigQuery and enriched with time, domain, and user-context attributes.

![DNS data collection](assets/data-collection.png)

| Feature group | Examples |
| --- | --- |
| DNS activity | Query count, query type, domain, category |
| Time | Weekday, hour, office-hour period |
| Domain structure | Length, character entropy, special characters, subdomains, query parameters, hyphens, dots, digits |
| User context | Age group and demographic attributes used in the study |

The prediction target is the browsing category. This experiment evaluates category prediction using regression metrics; it does not provide an attack-detection accuracy.

## Method

1. Merge and preprocess DNS logs, then extract time and domain features.
2. Apply the Paillier encryption-based processing design and prepare numerical inputs.
3. Divide the data among five local clients.
4. Train local models and exchange updates with the global server.
5. Compare the MLP-only FedMLP model with FedES, which combines MLP and Random Forest predictions.
6. Evaluate the models at 50, 60, and 100 communication rounds.

The MLP uses two hidden layers with **200 and 100 neurons**, ReLU activation, RMSProp, and random seed 42. Random Forest experiments vary the number of trees from 100 to 500. The framework uses weighted aggregation and an ensemble prediction stage.

## Results

### Local models

| Model | MSE | R² | MAE | RMSE |
| --- | ---: | ---: | ---: | ---: |
| MLP | 99.8206 | 0.6662 | 6.7064 | 9.9910 |
| GBM | 99.3776 | 0.6677 | 7.1291 | 9.9688 |
| XGBoost | 101.7325 | 0.6598 | 7.2200 | 10.0863 |
| **Random Forest** | **4.3072** | **0.9856** | **0.2744** | **2.0754** |

Random Forest gives the lowest errors in the local-model comparison. Increasing the tree count produces only small changes: MSE ranges from 4.2469 to 4.3072 across 100–500 trees.

![Random Forest validation curve and residuals](assets/rf-validation.png)

### Federated ensemble

| FedES configuration | Rounds | MSE | R² | MAE | RMSE |
| --- | ---: | ---: | ---: | ---: | ---: |
| Baseline | 50 | 22.5677 | 0.7323 | 3.7822 | 6.32842 |
| CV + ensemble | 50 | 6.7120 | 0.3212 | 3.2210 | 5.24016 |
| Baseline | 60 | 23.17425 | 0.7323 | 3.2822 | 5.8743 |
| CV + ensemble | 60 | 7.6212 | 0.6137 | 2.1027 | 1.1234 |
| Baseline | 100 | 26.54412 | 0.7743 | 3.2312 | 6.2241 |
| CV + ensemble | 100 | 5.3261 | 0.6128 | 3.1231 | 1.3218 |

Cross-validation and ensemble prediction reduce MSE in all three FedES configurations. R² decreases in these comparisons, so the changes do not improve every metric. The local Random Forest results and federated results are separate experiments.

Several MSE/RMSE pairs in the federated tables are inconsistent. The values above retain their experimental-table precision; reconciling them requires the saved predictions. Complete FedMLP and FedES comparisons are in [federated-results.csv](results/federated-results.csv).

## Deployment

We tested DNS request interception and category prediction using **Bind9 on an Ubuntu VM with 2 GB RAM and one CPU core**.

| Measurement | Value |
| --- | ---: |
| Total script elapsed time | 9 min 49.802 s |
| User CPU time | 2.874 s |
| System CPU time | 0.286 s |
| Lowest CPU utilization in the sensitivity study | 3.15% at 60 rounds, 100 trees, and 100 neurons |

These timings cover the script run, not per-query inference latency. Broader network testing and cryptographic validation remain future work.

## Team

Md. Fahim-Ul-Islam · Syed Abed Hossain · Mehedi Hasan · Md. Tahmid Rahman · Amitabha Chakrabarty · Md. Golam Rabiul Alam · Hyeonjeon Moon · Md. Jalil Piran

**Project:** *Secure DNS Traffic Management with Federated Ensemble-Learning and Homomorphic Encryption*

[Mehedi Hasan](https://sites.google.com/view/i-am-mehedi) · [Research profile](https://github.com/mhasan96)
