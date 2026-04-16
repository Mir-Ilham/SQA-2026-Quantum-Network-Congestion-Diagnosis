# Quantum-Based Diagnosis of Network Congestion Using Statevector Inference

This repository contains my implementation, experiments and run logs for the **Quantum-Based Diagnosis of Network Congestion Using Statevector Inference** project using Qiskit.

**Project Description:** This project explores how quantum statevector simulation can be used as a probabilistic inference mechanism for diagnosing the underlying causes of network congestion in a simplified communication system. The network is modeled as a collection of binary conditions, such as traffic spikes, high utilization on specific links, queue overflows, packet drops, and alert signals. Each condition is represented by a qubit, and logical dependencies between conditions are encoded directly into a quantum circuit using standard quantum gates. By simulating the circuit with the Statevector formalism, the complete probability distribution over all possible combinations of network states is obtained. Conditional inference is then performed by extracting and summing probabilities consistent with observed symptoms, allowing the estimation of likely root causes under different diagnostic scenarios. The project emphasises reasoning under uncertainty, fault propagation, and the interpretability of quantum probabilistic models in a networking context.

---

## Project Goals

1. How to map binary network conditions to qubits
2. How to model logical relationships using quantum gates
3. How to simulate the full statevector of the network model
4. How to perform conditional inference using the statevector
5. How to compare classical and quantum reasoning for fault diagnosis
6. How SNMP alerts and congestion can be analyzed in a logic-based framework

All experiments are run on local simulators.

---

## Setup Instructions

### Recommended: Local Setup with Anaconda

1. **Clone the repository**

   ```bash
   git clone https://github.com/Mir-Ilham/SQA-2026-Quantum-Network-Congestion-Diagnosis.git
   cd SQA-2026-Quantum-Network-Congestion-Diagnosis
   ```

2. **Create and activate a new conda environment**

   ```bash
   conda create -n net-diagnosis python=3.11
   conda activate net-diagnosis
   ```

3. **Install all required packages with exact versions**

   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**

   ```bash
   jupyter notebook
   ```

   or

   ```bash
   python -m notebook
   ```

## How to Run the Project

1. **Open the notebook** `Working_Copy_Quantum_Network_Congestion_Diagnosis 2026.ipynb`
2. **Run** the cells from top to bottom.
3. All results, observations, and conclusions are documented in `run_log.md`.

## Repo Documentation

1. `run_log.md` is the Main experiment log (what was changed, observed results, and conclusions from each run).
2. `change_log.md` Summary of modifications made from the original notebook.
3. `results/` folder Contains plots and output from experiments.
