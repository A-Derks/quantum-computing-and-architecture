# Study Guide — Papers 23–25: Scaling Beyond One Small Quantum Chip

All three papers ask the same question from different angles: **what do you do when the circuit you want to run is bigger (or noisier) than the quantum computer you have?** They give three different answers, and a good way to remember them is by *what gets traded for what*:

| | **Paper 23 — CutQC** | **Paper 24 — Constant-Rate Entanglement Distillation** | **Paper 25 — QuComm** |
|---|---|---|---|
| Venue | ASPLOS '21 | ISCA '25 | MICRO '23 |
| Core idea | **Cut** a big circuit into small subcircuits; stitch results back together **classically** | Make **high-fidelity logical Bell pairs** between nodes using far fewer noisy physical Bell pairs | **Compile** distributed programs so they need fewer inter-node Bell pairs in the first place |
| What gets traded | Quantum hardware size ← **exponential classical post-processing** (4^K) | Network bandwidth ← **local memory/computation** (buffer qubits, local logical gates) | Communication ← **compiler analysis** (fusion, routing, buffering) |
| Needs a quantum network? | **No** (subcircuits run independently) | **Yes** (that's the whole point) | **Yes** (distributed quantum computing, DQC) |
| Layer of the stack | Circuit/software + classical HPC | Network protocol / error correction | Compiler |
| Headline numbers | 100-qubit circuits on small devices; 60×–8600× faster than classical simulation; 21–47% lower χ² on real hardware | Overhead of ~5–7 vs. dozens–thousands at 1% network error; >10× better than prior schemes | 54.9% less inter-node communication than the state-of-the-art baseline (AutoComm) |

---

## Part 1 — CutQC: Using Small Quantum Computers for Large Circuit Evaluations (Paper 23)

### 1. The Problem

**1.1 NISQ devices are small *and* noisy.** Fidelity falls quickly as devices get bigger. The paper's motivating experiment runs Bernstein–Vazirani (BV) on IBM devices, using only *half* the device's qubits:

| Device | Result |
|---|---|
| 20-qubit Johannesburg | A 10-qubit BV circuit already has fidelity (correct-answer probability) **below 1%** |
| 53-qubit Rochester | Fails to produce any meaningful result for a 26-qubit BV circuit |

**1.2 Classical simulation is the only alternative, and it doesn't scale.** State-vector simulation of just ~45 qubits needs tens of hours on thousands of HPC nodes and hundreds of terabytes of memory.

**1.3 The idea.** Use *small, higher-fidelity* quantum computers as coprocessors. Cut a big circuit into subcircuits that each fit on the small device, run them independently, and reconstruct the original output with **classical post-processing**. The paper calls this a **hybrid** evaluation mode (Fig. 2c), as opposed to (a) purely classical simulation and (b) purely quantum execution.

> **Contributions to remember (the three headline claims):**
> 1. Run circuits **more than twice** the size of the quantum device (up to **100 qubits** demonstrated), far beyond classical simulation limits.
> 2. **Better fidelity**: average **21%–47% χ² improvement** vs. running directly on a large device.
> 3. **60× to 8600× runtime speedup** over classical simulation.

### 2. The Theory of Wire Cutting

**2.1 Where the math comes from.** Any 2×2 matrix can be written in the Pauli basis {I, X, Y, Z}:

$$A=\frac{\text{Tr}(AI)\,I+\text{Tr}(AX)\,X+\text{Tr}(AY)\,Y+\text{Tr}(AZ)\,Z}{2}$$

But that needs complex amplitudes, which a quantum computer can't give you. So the Paulis are further decomposed into **eigenstates**, giving Eq. (2):

$$A=\frac{A_1+A_2+A_3+A_4}{2},\quad
\begin{aligned}
A_1&=[\text{Tr}(AI)+\text{Tr}(AZ)]\,|0\rangle\langle0|\\
A_2&=[\text{Tr}(AI)-\text{Tr}(AZ)]\,|1\rangle\langle1|\\
A_3&=\text{Tr}(AX)\,[2|{+}\rangle\langle{+}|-|0\rangle\langle0|-|1\rangle\langle1|]\\
A_4&=\text{Tr}(AY)\,[2|{+i}\rangle\langle{+i}|-|0\rangle\langle0|-|1\rangle\langle1|]
\end{aligned}$$

Physically: each **trace** term = *measure* the upstream qubit in a Pauli basis; each **density matrix** = *initialize* the downstream qubit in an eigenstate.

> **Sanity check (A = identity):** Tr(AI)=2, the other traces are 0, so A₁=2|0⟩⟨0|, A₂=2|1⟩⟨1|, and (A₁+A₂)/2 = |0⟩⟨0|+|1⟩⟨1| = I. ✓

**2.2 What a single cut produces (Fig. 3).** Cutting the wire between vertices *u* (upstream) and *v* (downstream):

| | Upstream subcircuit (measure) | Downstream subcircuit (initialize) |
|---|---|---|
| Variants | **3**: measure in I/Z (same circuit), X, Y | **4**: |0⟩, |1⟩, |+⟩, |+i⟩ |
| Why 3 not 4 | Measuring in the **I** and **Z** bases is physically the same circuit | — |

The results are combined with **4 pairs of Kronecker (tensor) products, summed**, with a factor ½ per cut.

**2.3 Cutting is *timewise*.** CutQC makes vertical cuts on qubit wires (cutting along time), **not** cuts of 2-qubit gates themselves. This is a key contrast with classical gate-cutting simulators (Feynman-path methods), which need complex amplitudes and so can't run on NISQ hardware.

**2.4 The sign rule for shot attribution (Eq. 3).** The measured cut qubit isn't in the final output, so each shot of the upstream subcircuit gets multiplied by **±1**: if the measurement basis is **I** the factor is always +; otherwise it is + when the cut qubit reads 0 and − when it reads 1.

### 3. Worked Example: 5 Qubits on a 3-Qubit Device (Fig. 4)

Cut qubit q₂ between its first two cZ gates → **two 3-qubit subcircuits**. (Sub-circuit 1 has 3 qubits including the measured one; subcircuit 2 has 2 original qubits + 1 initialization qubit.)

To get the probability of the uncut output |01010⟩:

$$p(|01010\rangle)=\frac12\sum_{i=1}^{4} p_{1,i}\otimes p_{2,i}$$

Here the *p₁,ᵢ* come from the subcircuit-1 runs (e.g., *p₁,₃ = p(010|X) − p(011|X)*) and the *p₂,ᵢ* from subcircuit-2 runs (e.g., *p₂,₃ = 2p(|+⟩) − p(|0⟩) − p(|1⟩)*).

> **Cost bookkeeping:** K cuts → **4^K Kronecker products**: K=1 → 4, K=2 → 16, K=3 → 64, K=4 → 256. The paper's 4×6 Supremacy circuit on a 15-qubit device used 4 cuts → **4⁴ = 256** products.

**Caveat:** the theory says the reconstruction *exactly equals* the uncut circuit, but with too few shots the subcircuit probabilities haven't converged, and you can get a **negative reconstructed probability**. (Real runs used at most 8,192 shots per subcircuit and saw none.)

### 4. The Two Big Challenges

1. **Finding good cuts** — a combinatorial search space of **O(n!)**; a bad cut makes post-processing explode.
2. **Scaling the classical post-processing** — the full output has 2ⁿ probabilities, which quickly becomes impossible to even *store*.

### 5. CutQC's Pipeline (Fig. 5)

Input circuit → **MIP cut searcher** → small quantum device(s) run subcircuits → **reconstructor** (parallel C code) → full-circuit output. Built on Qiskit; works with any gate-based platform.

#### 5.1 MIP Cut Searcher (Gurobi)

**Model.** The circuit is a DAG. **Vertices** = multi-qubit gates (single-qubit gates are ignored for cutting because they don't change connectivity); **edges** = qubit wires. Choosing which edges to cut = **clustering the vertices** into subcircuits.

**Inputs from the user:** max qubits per subcircuit **D** (device size) and max number of subcircuits **n_C**.

**Variables:** y(v,c) = 1 if vertex v is in subcircuit c; x(e,c) = 1 if edge e is cut *by* subcircuit c.

**Qubit counting per subcircuit c:**

| Symbol | Meaning |
|---|---|
| α_c | Original input qubits in c (sum of vertex weights w_v ∈ {0,1,2}) |
| ρ_c | **Initialization** qubits induced by cuts (downstream side of a cut) |
| O_c | **Measurement** qubits induced by cuts (upstream side) |
| d_c = α_c + ρ_c | Total qubits needed → must satisfy **d_c ≤ D** (Eq. 9) |
| f_c = α_c + ρ_c − O_c | Qubits that contribute to the **final** output (Eq. 7) |

**Constraints:** every vertex in exactly one subcircuit (Eq. 8); the device-size constraint (Eq. 9); an edge is cut by subcircuit c iff c contains exactly one of its endpoints, an XOR encoded with 4 linear inequalities (Eqs. 10–11); and **symmetry breaking** (Eq. 12) because any solution has n_C! equivalent relabelings.

**Objective (Eq. 14): minimize the post-processing cost** — the number of floating-point multiplications:

$$L = 4^{K}\sum_{c=2}^{n_C}\prod_{i=1}^{c}2^{f_i},\qquad K=\tfrac12\sum_c\sum_e x_{e,c}$$

> **Worked example (Fig. 4 circuit):** two subcircuits, α₁=3, ρ₁=0, O₁=1 → **f₁ = 2**; α₂=2, ρ₂=1, O₂=0 → **f₂ = 3**. Note f₁+f₂ = 5 = n, as it must. With K=1: **L = 4¹ · 2^(2+3) = 4 × 32 = 128** multiplications.

Experiments allowed at most **5 subcircuits and 10 cuts**; the MIP solved in minutes.

#### 5.2 Classical Post-processing: Two Query Modes

**Full-definition (FD) query** reconstructs the probability of *every* output state (all 2ⁿ). Three optimizations make it efficient:

| Technique | Idea | Payoff |
|---|---|---|
| **Greedy subcircuit order** | Take Kronecker products smallest-subcircuit-first to keep intermediate "carryover" vectors small | Up to **50%** less overhead |
| **Early termination** | If any factor is all zeros, the whole Kronecker term is zero → skip it | Happens "surprisingly often" |
| **Parallel processing** | Each node reads its subcircuit data from disk; **no inter-node communication** | Near-perfect scaling (14× speedup on 16 nodes vs 1) |

FD was tested to **35 qubits** (where storing 2ⁿ probabilities is still feasible).

**Dynamic-definition (DD) query** — for circuits too big to store the full output. It merges states into **bins** and only fully resolves the interesting ones.

- **Active** qubits (their states are explored; # limited by memory), **merged** qubits (summed over), **zoomed** qubits (fixed to a chosen bin's value).
- Each recursion reconstructs only a 2^(#active)-entry vector, appends it to `probability_bins`, then **zooms in on the bin with the largest probability sum**.
- **Sparse outputs** (Grover, BV, QFT: a few "solution" states): DFS-like zooming finds the solution in **O(n)** recursions.
- **Dense outputs** (e.g., Google-style random "Supremacy" circuits, Porter–Thomas distributed): BFS-like zooming builds a "blurred" landscape that sharpens with more recursions. This is equivalent to *efficient sampling* of a huge circuit.

> **Worked example (Fig. 7):** a 4-qubit BV circuit on 3-qubit devices, with **1 active qubit per recursion** → **4 recursions**, each storing a vector of length **2¹ = 2** instead of 2⁴ = 16. Recursion 1 merges qubits 2–4 and shows probability 0 for |0000⟩…|0111⟩ and 1 for |1000⟩…|1111⟩. Recursion 2 fixes qubit 1 = |1⟩ and narrows to |1100⟩…|1111⟩. By recursion 4, the solution |1111⟩ has probability 1.
>
> At scale (Fig. 10), DD evaluated up to **100-qubit** circuits at a definition of **2³⁵ bins** per recursion.

### 6. Evaluation

**6.1 Setup.** Classical post-processing on up to 16 nodes (Xeon E5-2670 v3, 256 GB each). Subcircuits run via statevector simulation for runtime studies (quantum runtime assumed negligible: nanosecond gates, and subcircuits can run on many small devices in parallel). Fidelity studied on IBM's real 5-qubit **Bogota** vs. 20-qubit **Johannesburg**.

**6.2 Metric: χ² loss (Eq. 16)**

$$\chi^2=\sum_{i=0}^{2^n-1}\frac{(a_i-b_i)^2}{a_i+b_i}$$

where *a_i* = measured (or reconstructed) distribution and *b_i* = ground-truth distribution from ideal state-vector simulation. **Smaller is better.**

**6.3 Benchmarks (know what each is):**

| Benchmark | Notes |
|---|---|
| **Supremacy** | Google-style 2D random circuits; **dense** output; near-square shapes (e.g., 4×5); rectangles like 2×10 are much easier to cut |
| **AQFT** | Approximate quantum Fourier transform |
| **Grover** | Qiskit implementation; needs n−1 ancillas |
| **BV** | Bernstein–Vazirani (single hidden string) |
| **Adder** | Ripple-carry adder with 1 ancilla |
| **HWEA** | Hardware-efficient ansatz (variational) |

**6.4 Key results:**

| Finding | Detail |
|---|---|
| FD speedup | **60×–8600×** vs. classical simulation (10/15/20/25-qubit devices, 16 nodes) |
| Real hardware | CutQC on 5-qubit Bogota beats direct run on 20-qubit Johannesburg: **21%–47% average χ² reduction**, up to **~60%** in the best cases; experiments stop at 12 qubits because direct runs fail beyond that |
| The exception | **AQFT** shows a *negative* reduction: compiled AQFT is much deeper, so both modes are too noisy to compare meaningfully |
| Scaling | 4×6 Supremacy on a 15-qubit device: **4 cuts → 256 products**, ~0.5 s on 16 nodes, **260×** faster than classical simulation |
| DD vs. partial-state simulators | CutQC processes **2³⁵ bins** at up to 100 qubits; a prior Feynman-path method simulated only 2²⁰ states (<1% fidelity) for up to 56 qubits |

**Which circuits are harder to cut?** More densely connected ones — **Supremacy, Grover, AQFT** — need more post-processing. Larger circuits also need more, and in some cases the classical overhead can outweigh the benefit (runtime worse than classical simulation). Larger quantum devices help but with **diminishing returns** (e.g., 5×7 Supremacy cut into 2 subcircuits with 5 cuts on both 20- and 25-qubit devices gives similar runtime).

**6.5 Why CutQC *improves fidelity*, not just size.**
1. Subcircuits are **smaller and shallower** than the uncut circuit.
2. Noisy **quantum entanglement across subcircuits is replaced by noise-free classical post-processing**.
3. Quantum compilers are suboptimal on large circuits; the effect hurts the uncut run more.

> **Takeaway:** with CutQC, building *small but reliable* quantum computers becomes more valuable than simply adding qubits at the cost of fidelity.

---

## Part 2 — Constant-Rate Entanglement Distillation for Fast Quantum Interconnects (Paper 24)

### 7. The Problem: Interconnects Are the Bottleneck

**7.1 Setup.** Distributed quantum computing connects nodes (Alice, Bob) that each have a **Compute** area (local logical operations) and a **Network** area (buffer memory for entangled qubits) — Fig. 1. Remote computation consumes **logical Bell pairs** (a teleported CNOT uses one).

**7.2 The mismatch.**

| Quantity | Current state of the art | What fault-tolerant algorithms need |
|---|---|---|
| Interconnect Bell-pair fidelity | High 90s % | Logical error **~10⁻¹²** (the "Teraquop" regime) |
| Entangling rate | A few hundred pairs per second | Comparable to QEC clock rates (1 kHz–1 MHz) |

Standard schemes need a lot of physical Bell pairs per logical Bell pair: **~100** for 4-to-1 recursive distillation, and **hundreds to thousands** for lattice surgery. That would give logical entangling rates of just a few Hz.

**7.3 Definitions to know:**
- **Communication overhead** = N/K = number of noisy *physical* Bell pairs used per *logical* Bell pair output. **Communication rate** R = K/N.
- **Goal:** overhead that is **constant** — independent of the target fidelity.

### 8. Background Ingredients

**8.1 Entanglement distillation = error detection/correction.** Alice and Bob share n noisy Bell pairs. To distill with an [[n,k,d]] code:
1. Alice measures the stabilizers, getting outcomes **a**, and computes a recovery **R**.
2. Bob measures the same stabilizers, getting **b**.
3. They exchange a, R, b.
4. If **σ = a + b ≠ 0 → FAIL** (error detected); else apply R⊗R and the unencoding map D⊗D, outputting **k** better Bell pairs.

> **Key intuition:** because the Bell pairs are entangled, projecting Alice's side onto a stabilizer eigenspace automatically does the same on Bob's side, so both would get the *same* result without errors. **The difference between Alice's and Bob's measurements detects errors.**

**8.2 QED vs. QEC distillation.**

| | QED (error detection) — *this paper's choice* | QEC (error correction) |
|---|---|---|
| Output | **Probabilistic** (can FAIL, then discard) | Deterministic (always outputs) |
| Communication | **Two-way** (2-EPP) | One-way |
| Suppression | Better (post-selection); works with **distance d = 2** → higher code rates | Slower, needs a decoder |
| Cost | Retries (post-selection overhead must be managed) | Decoding difficulty for random codes |

The authors argue that between nodes in a datacenter, classical communication time is negligible, so two-way communication's slower retry rate doesn't hurt.

**8.3 Concatenated distillation.** Chain several rounds, each round using qubits from *independent* lower-level attempts (to avoid correlated errors; Fig. 3). The error suppression **compounds**: two levels of *quadratic* suppression give *quartic* suppression, and overheads multiply across levels.

**8.4 Protecting local operations: surface-code state injection.** Each physical Bell pair half is injected into a **surface-code logical qubit** at each node, so local operations are effectively noise-free (error ≪ target). They use the "Middle of Rotated surface code" (MR) injection of Ref. [39].

> **Worked example (Eq. 2 and Eq. 3).** The distillation *input* error is
> p_distill,in = (6/5)p₂ + (4/3)p₁ + p_Bell. With local gate error p₁ = p₂ = 0.1%:
> (6/5)(0.001) + (4/3)(0.001) = 0.0012 + 0.00133 ≈ **0.25%** added. So a **0.1%** network error becomes **~0.35%** input error, and **1%** becomes **~1.25%** (matches Table 1). When the network error is much larger than local errors, injection adds negligible noise.
> A single injection is rejected ~**8%** of the time at 0.1% gate error, and both halves must succeed: 1 − (1 − 0.08)² = **15.36%** rejection per Bell pair.

### 9. The Construction: How They Get Constant Rate

**9.1 The key insight (borrowed from constant-overhead fault-tolerance via concatenation).** At higher distillation levels, the input error is already tiny, so you can safely use **larger, higher-rate** error-detecting codes, with **rate → 1**. The failure rate scales *linearly* with input error, so it also becomes negligible. Result: later (more stringent) levels add almost no overhead.

**9.2 The quantum parity code.** For even n, the stabilizers are **X^⊗n and Z^⊗n**, giving a code with parameters **[[n, n−2, 2]]** — it detects any single Pauli error, with rate (n−2)/n → 1.

**9.3 The quadratic parity code sequence.** Level i uses the parity code with **n_i = (2i)²**:

| Level i | n_i = (2i)² | Code | Rate (n−2)/n | Overhead factor n/(n−2) |
|---|---|---|---|---|
| 1 | 4 | [[4,2,2]] | 0.50 | 2.00 |
| 2 | 16 | [[16,14,2]] | 0.875 | 1.14 |
| 3 | 36 | [[36,34,2]] | 0.944 | 1.06 |
| 4 | 64 | [[64,62,2]] | 0.969 | 1.03 |

The overhead from encoding rate is the infinite product ∏ (2i)²/((2i)²−2) — it **converges** (to about 2.8). Combined with the retry/failure overhead, the total is about **2.9** for p ≤ 1/2000.

**9.4 Theorem 3.1 (the three guarantees).** For physical Bell-pair noise p < 1/2, there is a protocol family indexed by level ℓ such that:

1. **Output error shrinks doubly exponentially in ℓ** — p_ℓ ≤ (1/34)(544/2000)^(2^ℓ). Therefore **ℓ = O(log log 1/ε)** levels reach target error ε.
2. **Constant rate:** E[K/N] = **Ω(1)** (expected ratio of output to input Bell pairs is a constant).
3. **Memory:** O((log log 1/ε)^(α log log 1/ε)) — quasi-polylogarithmic in 1/ε.

**Why it works (proof sketch):**
- A distance-2 code detects any single error, so the output error is quadratic in the input error: **p_out ≤ (n·p_in/(1−p_in))²** (Eq. 6).
- Failure probability per level is linear: **p_fail = O(n·p_in)**, so the cumulative success probability ∏(1 − n_i p_i) tends to a **constant**.
- Combine: constant rate + constant success = **constant overhead**.
- To handle noise all the way up to **1/2**, prepend a constant number of rounds of the classic BDSW-2EPP scheme.

> **Worked example (Eq. 6 bound).** Suppose a level uses n = 16 and the input error is p = 10⁻⁴. Then p_out ≤ (16 × 10⁻⁴ / 0.9999)² ≈ **2.6 × 10⁻⁶**. Feed that into the next code (n = 36): p_out ≤ (36 × 2.6 × 10⁻⁶)² ≈ **8.8 × 10⁻⁹**, and so on. The error drops *doubly exponentially* — this is why only O(log log 1/ε) levels are needed. (Note the bound only helps once n·p ≪ 1; that's why early rounds use small codes.)

### 10. Optimizing the Sequence (Numerical Search)

**10.1 Per-level model.** For an [[n_i, k_i, d_i]] code with input error p_{i−1}:
- Output error ≤ [1 − Σ_{j<d} C(n,j)p^j(1−p)^(n−j)] / (1−p)^n (Bayes' rule, conditioned on no FAIL).
- Expected overhead ≤ **1/(1−p₀) · ∏ (n_j/k_j) · 1/(1−p_{j−1})^{n_j}** (injection rejection × per-level encoding rate × per-level retries).
- **Buffer memory (Eq. 10):** M_i = Σ_{j=0}^{i−1} (n_{j+1} − 1)·K_j, where K_j is the number of Bell pairs output after j levels.

**10.2 Search space.** About **500 codes**: quantum parity codes [[n,n−2,2]] (n ≤ 40), quantum Hamming codes [[2^r, 2^r−r−2, 3]] (r ≤ 6), best-known codes from code tables (n ≤ 30), and **classical repetition codes** [n,1,n] (n ≤ 12) in the X, Y, and Z bases. Depth-first search with pruning, subject to a **maximum buffer size M_max**, target error p_target = 10⁻¹², and at most **ℓ_max = 7** levels. Rule: *classical codes may not be used after quantum codes.*

**10.3 Pattern the search discovers:** start with **small classical repetition codes** (to bring the error down), then switch to **high-rate quantum codes**. With bigger buffers you can start with a high-rate quantum code directly. At *low* input error (0.1%), early rounds already use high-rate high-distance codes; at *high* input error (10%), early rounds use small classical codes.

### 11. Results

**11.1 Ideal local operations (Sec. 4.2, input error 1%, target 10⁻¹²).**
- Buffer of **~50 logical qubits → as few as 4** physical Bell pairs per logical Bell pair.
- Buffer of **~30 → ~6.2**.
- Fig. 5: the quadratic parity sequence's overhead curve goes *vertical* (constant) as target fidelity improves, while BDSW-2EPP's keeps growing (logarithmically).

**11.2 With local gate errors (Table 1: p_gate = 0.1%, target 10⁻¹²).** Physical Bell pairs per logical Bell pair:

| Network error | 0.1% | 1% | 5% | 10% | 15% |
|---|---|---|---|---|---|
| Distillation input error | 0.35% | 1.25% | 5.2% | 10.2% | 15.2% |
| BDSW-2EPP | 75.8 | 78.9 | 348.8 | 411.6 | 2000.6 |
| BDSW-2EPP + Y basis (YEPP) | 38.2 | 39.1 | 175.0 | 205.0 | 491.5 |
| **Ours, buffer = 10** | 8.98 | 22.4 | 55.5 | 102.8 | 189.0 |
| **Ours, buffer = 30** | 5.55 | 7.32 | 16.5 | 39.0 | 74.4 |
| **Ours, buffer = 50** | 3.90 | 7.32 | 16.5 | ≤30.7 | ≤67.3 |
| **Ours, buffer = 100** | 2.95 | 5.20 | ≤12.99 | ≤27.2 | ≤67.3 |
| Lattice surgery | 1,089 | 1,369 | 5,329 | 22,201 | 142,129 |

(≤ means an upper bound from a specific sequence found.)

> **Derived comparisons (check these yourself):**
> - At **1%** network error, buffer 30 vs. BDSW-2EPP: 78.9 / 7.32 ≈ **10.8×** better; vs. lattice surgery: 1,369 / 7.32 ≈ **187×** better.
> - At **5%**, buffer 100 vs. the stronger YEPP baseline: 175.0 / 12.99 ≈ **13.5×** — this is the "**13.5× lower overhead**" quoted in the intro.
> - At 5%, buffer 30 vs. plain BDSW-2EPP: 348.8 / 16.5 ≈ **21×**.

**11.3 Trade-offs.**
- **Buffer size ↔ overhead:** a continuous trade-off — more buffer = lower overhead, but even small buffers (~30) already give ~an order of magnitude gain.
- **Target error:** relaxing the target from 10⁻¹² to 10⁻⁶ or 10⁻⁹ changes the needed buffer by typically **within a factor of 2** — because the later levels are nearly free (the constant-overhead property).
- **Input error:** overhead grows with input error, but not dramatically.

### 12. Time and the "Is the Network a Bottleneck?" Test

**12.1 Time per distillation stage.** Using an in-place unencoding circuit (Cleve–Gottesman), one stage takes **3n − 2 − k** two-qubit-gate layers, so T_distill ≤ (3n−2−k)·T_gate. (With space–time trade-offs this can be improved to ~3·T_gate at the cost of more space.) Stages are **pipelined**: level i starts as soon as enough output qubits arrive from level i−1.

> **Worked examples:** [[4,2,2]] → 3(4) − 2 − 2 = **8** layers. [[30,16,5]] → 90 − 2 − 16 = **72** layers.

**12.2 The bottleneck condition (Eq. 13).** Let t_e = time to make one physical Bell pair, α = physical pairs per logical Bell pair (overhead), t_intra = time of one local logical layer, and β = average number of inter-core logical entangling operations per core per local layer. The network is the bottleneck when

$$\beta\,t_e\,\alpha \;\ge\; t_{\text{intra}}$$

- β depends on the algorithm: a **ripple-carry adder needs only linear connectivity** (β_RCA ≈ 1, since one CCZ state is teleported every 3 layers; Gidney adder cut needs ~2 Bell pairs); a **random circuit** needs far more (β_RQC = O(s_c), s_c = logical qubits per core; the example cut needed 9 Bell pairs).

**12.3 Real-hardware examples:**

| Platform | Numbers | Without this paper | With this paper |
|---|---|---|---|
| **Superconducting** | QEC cycle ~1 µs; lattice surgery 10–30 µs; microwave-to-optical Bell pairs ~1 MHz at 15–20% infidelity | Overhead ~500 → one logical Bell pair per **~500 µs** | Buffer of 30 → **~60 µs** (about 8× faster) |
| **Neutral atom** | QEC cycle ~1 ms; best Bell pair every 5 ms at 94% fidelity | Overhead ~**150** | Overhead ~**15** |

> **Takeaway:** the cost of high-quality remote entanglement is a *multiplier* on communication time, so cutting overhead by 10× directly speeds up distributed logical gates ~10×.

**12.4 Related-work contrasts.**
- **Lattice surgery between nodes:** O(d²) physical Bell pairs along the patch boundary; thousands per logical pair.
- **Random-stabilizer-code QEC distillation:** requires decoding random codes, which is related to post-quantum cryptography hardness assumptions.
- Earlier multi-node architecture work (e.g., ARQUIN) used BDSW-2EPP, which has much larger overhead in deep-FT regimes.
- Future directions: lower distances in early stages, qLDPC codes, biased/erasure noise, multipartite entanglement.

---

## Part 3 — QuComm: Optimizing Collective Communication for Distributed Quantum Computing (Paper 25)

### 13. Setting: Distributed Quantum Computing (DQC)

**13.1 Architecture (Fig. 1).** Many independently built **compute nodes** linked by optical fiber. Each node has **data qubits** (hold program information) and **communication qubits** (create remote EPR entanglement via photons). Nodes form a network of any topology; non-adjacent nodes relay through intermediates.

**13.2 Why minimize communication.** Every inter-node operation consumes **one remote EPR pair**, which is far more error-prone and slower than local gates. Hardware improvements, QEC, and purification (like Paper 24!) all help, but **reducing the amount of communication in the compiler helps regardless** — it composes with all of them.

**13.3 Two communication protocols (Fig. 3).** Each invocation moves/shares **one qubit** and consumes **one EPR pair**.

| | **Cat-Comm** | **TP-Comm** |
|---|---|---|
| Mechanism | Cat-entangler / cat-disentangler: **shares** the qubit's state with the other node, runs a controlled-unitary block, then undoes the sharing | Quantum **teleportation**: **moves** the qubit to the other node |
| Best for | **Read-only** use (qubit is only a *control*) | **Read and write** (qubit is a control in one gate and target in another) |
| Layout | **Unchanged** | **Changes** the qubit layout |

Terminology used throughout: "*sharing* a qubit" = Cat-Comm; "*moving/teleporting* a qubit" = TP-Comm. An inter-node **SWAP** costs **2 TP-Comm or 3 Cat-Comm**.

### 14. The Key Observation: Collective Communication

**14.1 Definition.** A **collective communication block** is a group of inter-node gates whose **inter-node qubit interaction graph is connected** and spans multiple nodes. (Draw an edge between two qubits if they share an inter-node gate.) More general than broadcast/reduce.

**14.2 It's everywhere.** From a standard benchmark suite (up to 143 qubits):
- On average **77.6%**, **20.2%**, **10.6%** of gates involve **more than 3, 6, 9 qubits**, respectively.
- After OEE partitioning on 4 nodes, **28.4%** of multi-qubit gates need communication among **more than 3 nodes**; on 8 nodes this rises to **49.8%**.

**14.3 The motivating example (Fig. 1b): a decomposed CCZ across 3 nodes.**
- Prior compilers (e.g., AutoComm, which only handles *burst* communication: one qubit ↔ one node) use **5** inter-node communications (one per inter-node CX).
- Treating it collectively — move q₁ and q₂ to q₃'s node and do everything locally — takes **2**.
- On a **nearest-neighbor** network (Fig. 5), choosing *which* node to aggregate on matters: one choice costs 2 + 1 = **3** invocations (one extra for routing), the other costs just **2** (zero routing overhead).

**14.4 Three challenges → three stages.**

| Challenge | QuComm stage |
|---|---|
| Collective communication is **hidden** in scattered inter-node CXs | **L1: Communication fusion** |
| It's unclear how to **route** a collective block on an arbitrary network topology | **L2: Communication routing** |
| Nodes may lack the **communication qubits** to hold several EPR pairs at once | **L3: Communication buffer design** |

### 15. Stage L1 — Communication Fusion (Algorithm 1)

A greedy algorithm that builds collective blocks. For the current block b₀:

1. **Aggregation:** find nonlocal gates that overlap qubits with b₀ and move them next to it using **circuit rewriting** (commutation rules) to form a candidate block b₁.
2. **Fusion:** merge b₁ into b₀ **only if** cost(b₀ + b₁) < cost(b₀) + cost(b₁) — i.e., the combined block needs strictly less communication than doing them separately.
3. **Terminating fusion:** absorb adjacent *local* gates if they don't raise the cost.

It only needs one piece of node info: the **EPR capacity** E(n) = max number of EPR pairs (equivalently, external qubits) a node can hold at once. An ideal node with unlimited communication qubits has E = ∞.

**Cost estimate (Eq. 1):**

$$\text{cost}=\min_{n_a}\Big\{\max\big(2\,(C(b_0{+}b_1{-}n_a)-E(n_a)),\,0\big)+\min\big(E(n_a),\,C(b_0{+}b_1{-}n_a)\big)\Big\}$$

where C(b − n_a) = number of qubits in the block that are **not** already in node n_a.

- The second term is the number of qubits you can bring in directly (one invocation each, up to capacity).
- The first term charges **2 per extra qubit** beyond capacity (an inter-node SWAP via two TP-Comms).

> **Worked example (my numbers, from Eq. 1).** Suppose 5 qubits from other nodes must gather at node n_a.
> - If E(n_a) = **5**: cost = max(2(5−5), 0) + min(5, 5) = 0 + 5 = **5**.
> - If E(n_a) = **3**: cost = max(2(5−3), 0) + min(3, 5) = 4 + 3 = **7**.
> Smaller capacity → higher cost, which is exactly why L3 (the buffer) matters.

The paper's Fig. 6 example: gates between nodes A–B, B–C and C–D fuse into one block (fusion saves communications, per Eq. 1), and a local gate in that block is absorbed at no extra cost; but the two A–E gates would give no reduction, so they form a separate block 2.

### 16. Stage L2 — Communication Routing

Match the collective's data-transfer paths to the network topology. Path length L(path) = sum of link weights (1 for uniform hardware, or based on distilled/raw EPR fidelity).

**Three optimizations for a single block:**

1. **Choose the aggregation node using topology + EPR capacity.** On a fully connected network it doesn't matter; on a nearest-neighbor network it does (Fig. 7: aggregating at node B needs **7** transfers total; at node C needs **6**). Use **Cat-Comm for read-only** qubits and **TP-Comm for writable** ones.
2. **Early execution along the path.** Pick among equal-length shortest paths the one that passes through nodes where gates can execute on the way; if the qubit is not needed later, **stop transferring** (Fig. 8 saves one invocation).
3. **Parity-path optimization for multi-controlled gates.** An n-qubit generalized Toffoli computes the **parity of the n−1 controls** (decomposed in groups, e.g., CCCCX q₀…q₄ = CCX(q₀,q₁→q₅); CCX(q₂,q₃→q₆); CCX(q₅,q₆→q₄); then uncompute). Two tricks: **merge parity data** from different nodes that pass through a common intermediate node, and **share one parity across multiple multi-controlled gates** instead of recomputing/resending it. In Fig. 9 this cuts 5 transfers to 3.

**Routing transition between blocks.** After block 1, a qubit may exist coherently in **two nodes** (a Cat-Comm copy). The next block can **reuse** that read-only copy from the nearer node (Fig. 10: share q_a1 from node B instead of A — saving one communication). Also, inspect future blocks to release nodes that are "occupied" by external qubits.

### 17. Stage L3 — Communication Buffer Design

**17.1 The problem.** A node with 1 communication qubit can hold only one EPR pair at a time, so it can't gather q₁ and q₂ simultaneously.

**17.2 The communication buffer (first formalization in DQC compilers).** Use idle **data qubits** (via local SWAPs) to **store extra remote EPR pairs** generated by the communication qubit. The buffer approximates a node with unlimited communication qubits.

**17.3 Tension.** Too big a buffer → fewer data qubits per node → **more nodes** → *more* communication. Too small → little benefit. So the buffer is **program-adaptive**.

**17.4 Configuration algorithm (per node, starting from the node with the most inter-node gates):**

1. Find the data qubit q₀ in node n_i whose move to another node n_j (with idle data qubits) causes the **least increase I(q₀)** in inter-node communication.
2. Use Eq. (1) to compute the **reduction R(n_i)** in communication from adding one more buffer qubit to n_i.
3. If **I(q₀) ≤ R(n_i)**, move q₀ out and grow the buffer by one; repeat until no improvement.

The buffer only grows **if and only if** total communication goes down. (Example in Table 1: with EPR capacity 3, moving q_c4 away is beneficial, but also moving q_c3 would not be — so it stops: "10 ≤ 9" fails.)

### 18. Evaluation

**18.1 Setup.**
- **8 compute nodes**, **40 logical data qubits per node**, **mesh-grid** network; each node has **1, 3, or 5** logical communication qubits.
- Benchmarks (fault-tolerant, Clifford+T): **XOR, RCA** (ripple-carry adder), **XORR** (XOR specially decomposed for DQC), **QFT**, **Grover**, each at 100/200/300 logical qubits.
- Baseline: **AutoComm** (burst communication, ≤2 invocations per burst). Both use the **OEE** partitioner, to isolate the effect of the compiler.
- Metric: **number of inter-node communication invocations** (= logical EPR pairs consumed).

**18.2 Headline.** QuComm cuts inter-node communication by **54.9% on average**; per configuration **60.8% / 52.6% / 51.3%** for **1 / 3 / 5** communication qubits per node.

**18.3 Example rows from Table 2 (# logical comm, QuComm full, for 1 / 3 / 5 comm qubits):**

| Program | Remote CX before | QuComm result (1 / 3 / 5) |
|---|---|---|
| XOR-200 | 48 | 28 / 14 / 10 |
| QFT-300 | 78,400 | 1,001 / 780 / 780 |
| Grover-200 | 96,000 | 56,000 / 28,000 / 20,000 |

**18.4 Which stage helps which program? (Strongly vs. loosely correlated)**

| | **Strongly correlated** (XOR, Grover): collective blocks look like *complete graphs* | **Loosely correlated** (RCA, QFT): few edges per vertex |
|---|---|---|
| **L1 (fusion)** | Big win: **48.3%** average reduction vs. baseline; **59.8% higher** than for loose programs | Little: blocks look just like AutoComm's burst communication |
| **L2 (routing)** | Small (**3.5%**) | Large (**43.4%**; **28.9%** vs. the baseline) |
| Specific L2 wins | Node selection: **8.3%** on 100-qubit XOR/Grover | RCA: **50%** (avoids repeated back-and-forth TP-Comm); QFT-300: **61.0%** (reuses existing read-only copies of the control line); XORR: **34.2%** (early execution) |

**18.5 L3 (buffer).** Adds **21.5%** reduction over L1+L2 on average (and 54.9% over AutoComm). Its value grows as communication qubits shrink: extra **1.6% / 3.3% / 50.6%** for **5 / 3 / 1** comm qubits per node. Buffers stay tiny — **<2% of data qubits** (<2 qubits per node on average), and grow with program size; strongly correlated programs need larger buffers.

**18.6 Additional studies.**
- **Heterogeneous** node sizes (20, 20, 30, 30, 50, 50, 60, 60) and various topologies: still large reductions. **The sparser the network, the larger the benefit:** mesh-grid (average node-to-node distance 2.0) > star (1.86) > fully connected (1.0).
- **NISQ setting** (physical qubits, CX+U3): for 300-qubit QAOA, QuComm tolerates an average **174.1% higher** inter-node error rate for the same overall communication fidelity. On the IBM heavy-hex layout, local SWAP overhead changes by **<0.05%**.
- **vs. other DQC compilers** (GP-CAT: only Cat-Comm; GP-SWAP: swap qubits so remote CX becomes local): QuComm uses on average **4.88×** less communication.
- **Sensitivity:** for QFT, communication grows quadratically with # nodes, so QuComm's relative benefit *shrinks* as nodes increase; benefit is stable as data qubits/node increases.
- **Complexity:** L1 = **O(M)**, L2 = **O(MN + E log N)**, L3 = **O(NKM)** worst case (M gates, N nodes, E links, K data qubits/node).

**18.7 Related-work contrast (relevant to Paper 23).** Compilers that execute distributed programs **without** inter-node communication by *cutting* circuits (like CutQC) "require unscalable classical post-processing"; QuComm instead uses real inter-node communication and doesn't need classical post-processing.

---

## Part 4 — Putting the Three Papers Together

| Question | CutQC (23) | Entanglement distillation (24) | QuComm (25) |
|---|---|---|---|
| What's the scarce resource? | Qubits and fidelity on one device | **High-quality** Bell pairs between nodes | **Number** of Bell pairs |
| What does it trade for it? | Classical compute: **4^K** products (exponential in cuts) | Buffer memory & local logical gates | Compile-time analysis (linear to near-linear complexity) |
| Quantum communication? | **None** between subcircuits | Required | Required |
| Exact or approximate? | **Exact** (up to shot noise) | Probabilistic (retry on FAIL) | Heuristic (greedy, cost estimate Eq. 1) |
| Key knob | Cut locations (MIP) | Code sequence + buffer size (search) | Aggregation node, path, buffer size |
| Where does it hurt? | Dense circuits; many cuts; exponential growth | High input error; small buffers | QFT-like programs on many nodes |

**How they connect.**
- **Both distillation and QuComm attack the same bottleneck from opposite ends.** Paper 25 explicitly says its compiler optimizations are *compatible with* EPR purification or QEC. Distillation (Paper 24) lowers the *cost per Bell pair* (e.g., 500 µs → 60 µs per logical Bell pair); QuComm lowers the *number of Bell pairs needed*. The costs multiply, so the two savings compound.
- **CutQC is the "no network" alternative.** Instead of paying for communication, it pays in exponential classical post-processing (4^K). QuComm's authors draw exactly this contrast.
- **Same theme as earlier papers.** The "distill, then consume" pattern in Paper 24 mirrors magic-state distillation (Papers 18–19): noisy resource → protocol with detection → higher-quality resource, with concatenation giving doubly exponential error suppression. And Paper 24 uses the surface code, lattice surgery, and code parameters [[n,k,d]] from earlier lectures; its distance-2 codes like [[4,2,2]] are error-*detecting* codes, so the protocol discards on a nonzero syndrome rather than decoding.
- **Compare "optimize the cost model" papers.** QuComm's Eq. (1) is an analytical cost estimate used to drive greedy decisions (like Canopus's cost function in Paper 21).

---

## Likely Quiz Traps (Things That Sound Similar)

1. **Cat-Comm vs. TP-Comm:** Cat = *share*, read-only, layout unchanged. TP = *move* (teleport), read+write, layout changes.
2. **3 upstream vs. 4 downstream variants** in a CutQC cut — because I and Z measurements are the *same* circuit.
3. **FD vs. DD:** FD reconstructs all 2ⁿ probabilities (≤ 35 qubits tested); DD merges bins and zooms in (up to 100 qubits).
4. **Sparse vs. dense output** in DD: sparse → DFS-like search for solution states in O(n) recursions; dense → BFS-like "blurred" landscape.
5. **Communication overhead is N/K** (physical per logical Bell pair) — *lower is better*; the *rate* is K/N.
6. **QED vs. QEC distillation:** the paper uses **QED** (probabilistic, two-way, distance 2).
7. **Parity code [[n, n−2, 2]]**: stabilizers X^⊗n and Z^⊗n; sequence n = (2i)².
8. **Constant overhead means independent of target fidelity**, not zero overhead, and not independent of the *input* error.
9. **AutoComm handles burst (qubit↔node) communication; QuComm adds collective (multi-node) communication.**
10. **"More communication qubits" ≠ better always:** L3's buffer only grows when total communication decreases.
11. **AQFT is the one CutQC benchmark with a negative χ² reduction** (too deep to compare).
12. **Lattice surgery ≈ thousands of Bell pairs per logical pair; BDSW-2EPP ≈ dozens to hundreds; this paper ≈ 5–7 at 1% network error (buffer 30–100).**

---

## Quick-Fire Glossary

| Term | Meaning |
|---|---|
| **NISQ** | Noisy intermediate-scale quantum device |
| **Circuit cutting** | Splitting a circuit by cutting qubit wires so subcircuits run independently; results recombined classically |
| **Upstream / downstream (of a cut)** | The side of the cut that is *measured* / the side that is *initialized* |
| **Kronecker product** | Tensor product of subcircuit probability vectors; 4^K of them for K cuts |
| **MIP** | Mixed-integer programming (Gurobi) used to find the cuts that minimize post-processing |
| **Full definition (FD) query** | Reconstruct every one of the 2ⁿ output probabilities |
| **Dynamic definition (DD) query** | Recursive binning/zooming that reconstructs only a chosen subset of the output distribution |
| **Active / merged / zoomed qubits** | DD roles: explored this round / summed over / fixed to a chosen bin value |
| **χ² loss** | Σ (aᵢ−bᵢ)²/(aᵢ+bᵢ) distance from the ideal distribution; smaller = better |
| **Bell pair / EPR pair** | Maximally entangled two-qubit state shared between two nodes |
| **Entanglement distillation** | Turning many noisy Bell pairs into fewer high-fidelity ones |
| **Communication overhead** | Physical Bell pairs consumed per logical Bell pair (N/K) |
| **QED distillation** | Distillation using an error-*detecting* code: discard on a nonzero syndrome |
| **BDSW-2EPP** | Classic two-way distillation baseline using [2,1,2] repetition codes alternating X and Z |
| **Quantum parity code** | [[n, n−2, 2]] code with stabilizers X^⊗n and Z^⊗n |
| **Quadratic parity code sequence** | Parity codes with n = (2i)² at level i |
| **Teraquop regime** | Logical error ~10⁻¹² |
| **State injection** | Encoding a physical qubit (here, a Bell-pair half) into a surface-code logical qubit |
| **Buffer memory (M)** | Cumulative network-area memory used by distillation |
| **DQC** | Distributed quantum computing: many nodes linked by remote entanglement |
| **Communication qubit / data qubit** | Qubit that makes remote EPR pairs / qubit that stores program information |
| **Cat-Comm / TP-Comm** | EPR-based protocols: *share* a qubit (read-only) / *teleport* a qubit (read+write) |
| **Collective communication block** | Set of inter-node gates whose interaction graph is connected across multiple nodes |
| **Burst communication** | Qubit-to-node group of remote gates (the AutoComm pattern) |
| **EPR capacity** | Max EPR pairs (external qubits) a node can hold at once |
| **Communication buffer** | Data qubits used to store extra remote EPR pairs so collective blocks are executable |
| **OEE** | Qubit-to-node circuit partitioning algorithm (minimizes inter-node gates) used for both QuComm and the baseline |
| **Strongly / loosely correlated program** | Collective-block interaction graph near-complete (XOR, Grover) / sparse (RCA, QFT) |

---

## Self-Test Questions

**CutQC (Paper 23)**
1. Why is it a problem to run a 10-qubit BV circuit on a 20-qubit NISQ device, and what two limitations of NISQ hardware does CutQC work around?
2. Explain why cutting one wire gives **3** upstream and **4** downstream subcircuits, and write the combination formula for K = 1.
3. If a circuit is cut K times, how many Kronecker products are needed? Compute it for K = 4 and for K = 10.
4. In the MIP cut searcher, define α_c, ρ_c, O_c, d_c and f_c. Use the 5-qubit example (two subcircuits) to compute f₁, f₂ and the objective L for K = 1.
5. What does the objective function of the MIP model actually measure, and why is the symmetry-breaking constraint needed?
6. Compare FD query and DD query. What does DD do in each recursion, and how many recursions does a sparse n-qubit output need?
7. In the 4-qubit BV example with 1 active qubit per recursion, how many recursions are needed and how long is the vector stored in each?
8. Name the three FD post-processing optimizations and explain each.
9. List three reasons CutQC *improves* fidelity relative to running the full circuit on a larger device. Which benchmark was the exception and why?
10. Define χ² loss and state what a positive "χ² reduction" means.

**Entanglement distillation (Paper 24)**
11. Define communication overhead and communication rate. What does "constant-rate" mean here?
12. Describe the five steps of error-detecting entanglement distillation. Why does the *difference* between Alice's and Bob's measurements detect errors?
13. Why do the authors choose QED (two-way) over QEC distillation? Give two advantages and one cost.
14. Give the parameters and stabilizers of the quantum parity code, and the code size at levels 1–4 of the quadratic sequence. Why does the rate approach 1?
15. State the three properties in Theorem 3.1. How many concatenation levels suffice for target error ε?
16. Using p_out ≤ (n·p_in/(1−p_in))², compute the bound for n = 16 and p_in = 10⁻⁴. Why does only O(log log 1/ε) concatenation suffice?
17. Why does the optimized search usually start with small classical repetition codes before switching to high-rate quantum codes?
18. With local gate error p₁ = p₂ = 0.1%, compute the added distillation input error from state injection. What network error rate corresponds to an input error of 1.25%?
19. At 1% network error, compare overheads of BDSW-2EPP, lattice surgery and this scheme (buffer 30). Compute the ratios.
20. State the condition under which the network interface is the bottleneck for distributed computation (Eq. 13). Give the superconducting example before and after.

**QuComm (Paper 25)**
21. What is a collective communication block? How is it different from the burst communication AutoComm handles?
22. In the CCZ example (Fig. 1b), how many inter-node communications are needed by AutoComm and by collective communication, and why?
23. Compare Cat-Comm and TP-Comm in mechanism, best use, and effect on layout. What does an inter-node SWAP cost in each?
24. Describe the three steps of Algorithm 1 (communication fusion) and the fusion criterion.
25. Using Eq. (1), compute the cost of aggregating 5 external qubits at a node with EPR capacity 5 versus 3.
26. List the three routing optimizations for a single block in stage L2, plus the transition optimization between blocks.
27. What problem does the communication buffer solve, and why must it be program-adaptive? State the rule for growing a buffer.
28. Which stage (L1, L2, L3) gives the biggest benefit for (a) XOR/Grover, (b) RCA/QFT, (c) systems with 1 communication qubit per node?
29. What is the average communication reduction versus AutoComm, and how does it vary with 1, 3 and 5 communication qubits per node?
30. Why does QuComm help more on sparser network topologies? Cite the mesh/star/fully-connected average distances.

**Cross-paper**
31. Contrast CutQC with QuComm/Paper 24 in terms of what they assume about hardware and what they pay for.
32. Why can the savings from QuComm (fewer Bell pairs) and Paper 24 (cheaper Bell pairs) be combined?

---

## Answer Key (Quick Checks)

**Calculation questions**
- **Q3:** 4^K → K=4 is **256**; K=10 is **1,048,576**.
- **Q4:** α₁=3, ρ₁=0, O₁=1 → f₁ = **2**; α₂=2, ρ₂=1, O₂=0 → f₂ = **3**. L = 4¹ × 2^(2+3) = **128**.
- **Q7:** **4** recursions; each stores a vector of length **2¹ = 2** (vs 16).
- **Q16:** (16 × 10⁻⁴ / 0.9999)² ≈ **2.6 × 10⁻⁶**. It's quadratic suppression per level, so the exponent doubles each level → doubly exponential decay → O(log log 1/ε) levels.
- **Q18:** (6/5)(0.001) + (4/3)(0.001) ≈ **0.25%**; **1%** network error → ≈ 1.25% input error.
- **Q19:** BDSW-2EPP 78.9 / 7.32 ≈ **10.8×**; lattice surgery 1,369 / 7.32 ≈ **187×**.
- **Q20:** β·t_e·α ≥ t_intra. Superconducting: ~**500 µs** per logical Bell pair before vs. ~**60 µs** after (buffer 30) vs. a ~10–30 µs local logical operation.
- **Q22:** AutoComm **5**; collective **2** (move q₁, q₂ to q₃'s node).
- **Q25:** E=5 → 0 + 5 = **5**; E=3 → 4 + 3 = **7**.
- **Q29:** **54.9%** overall; **60.8% / 52.6% / 51.3%** for 1 / 3 / 5 comm qubits.
- **Q30:** mesh grid 2.0 > star 1.86 > fully connected 1.0.

**Conceptual questions (one-liners)**
- **Q2:** Measuring in I and Z is the same physical circuit (3 measurement variants: I/Z, X, Y); the downstream side needs 4 initializations (|0⟩, |1⟩, |+⟩, |+i⟩). p = ½ Σ_{i=1..4} p₁,ᵢ ⊗ p₂,ᵢ.
- **Q5:** Number of floating-point multiplications in reconstruction; n_C! relabelings of any solution give identical objective values, so breaking the symmetry speeds up the solver.
- **Q9:** Subcircuits are smaller/shallower; classical post-processing replaces noisy entanglement across subcircuits; compiler suboptimality hurts the uncut circuit more. Exception: **AQFT** (too deep → negative reduction).
- **Q13:** QED gives better suppression (post-selection), tolerates lower-fidelity input, and allows d = 2 with higher rate; costs: needs two-way communication and has retries (post-selection overhead).
- **Q17:** At high input error, large codes would fail too often; small classical codes bring the error down cheaply first, after which high-rate codes have low failure probability.
- **Q27:** Limited communication qubits can't hold multiple EPR pairs; buffer qubits (idle data qubits) store extra EPR pairs. Grow only if I(q₀) ≤ R(n_i), i.e., if total communication decreases, because bigger buffers leave fewer data qubits and may require more nodes.
- **Q28:** (a) L1; (b) L2; (c) L3.
- **Q32:** Total physical Bell pairs consumed ≈ (# logical Bell pairs needed, reduced by QuComm) × (physical pairs per logical Bell pair, reduced by distillation); the factors multiply.
