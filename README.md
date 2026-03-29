# ⚛️ Qubit Playground — Quantum Circuit Simulator

> A browser-based quantum circuit simulator built from scratch using custom state-vector logic — no external quantum libraries.

## 🔗 Live Demo

👉 https://chandinishaik07.github.io/qubit-playground

---

## 📸 Preview

### 🔧 Circuit Builder (Design quantum circuits visually)

<img width="1919" height="1003" alt="image" src="https://github.com/user-attachments/assets/40eb9d6f-b68b-4ba7-842b-72fdbe9f46de" />

### 📊 Simulation Results (View probabilities and explanations)

<img width="1919" height="1074" alt="image" src="https://github.com/user-attachments/assets/f956aa4a-7f35-49b9-8598-b283de10e338" />



---

## 🚀 Features

* Build quantum circuits using H, X, Z, CNOT gates
* Interactive circuit builder with real-time visualization
* State vector simulation using linear algebra
* Measurement results displayed as probability distributions
* Preset circuits:

  * Bell State (Entanglement)
  * GHZ State
  * Full Superposition
  * Quantum Teleportation
* Beginner-friendly explanations for every simulation

---

## 🧠 Gates Implemented

| Gate | Name           | Function                |
| ---- | -------------- | ----------------------- |
| H    | Hadamard       | Creates superposition   |
| X    | Pauli-X        | Bit flip (quantum NOT)  |
| Z    | Pauli-Z        | Phase flip              |
| CNOT | Controlled-NOT | Creates entanglement    |
| M    | Measurement    | Collapses quantum state |

---

## ⚙️ Technical Details

* Uses **state vector representation** (2ⁿ amplitudes)
* Implements quantum gates via **matrix transformations**
* Simulates measurement using **probabilistic sampling**
* Supports up to **3 qubits**
* Built entirely with **vanilla JavaScript (no dependencies)**

---

## 📖 How It Works

1. User selects quantum gates and builds a circuit
2. Circuit is internally represented as a sequence of operations
3. A custom simulation engine applies gates step-by-step
4. Final quantum state is converted into probabilities
5. Measurement results are visualized as charts

---

## 💡 Concepts Demonstrated

* Quantum superposition
* Quantum entanglement (Bell & GHZ states)
* Wavefunction collapse
* Quantum parallelism
* State vector simulation

---

## 🛠️ Tech Stack

* HTML
* CSS
* JavaScript
* Canvas API (for circuit visualization)

Based on linear algebra principles similar to those used in quantum frameworks like Qiskit.

---

## ⚠️ Limitations

* Limited to **3 qubits**
* No noise modeling or decoherence
* Does not connect to real quantum hardware

---

## 👩‍💻 Author

**Chandini Shaik**

---
