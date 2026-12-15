# Two-Qubit-Entanglement-Qiskit
# Two-Qubit Entanglement Experiment Using Qiskit

## 1. Aim

To prepare and analyse two-qubit product states, Bell states, and classical mixtures using Python and Qiskit. To perform measurements in ZZ and XX bases and understand quantum entanglement through measurement statistics.

## 2. Introduction

Quantum computing uses qubits to store and process quantum information. When two qubits are connected through quantum entanglement, their measurement outcomes show correlations that cannot be explained by independent single-qubit states.

This experiment demonstrates the difference between product states, entangled Bell states, and classical mixtures.

## 3. Software Requirements

- Python
- Jupyter Notebook
- Qiskit
- Qiskit Aer
- NumPy
- Matplotlib

## 4. Installation

Install the required libraries using:

```bash
pip install qiskit qiskit-aer matplotlib numpy pylatexenc
```

## 5. Quantum Circuits

### A. Product State

Apply the Hadamard gate to q0 only.

State:

|ψ⟩ = (|00⟩ + |01⟩) / √2

### B. Bell State

Apply the Hadamard gate to q0 followed by a CNOT gate.

State:

|Φ+⟩ = (|00⟩ + |11⟩) / √2

### C. Classical Mixture

Prepare two branches:

- Branch 1: |00⟩
- Branch 2: |11⟩

Pool the measurement results from both branches.

## 6. Measurement Bases

**ZZ Basis:**
Direct measurement of both qubits.

**XX Basis:**
Apply a Hadamard gate to both qubits before measurement.

## 7. Experimental Settings

- Simulator: Ideal Quantum Simulator
- Number of Qubits: 2
- Total Shots: 1024 per measurement setting
- Product State: H gate on q0
- Bell State: H gate followed by CNOT
- Classical Mixture: 512 shots per branch and basis

## 8. Expected Results

| State | ZZ Basis | XX Basis |
|---|---|---|
| Product State | 00 and 01 | 00 and 10 |
| Bell State | 00 and 11 | 00 and 11 |
| Classical Mixture | 00 and 11 | All four outcomes |

## 9. Observation

The Bell state and classical mixture produce similar ZZ measurement statistics. However, their XX measurement statistics are different.

The Bell state produces perfectly correlated outcomes in both measurement bases, while the classical mixture produces perfect correlations only in the ZZ basis.

## 10. Conclusion

The experiment successfully demonstrated the preparation and measurement of two-qubit product states, Bell states, and classical mixtures using Qiskit.

It showed that Bell states are entangled and cannot be expressed as a product of individual qubit states. Measurements in ZZ and XX bases helped identify the difference between quantum entanglement and classical correlations.

## 11. Repository Contents

- `README.md` – Experiment description and documentation.
- `Two_Qubit_Experiment.ipynb` – Python implementation, quantum circuits, statevectors, measurement histograms, and comparison results.

## 12. Technologies Used

Python | Qiskit | Qiskit Aer | NumPy | Matplotlib | Jupyter Notebook
