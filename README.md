# Quantum Computer Architecture and Systems

Coursework, homework, and a final project from a graduate course on quantum computer architecture and systems (CU Boulder, M.S. in Data Science, Fall 2026). Everything is in Jupyter notebooks and uses Python, mainly **Qiskit**, **Qiskit Aer**, and **D-Wave Ocean**.

The repo covers gate-based programming and ideal simulation, noise and device-derived noisy simulation, variational algorithms (VQA/QAOA), quantum annealing, and a final project on **quantum key distribution (BB84 and E91) under realistic hardware noise**.

---

## Highlights: Final Project, Noise-Aware QKD

📁 [`QKD Project/`](QKD%20Project/) · notebook: [`QKD_BB84_E91_Noise.ipynb`](QKD%20Project/QKD_BB84_E91_Noise.ipynb)

The project simulates two QKD protocols on a noisy simulator built from the calibration data of a real IBM device (`ibm_fez` via `FakeFez`). It measures how much hardware noise costs in secret key, and which parts of the quantum software stack win some of that key back.

- **BB84** (prepare-and-measure): sifting, QBER, and secret key fraction, without and with an intercept-resend eavesdropper.
- **E91** (entanglement-based): CHSH Bell test, key QBER, and key fraction, plus how they depend on the physical qubit pair.
- **Ablation**: the effect of qubit-pair selection, compiler optimization level, readout-error mitigation, and dynamical decoupling.
- **Drift study**: whether a calibration-based Estimated Success Probability (ESP) still picks good qubits after the device has drifted (simulated with log-normal error scaling and Spearman rank correlation).

**Key results**

| Finding | Result |
|---|---|
| Key fraction cutoff (f = 1) | Key fraction reaches 0 at about 11% QBER |
| Full intercept-resend attack | About 25% QBER, so no secret key is left |
| Eve on E91 | CHSH *S* drops from 2.83 (ideal) / 2.65 (noisy) to about 1.4 |
| E91 qubit pair choice | About 1% QBER on the best pair, 3% on the default pair, 13% on the worst working pair |
| Combined mitigation (E91) | QBER about 3.3% → 0.4%; key fraction about 0.58 → 0.92 |
| BB84 and the compiler | Optimization levels 2–3 pick lower-readout-error qubits, so QBER drops from about 1.3% to 0.3% |

The folder also contains the generated figures, the LaTeX technical report (with Overleaf bundles), and PDF exports of the notebook.

---

## Repository Structure

```
.
├── Gate Based Q-Programming and Ideal Simulation/
│   ├── 1_qiskit_circuit_basics.ipynb     # Building and drawing circuits
│   ├── 2_qiskit_ideal_simulation.ipynb   # Statevector, exact probabilities, shots, expectation values
│   └── 3_qiskit_RNG.ipynb                # Quantum random number generation
│
├── Noise and Noisy Simulation/
│   └── 1- Noise and Noisy Simulation.ipynb  # GHZ on ideal sim vs. IBM hardware; backend-derived noise models
│
├── VQA and QAOA/
│   ├── 1 - variational.ipynb             # Parametric circuits and parameter binding
│   ├── 2 - QAOA.ipynb                    # Step-by-step QAOA on a small Ising problem
│   └── 09 - QA.ipynb                     # Quantum annealing with D-Wave (embedding, sampling)
│
├── HW/
│   ├── Derks_HW_1.ipynb                  # HW1: IBM device comparison, GHZ scaling, fidelity and ESP
│   ├── IBM_Device_Comparison.ipynb       # Calibration data (T1, T2, readout, gate errors) for two devices
│   ├── GHZ_Scaling_*.ipynb               # GHZ fidelity (1 − TVD) vs. qubit count, ESP analysis
│   ├── Derks_HW_2.ipynb                  # HW2: depth–noise tradeoff in QAOA
│   ├── hw2_qaoa_depth_noise_tradeoff*.ipynb
│   ├── HW2/                              # Approximation ratio and depth/gate-count plots, run checkpoints
│   ├── Derks_HW_3.ipynb                  # HW3: quantum annealers, embedding, postprocessing
│   ├── hw3_artifacts/                    # Embedding and annealing results (pickles and JSON)
│   └── *.png, *.csv, Derks_HW3_report.*  # Figures, results tables, reports
│
├── QKD Project/                          # Final project (see above)
├── quantum_circuits.ipynb                # Scratch and early circuit experiments
└── Claude outputs/                       # Presentation decks, QEC paper study guides, starter code
```

---

## Topics Covered

| Area | What's explored |
|---|---|
| **Gate-based programming** | Circuit construction, ideal statevector and shot-based simulation, quantum RNG |
| **Noise and hardware** | IBM backend properties, coupling maps, T1/T2, readout and gate errors, `AerSimulator.from_backend()` noise models |
| **Fidelity at scale** | GHZ fidelity vs. *n* using total variation distance, Estimated Success Probability (ESP) |
| **QAOA** | Ising cost functions, COBYLA training, approximation ratio vs. layer depth on ideal vs. noisy simulators across 12 graph/weight instances (3-regular, Erdős–Rényi, Barabási–Albert, fully connected) |
| **Quantum annealing** | Minor embedding (`minorminer`), largest embeddable graphs per topology, simulated vs. quantum annealing |
| **Quantum cryptography** | BB84, E91, CHSH, QBER, secret key fraction, eavesdropping detection, noise-aware compilation |

---

## Getting Started

### Requirements

- Python 3.13 (the notebooks were developed on 3.13; 3.10+ should work)
- Jupyter

### Setup

```bash
git clone git@github.com:A-Derks/quantum-computing-and-architecture.git
cd quantum-computing-and-architecture

python3 -m venv .venv
source .venv/bin/activate

pip install qiskit qiskit-aer qiskit-ibm-runtime \
            dwave-ocean-sdk minorminer dimod \
            numpy scipy pandas matplotlib networkx z3-solver \
            jupyter
```

### Credentials (optional)

Most notebooks run entirely on local simulators, including fake backends such as `FakeFez`. A few need cloud accounts:

- **IBM Quantum**: needed for live device calibration data and hardware runs (`IBM_Device_Comparison.ipynb`, `Noise and Noisy Simulation`, HW1). Save your token once:
  ```python
  from qiskit_ibm_runtime import QiskitRuntimeService
  QiskitRuntimeService.save_account(channel="ibm_quantum_platform", token="YOUR_TOKEN", overwrite=True)
  ```
- **D-Wave Leap**: needed for QPU runs in `09 - QA.ipynb` and HW3. Configure it with `dwave config create`.

Never commit API tokens to the repo.

---

## Author

**Alysa Derks**, M.S. Data Science student at CU Boulder, and Scientific Programmer at the National Solar Observatory.
