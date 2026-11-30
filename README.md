# PPFID-IoMT:
# PPFID-IoMT

Privacy-preserving federated intrusion detection for IoMT-enabled healthcare environments using knowledge distillation, pseudo-data generation, and dynamic Pareto optimization.

## 🔎 Overview

Connected Internet of Medical Things (IoMT) devices support healthcare services but also introduce security and privacy challenges. Federated learning (FL) enables healthcare institutions to collaboratively train an intrusion detection model without exchanging raw data. However, keeping data local does not eliminate the risk of information leakage through federated communication.

PPFID-IoMT addresses four key challenges:

- **Privacy risks:** Exposure to membership inference attacks (MIAs) and data reconstruction attacks (DRAs).
- **Resource constraints:** Limited computational capacity, memory, and energy on IoMT devices.
- **Data heterogeneity:** Differences in traffic patterns and attack distributions across healthcare institutions.
- **Privacy–performance trade-off:** Maintaining effective intrusion detection while incorporating privacy-preserving mechanisms.

## ⚙️ Proposed Framework

PPFID-IoMT integrates the following components:

- **Two-stage federated training:** Coordinates learning across participating hospital-edge servers.
- **Knowledge distillation:** Transfers knowledge to a lightweight student model for deployment on resource-constrained IoMT devices.
- **Pseudo-data generation:** Supports student-model training under heterogeneous local data distributions.
- **Dynamic Pareto optimization (DPO):** Adaptively balances competing privacy and detection objectives during training.
- **Federated communication:** Exchanges the framework's designated components without transmitting updated teacher or student model parameters.

## 📂 Project Structure

The repository currently contains the following Jupyter notebooks and documentation files:

| File | Description |
|---|---|
| `IoMT_TrafficData_Preprocessing.ipynb` | Data preprocessing and preparation for the IoMT-TrafficData dataset |
| `MedSec25_Data_Preprocessing.ipynb` | Data preprocessing and preparation for the MedSec-25 dataset |
| `ppfid-iomt-framework.ipynb` | Implementation of the proposed PPFID-IoMT framework, including the CGAN component |
| `ppfid-iomt-framework-without-CGAN.ipynb` | Implementation of the PPFID-IoMT framework without the CGAN component |
| `README.md` | Project overview, documentation, and usage instructions |


## 📊 Datasets

The framework is evaluated on:

| Dataset | Access |
|---|---|
| IoMT-TrafficData | https://www.kaggle.com/datasets/abhinavmangalore/iomt-traffic-data|
| MedSec-25 | https://www.kaggle.com/datasets/abdullah001234/medsec-25-iomt-cybersecurity-dataset |

Dataset files should be obtained separately unless their redistribution is permitted.



## 📄 Citation

Add the paper's citation and BibTeX entry when available.

## 📜 License


