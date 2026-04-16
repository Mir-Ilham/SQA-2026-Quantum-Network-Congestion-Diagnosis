# Run Log: Quantum-Based Diagnosis of Network Congestion Using Statevector Inference

**Student:** Mir Hasan Mohammad Ilham  
**Project:** Quantum-Based Diagnosis of Network Congestion Using Statevector Inference  
**Date Started:** April 2026  
**Environment:** Local (Python 3.11.9) + qiskit 2.3.0, qiskit-machine-learning 0.9.0

**Objectives:**  
I ran the provided notebook, executed the predefined diagnostic scenarios, captured conditional probabilities, modified evidence (changing one observed symptom), compared results, and explained the diagnostic reasoning using the statevector model.

---

## Run 1: Baseline Execution

**Changes made:** View [change_log.md](./change_log.md) file for changes made in the original notebook

### Prerequisites

- Opened and ran the full cleaned notebook in Jupyter.
- Confirmed qubit mappings:
  - Q0: Traffic Spike
  - Q1: High Utilization
  - Q2: Queue Overflow
  - Q3: Packet Drop
  - Q4: SNMP Alert
- Expanded Qubit Mappings
  - Q5: Threshold Breach
  - Q6: Link Failure Alert

### Logical Fault Propagation Dependency

<img src="results/run1/logical-fault-dependency-graph.png" alt="Logical fault propagation dependency graph" width="50%" height="50%">

### Fixing SNMP Alert Logic (XOR → OR)

Initially, the `snmp_alert` qubit was driven by two consecutive CNOT (CX) gates from `queue_overflow` and `packet_drop`. This unintentionally implemented **XOR logic** instead of OR. As a result, when both causes were active (`1,1`), the target qubit flipped twice and returned to `0`, meaning SNMP alerts were never triggered in valid high-congestion scenarios. This led to invalid conditional inference, especially for cases involving `snmp_alert = 1`.

To correct this, I implemented a proper OR logic using the identity:

$$
a∨b=a⊕b⊕(a∧b)
$$

This was achieved by adding a Toffoli (CCX) gate after the two CX gates:

```python
qc_logical.cx(conditions["queue_overflow"], conditions["snmp_alert"])
qc_logical.cx(conditions["packet_drop"], conditions["snmp_alert"])
qc_logical.ccx(conditions["queue_overflow"], conditions["packet_drop"], conditions["snmp_alert"])
```

This ensures that `snmp_alert` is correctly set to `1` whenever either or both causes are active.

Although OR operations in reversible computing often use ancilla qubits for intermediate storage, no ancilla was required here because the computation is performed in-place directly on the target qubit. Since we do not need to preserve intermediate values or reuse partial results, this simplified construction is sufficient and efficient.

### Quantum Circuit Model

<img src="results/run1/quantum-circuit-model.png" alt="Quantum circuit model" width="50%" height="50%">

#### Statevector

$$
\frac{\sqrt{2}}{2} |00000\rangle+\frac{\sqrt{2}}{2} |11111\rangle
$$

The resulting statevector is trivial because it contains only **two deterministic configurations** with equal probability. This occurs due to the strictly sequential and deterministic propagation of effects in the circuit: a traffic spike either propagates through all dependent conditions (resulting in `11111`) or none are triggered (resulting in `00000`). As a result, there is no partial or independent variation among conditions, limiting the richness of probabilistic inference and reducing the model to a simple binary outcome rather than a diverse distribution of network states.

### Inferences for predefined diagnostic scenarios

<img src="results/run1/predefined-diagnostic-scenario-inferences.png" alt="Predefined diagnostic scenario inferences" width="50%" height="50%">

#### Interpretation of outcomes

1. **snmp_alert = 1, queue_overflow = 1**  
   The most likely root cause is **high utilization** (P = 1). Queue overflow is directly caused by high utilization, so observing both an SNMP alert and queue overflow implies that high utilization must be active.

2. **snmp_alert = 1, packet_drop = 1**  
   The most likely root cause is **high utilization** (P = 1). Packet drop occurs downstream of queue overflow, which depends on high utilization, so this evidence implies the full congestion chain is active.

3. **snmp_alert = 1, queue_overflow = 0**  
   **High utilization is unlikely** (P = 0). This scenario contradicts the model’s logic, since an SNMP alert without queue overflow is not possible in the valid propagated state.

4. **snmp_alert = 0, packet_drop = 1**  
   **High utilization is unlikely** (P = 0). Packet drop should also trigger an SNMP alert, so this combination is inconsistent with the circuit’s causal structure.

5. **snmp_alert = 1, queue_overflow = 1, packet_drop = 1**  
   The most likely root cause is **high utilization** (P = 1). This matches the full propagation chain where high utilization leads to queue overflow, packet drop, and SNMP alert.

### Quantum Vs Classical baseline comparison

<img src="results/run1/quantum-classical-inference-comparison.png" alt="Quantum Vs Classical inference comparison" width="50%" height="50%">

#### Classical Baseline: Assumptions and Limitations

The classical baseline model approximates conditional probabilities using a simplified Naive Bayes–like approach. It begins with an initial probability and updates it multiplicatively based on observed evidence using fixed likelihood factors.

The key assumption of this model is **conditional independence**, meaning each observed symptom (e.g., SNMP alert, queue overflow, packet drop) is treated as independent of the others given the query. In reality, these conditions are causally related, so this assumption does not hold.

As a result, the model has several limitations. It ignores the underlying causal structure of the network, cannot capture dependencies or propagation effects between conditions, and uses fixed heuristic weights instead of learned or exact probabilities. Consequently, the resulting probabilities are only rough approximations and may not accurately reflect the true relationships between causes and symptoms.

---

## Run 2: Testing all possible scenarios to check for high-utilization

The circuit construction has a total of $5$ qubits corresponding to $2^5$ i.e. 32 possible scenarios of observed symptoms. For the purpose of broader testing all these combinations are used to infer the probability of high-utilization in each case.

### All possible scenarios

<img src="results/run2/all-possible-scenarios.png" alt="All possible scenarios" width="50%" height="50%">

### Inference: Probability of high-utilization across all scenarios

<img src="results/run2/inference-all-scenarios.png" alt="Inference all scenarios" width="50%" height="50%">

#### Visualization Analysis

The probability plot shows that `P(high_utilization = 1)` is almost always `1.0` across nearly all scenarios, except for the initial case where it is `0.5`. This indicates that the quantum model behaves in a highly deterministic manner. Once any downstream symptom such as queue overflow or packet drop is observed, high utilization is inferred with certainty due to the strict causal relationships encoded in the circuit. Consequently, the model exhibits very limited variability, with probabilities quickly converging to extreme values (`0` or `1`).

---

## Overall Summary & Reflections

- **Reliability:** All quantum simulations (statevector) ran successfully without errors on my local setup.
- **Key Insight:** The statevector encodes the entire joint probability distribution over network conditions. Conditioning on observed symptoms (evidence) allows direct computation of conditional probabilities, turning symptoms into inferred causes via the logical gates.
- **Limitations Observed:** Small qubit count limits scalability. Assumptions in the logic gates (e.g., deterministic dependencies) constrain real-world interpretation.
- **What I Learned:** Modifying evidence clearly demonstrates fault propagation. This quantum-inspired method provides transparent, logic-based diagnostics.

---
