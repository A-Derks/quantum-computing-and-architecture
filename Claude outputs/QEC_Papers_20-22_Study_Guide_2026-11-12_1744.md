# Study Guide — Papers 20–22: Making QEC Work on Real Hardware

These three papers all attack the same underlying problem from different angles: **the textbook QEC picture (dense connectivity, cheap SWAPs, unlimited decoding time) does not match the machines we can actually build.** Each paper closes one gap.

| | **Paper 20 — QECC-Synth** | **Paper 21 — Canopus** | **Paper 22 — Promatch** |
|---|---|---|---|
| Venue | ASPLOS '25 | ISCA '26 | ASPLOS '24 |
| The gap | QEC codes need degree-4 (or denser) connectivity; hardware has degree 2–3 | Compilers assume a SWAP costs 3 CX; real ISAs can do better | MWPM is accurate but too slow for the ~1 µs syndrome cycle beyond distance 9 |
| Layer of the stack | Layout of the syndrome-measurement circuit | Qubit mapping/routing (compiler) | Classical decoder hardware (FPGA) |
| Core trick | **Ancilla bridges** + MaxSAT | **Canonical 2Q-gate cost model** + SWAP mirroring | **Locality-aware adaptive predecoding** |
| Headline number | 74.9% / 26.5% fewer extra CNOTs than Sabre / SATmap | 15–35% lower routing overhead than SOTA | First real-time decoder for $d=11$ and $d=13$ |

---

## Part 1 — QECC-Synth: A Layout Synthesizer for QEC Codes on Sparse Hardware (Paper 20)

### 1. The Problem: Dense Codes, Sparse Chips

**1.1 The ESM circuit.** Every stabilizer is measured by an **error syndrome measurement (ESM) circuit**: one syndrome (ancilla) qubit, several data qubits, and controlled-Pauli gates entangling them. The syndrome qubit starts in $|0\rangle$, is measured at the end, and reads **1** if an error on the data qubits propagated into it. This is the same ancilla-based circuit from Lecture 13.

> **Worked example (the Steane code in the paper):** stabilizers $s_1=X_1X_2X_3X_4$, $s_2=X_2X_4X_5X_6$, $s_3=X_3X_4X_6X_7$. A $Z$ error on $q_3$ flips every stabilizer containing $q_3$: $s_1$ (yes), $s_2$ (no), $s_3$ (yes) → syndrome $(s_1,s_2,s_3)=(1,0,1)$ → apply $Z_3$ to fix it (since $Z^2=I$).

**1.2 Scale.** A distance-25 surface code has **625 data qubits** per logical qubit and needs **624 ESM circuits per QEC cycle**, repeated for the whole runtime.

**1.3 The connectivity mismatch.** A surface-code ESM circuit needs the syndrome qubit to touch **4** data qubits (degree 4). Real hardware typically offers degree **2 or 3** (heavy-hex, heavy-square, hexagon lattices) for technical reasons (frequency collisions, crosstalk, fabrication yield). The paper expects this gap to persist.

### 2. Why SWAP-Based Routing Fails for QEC

The standard answer from general qubit mapping and routing (QMR) is to insert **SWAP** gates (Sabre, SATmap). That's a poor fit for ESM circuits:

| Problem | Why it matters |
|---|---|
| **Data qubits must stay put** | QEC repeats the same circuit every round; moving data qubits around breaks the repeated, fixed layout |
| **SWAP = 3 CNOTs** | Extra CNOTs add errors directly to data qubits |
| **Forcing fixed positions** | Possible, but may need exponentially many attempts as the circuit grows |

### 3. The Bridging Method — Ancilla Bridges

**3.1 The idea.** Instead of moving data qubits, **extend the single syndrome qubit into a chain of extra ancilla qubits** (a "bridge") that physically reaches all the data qubits. The bridge is prepared in an entangled **GHZ state** using extra CNOTs; then the controlled gates that would have acted on the syndrome qubit act on whichever bridge qubit is adjacent to each data qubit.

| | SWAP-based | Bridging |
|---|---|---|
| Data qubit locations | Change | **Fixed** |
| Extra gates | 3 CNOTs per SWAP | ~2 CNOTs per link |
| Connectivity demand | Concentrated on one qubit | **Spread across the bridge** |

> **Worked example:** a length-2 ancilla bridge brings the surface-code requirement from degree 4 down to **at most 3 neighbors per qubit**, which maps directly onto sparse hardware.

**3.2 Error detection is preserved.** Because the bridge is a GHZ state, an error on a data qubit still propagates to the syndrome qubit's measurement, exactly like the original ESM circuit — same detection and correction power.

**3.3 The cost.** The extra CNOTs used to build the bridge can themselves inject errors (e.g., a $Y$ error inside the block can induce a correlated $XX$ error on two data qubits). The extra-CNOT count scales **linearly with bridge size**, so **minimizing total bridge size** is the first optimization target.

**3.4 What prior work missed.** Earlier bridging work was manual and code-specific (e.g., Steane code on a square lattice; surface code on heavy-hex up to $d=5$) and ignored the **large design space** bridges enable. That design space is this paper's key insight.

### 4. The Design Space (Two Kinds of Flexibility)

**4.1 Code topology mapping flexibility** (affects the number of extra CNOTs):
1. **Different sizes** of bridge per stabilizer (e.g., 4-qubit vs 5-qubit bridges both work).
2. **Different shapes** (line, "T", etc.) — any connected ancilla set works.
3. **Shared ancilla qubits** between stabilizers — saves qubits, but sharing means those two stabilizers **cannot run simultaneously**.

**4.2 ESM circuit scheduling flexibility** (affects circuit depth):
1. **Commutable stabilizer measurements** — all stabilizers commute, so ESM blocks can be freely reordered (e.g., move $s_3$ in front to run in parallel with $s_1$).
2. **Equivalent GHZ-state preparation circuits** — several circuits prepare the same bridge state, some with smaller depth.
3. **Correct circuit parallelism** — even non-overlapping ancillas can't be scheduled arbitrarily when stabilizers **share data qubits**:

> **Worked example (why order matters):** measuring $Z_1Z_2$ and $X_1X_2$ together (they share two data qubits). Each shared data qubit has one controlled-$Z$ (from $Z_1Z_2$) and one controlled-$X$ (from $X_1X_2$), and these **anticommute**. If the $Z_1Z_2$ gates go first on *both* qubits, the ordering is correct. If $Z_1Z_2$ goes first on $q_1$ but $X_1X_2$ goes first on $q_2$, the circuit produces **random outcomes**. The paper's rule: the ordering is correct iff the number of anticommuting pairs ordered one way is **even** (here: both-first → 2 pairs, both-reversed → 0 pairs, mixed → 1 pair → wrong).

### 5. QECC-Synth's Two-Stage Formulation

**5.1 Inputs/outputs.** Input: a stabilizer code (set of Pauli strings on data qubits) and a hardware **coupling graph**. Output: (1) a **data-qubit mapping**, (2) an **ancilla bridge** per stabilizer, (3) which ancilla each data qubit connects to, and (4) a **time-step schedule** for every gate.

**5.2 Stage 1 — Code topology mapping (MaxSAT).**

| Constraint type | What it enforces |
|---|---|
| **Hard A** | Each data qubit → exactly one physical qubit; a physical qubit can't be both data and ancilla |
| **Hard B** | Each stabilizer's ancilla bridge forms a **connected** subgraph (checked via bounded breadth-first traversal) |
| **Hard C** | Each data qubit is coupled to **exactly one** ancilla qubit in its stabilizer's bridge, and must be physically adjacent to it |
| **Soft P1** | **Minimize total ancilla bridge size** (fewer extra CNOTs) |
| **Soft P2** | **Maximize compatible stabilizer pairs** (no shared ancillas → can run in parallel) |

Objective: $-w_1\cdot(\#\text{ancilla qubits}) + w_2\cdot(\#\text{compatible bridge pairs})$. In practice **P1 is weighted above P2**, because CNOT count matters more for fidelity (see §8).

**5.3 Stage 2 — Gate scheduling (SAT).** Each ESM circuit has five phases: **Initialization → Encoding → Control → Decoding → Measurement**. Encoding the GHZ state is modeled as a **tree traversal** (syndrome qubit = root with an $H$; each other ancilla gets exactly one CNOT targeting it; decoding is the mirror image).

| Hard constraint | Meaning |
|---|---|
| **A** | Every gate runs exactly once; at most one gate per physical qubit per time step |
| **B** | Encode/decode trees are valid: one root, each ancilla visited exactly once, control prepared before its CNOT |
| **C** | Anticommuting controlled-Paulis obey the even-count ordering rule above |
| **D** | Two stabilizers that share ancillas must not overlap in time (one's Init after the other's Measure) |

To minimize depth, the solver is **queried repeatedly with a shrinking depth bound** until no solution exists; the last feasible one is optimal.

### 6. Scaling Up: Code Partitioning Heuristic

Exact SAT blows up as the number of stabilizers grows (variables/clauses scale as $O(L[s]\cdot|Stab|^2)$ per stabilizer). The fix:

1. **Partition** the stabilizers into subsets via **balanced graph partitioning** (vertex = stabilizer; an edge for each shared data qubit — e.g., $s_1$ and $s_2$ in the Steane code share $q_2, q_4$, giving 2 edges), minimizing edges cut between subsets.
2. **Solve subsets in order**, always picking next the subset that shares the most data qubits with what's already solved, and add a soft constraint to keep shared data qubits in their previous positions.
3. **Stitch** the sub-circuits with routing layers that SWAP only the **data qubits** (ancillas are interchangeable, so only data qubits carry logical information that must be preserved).

### 7. Results

**7.1 Setup.** MaxSAT solver NuWLS-c, SAT solver PySAT, 7,200 s time limit, 128 GB memory limit. Logical error rates from **Stim** (simulator) + **PyMatching** (MWPM decoder — straight out of Lecture 14). Error model: $10^{-3}$–$10^{-2}$ gate/measurement error, $2\times10^{-4}$ idle error per gate duration. Hardware: square, hexagon, heavy-square, heavy-hexagon (average degree $2|E|/|V|$ = 4.00, 3.00, 2.67, 2.40). Codes: $[[9,1,3]]$ and $[[81,1,9]]$ surface, 2D $[[16,4,3]]$ and 3D $[[8,3,2]]$ color, $[[7,1,3]]$ Steane, and a hypergraph-product (HGP) qLDPC code.

**7.2 vs. swapping-based baselines (Sabre, SATmap).**

| | vs. Sabre | vs. SATmap |
|---|---|---|
| Extra CNOTs (average reduction) | **74.9%** | **26.5%** |
| Circuit depth (average reduction) | **34.7%** | **55.5%** |

> **Example row ($[[9,1,3]]$ surface code, square grid):** QECC-Synth uses **0** extra CNOTs and depth **8**; SATmap 0 CNOTs but depth 17; Sabre 30 extra CNOTs and depth 16. On the hexagon: QECC-Synth 14 extra CNOTs / depth 15 vs. Sabre 90 / 35.

Two other notable outcomes: baselines frequently hit **"Time-Limit"** on large/dense codes (HGP, $[[16,4,3]]$ color on sparse hardware) where QECC-Synth still finds solutions, and swapping approaches report **"Not Exist"** for codes (Steane, 3D color with Shor-style measurement) that need more than one ancilla per stabilizer — they can't even express the circuit within the physical qubit budget, while bridging with overlapping ancillas can.

**7.3 vs. Surf-Stitch (surface-code-specific bridging heuristic), $d=5$:**

| Architecture | QECC-Synth (CNOTs / depth) | Surf-Stitch (CNOTs / depth) |
|---|---|---|
| Square, perfect | 0 / 8 | 0 / 8 |
| Hexagon, perfect | **72 / 20** | 120 / 26 |
| Heavy-square, perfect | **80 / 15** | 80 / 24 |
| Heavy-hex, perfect | **216 / 18** | 224 / 40 |
| Any architecture with **one defective qubit** | works (e.g., square 12 / 17) | **fails (×)** |

Averages: ~10% fewer extra CNOTs and **38.5% shallower** circuits. Key point: **same CNOT count, lower depth → better logical error rate.** On heavy-square with equal CNOTs, QECC-Synth's $d=7$ code has **6.8×–8.6× lower logical error rate**, and the error **threshold rises from 0.53% to 0.60%**. That "marginal" shift matters: at a 0.50% physical error rate, Surf-Stitch would need **~10× more physical qubits** to match.

**7.4 Why the formulation scales.** For the $[[9,1,3]]$ surface code, SATmap's encoding has **1.5–8.5× more variables, 20–120× more hard clauses, and 50–125× more soft clauses** than QECC-Synth's — because QECC-Synth treats each stabilizer as a unit instead of mapping every gate separately.

### 8. Ablation: Why Prioritize CNOT Count Over Depth?

Simulating surface codes with **only** CNOT errors vs. **only** idle errors: the pure-CNOT-error **threshold is 1.2%**, but the pure-idle-error threshold is **5%**. Two-qubit gate errors are far more damaging, so **minimizing extra CNOTs (Stage 1) comes first**, and depth (Stage 2) is optimized second — which is exactly why the problem is split into two stages.

> **Takeaway:** QEC layout isn't a generic routing problem. Exploiting QEC-specific structure (fixed data locations, commuting stabilizers, GHZ-equivalent bridges) beats general SWAP routing, and an exact, constraint-based approach generalizes across codes and hardware — including defective chips.

---

## Part 2 — Canopus: Unifying Qubit Routing Across Diverse Quantum ISAs (Paper 21)

### 9. The Problem: The "3-CX SWAP" Assumption

**9.1 Qubit routing recap.** Superconducting chips only allow 2Q gates between **nearest neighbors**. A compiler picks an **initial mapping** of logical → physical qubits, then inserts **SWAP** gates so each 2Q gate acts on adjacent physical qubits. Using state-of-the-art scalable routing, this inflates gate count and depth by **2–5×**.

**9.2 The flawed model.** Almost every router assumes cost = CX count with SWAP unrolled as three CNOTs:
$$\text{SWAP}_{q_0,q_1}=\text{CX}_{q_0,q_1}\,\text{CX}_{q_1,q_0}\,\text{CX}_{q_0,q_1}$$
But real devices increasingly have richer **native 2Q gates** — **$\sqrt{i\text{SWAP}}$**, **iSWAP**, **fractional $ZZ(\theta)$** (IBM, Quantinuum, IonQ) — where a SWAP can be cheaper than 3 CX, or even native (e.g., Google's pulse for SWAP takes only ~1.5× a CZ). A CX-centric router is blind to this.

**9.3 The "Tower of Babel dilemma."** Writing a bespoke optimizer per ISA is unsustainable. Canopus aims for an **LLVM-style** unified approach: route in a canonical, ISA-independent form, then let each backend finish synthesis.

### 10. Canonical Representation of 2Q Gates

**10.1 Canonical form.** Any 2Q gate $U\in SU(4)$ equals single-qubit gates sandwiching a unique canonical gate:
$$\text{Can}(a,b,c)=e^{-i\frac{\pi}{2}(a\,XX+b\,YY+c\,ZZ)},\qquad \tfrac12\ge a\ge b\ge|c|$$
(found via KAK decomposition). Coordinates live in a tetrahedron called the **Weyl chamber**, so each point is one *local-equivalence class* of 2Q gates.

| Gate | Canonical coordinates |
|---|---|
| CX, CZ, CR | $\text{Can}(\tfrac12,0,0)$ |
| $XX(\theta)\sim YY(\theta)\sim ZZ(\theta)$ (CX family) | $\text{Can}(\theta/\pi,0,0)$ |
| SWAP | $\text{Can}(\tfrac12,\tfrac12,\tfrac12)$ |
| Param-SWAP | $\text{Can}(\tfrac12,\tfrac12,\tfrac12-\theta/\pi)$ |

**10.2 Synthesis cost from the monodromy polytope.** For any chosen set of native basis gates, the **monodromy polytope** theory says exactly which regions of the Weyl chamber are reachable with $k$ basis gates (plus free 1Q gates). So **the cost of any 2Q gate depends only on its canonical coordinates** — no explicit rebase needed during routing. Basic facts: any 2Q gate needs at most **3 CX** (and $\text{Can}(a,b,0)$ needs only 2); SWAP can be made from **3 CX, or 1 CX + 1 iSWAP, or 3 $\sqrt{i\text{SWAP}}$**.

> **Cost reference table (from Fig. 6a):**
> | Canonical coordinate | Cost in CX basis (#CX) | Cost in $\sqrt{i\text{SWAP}}$ basis (#$\sqrt{i\text{SWAP}}$) |
> |---|---|---|
> | (0.25, 0, 0) | 2 | 2 |
> | (0.5, 0, 0) — i.e., CX | **1** | 2 |
> | (0.5, 0.5, 0) — i.e., iSWAP | 2 | 2 |
> | (0.5, 0.5, 0.25) | 3 | 3 |
> | (0.5, 0.5, 0.5) — SWAP | 3 | 3 |

### 11. SWAP Mirroring (a.k.a. SWAP Absorption)

**11.1 The key mechanism.** If a candidate SWAP acts on the **same physical qubit pair** as a 2Q gate $U$ that was just executed (in the "last mapped layer" $L$ — gates with no following interaction yet), the SWAP can be **absorbed into $U$**: synthesize the composite $U'=\text{SWAP}\cdot U$ (the *mirror gate*) as one unit. The SWAP's true cost is then the **marginal increment**:
$$c_g=\text{COST}(\text{SWAP}\cdot U)-\text{COST}(U)$$
This is often much less than a standalone SWAP — and can even be **negative**.

> **Worked example (CX basis, $U$ is an iSWAP-equivalent gate):** $\text{SWAP}\cdot i\text{SWAP}\sim\text{Can}(\tfrac12,0,0)$, which costs **1 CX**. Meanwhile $U$ itself (an iSWAP) cost **2 CX**. So $c_g = 1-2 = -1$ CX: inserting the SWAP actually *saves* a CX. Under the $\sqrt{i\text{SWAP}}$ basis the same absorption gives $c_g=0$.
>
> **Worked example (Fig. 6a):** SWAP absorbed into a preceding $\text{Can}(0.5,0,0)$ gives the mirror gate $\text{Can}(0.5,0.5,0)$ (cost 2 in both bases). Under CX: $c_g=2-1=1\times c_{cx}$; under $\sqrt{i\text{SWAP}}$: $c_g=2-2=0$. Same circuit, different best SWAP — **the ISA changes the routing decision**, which a CX-only model can't see.

**11.2 Why richer ISAs help.** Gate sets containing both **CX and iSWAP** are especially good: SWAP can piggyback on a CX at **no extra 2Q gate cost**.

### 12. The Canopus Routing Algorithm

**12.1 Pipeline.** (1) Logical-level optimization (TKet), then rebase circuit to $\{\text{Can},U3\}$. (2) Route on the circuit DAG using a **Sabre-style** loop: take the **front layer $F$** of ready gates, execute what's already adjacent, otherwise search for the best SWAP. (3) Output a routed circuit still in $\{\text{Can},\text{SWAP},U3\}$; a backend synthesizer does the final ISA rebase.

**12.2 Extra bookkeeping beyond Sabre:** the **last mapped layer $L$**, the **wire duration record $D$** (cost-weighted critical-path length per qubit), and the set of **commutative pairs $C$** within $L$.

**12.3 The heuristic cost function:**
$$H = w_g\,c_g + w_d\,\Delta\text{depth} + \Big(\Delta\text{Avg}\{dist\}_F + k_E\,\Delta\text{Avg}\{dist\}_E\Big)\,c_{swap}$$

| Term | Role |
|---|---|
| $w_g c_g$ | Marginal **gate-count** cost of the SWAP (with mirroring) |
| $w_d\Delta\text{depth}$ | Marginal **depth** cost, from tracked wire durations |
| $(\Delta\text{Avg dist}_F + k_E\Delta\text{Avg dist}_E)\,c_{swap}$ | Sabre's topological-distance term, now as a **change in distance** (front layer $F$ + lookahead set $E$), scaled by the ISA's SWAP cost so distance maps to real basis-gate cost |

Settings: $w_g=w_d=0.5$, $k_E=0.5$; $w_d$ scaled by $\bar d/(2+\bar d)$ ($\bar d$ = average device degree), since depth optimization matters more on denser topologies. Because every term is a marginal cost, Sabre's empirical **decay factor is no longer needed**.

### 13. Generalized Commutation: Theorem 1

Prior work exploited commutation only between **CX** gates sharing a control or target. Canopus generalizes via the canonical form:

> **Theorem 1:** two canonical gates $\text{Can}(a,b,c)_{q_0q_1}$ and $\text{Can}(a',b',c')_{q_1q_2}$ sharing qubit $q_1$ **commute iff** $b=b'=c=c'=0$ — i.e., both consist only of $XX$ rotations.

This captures ordinary CX commutation **without tracking control/target roles**, and also patterns that are hard to see in a CX basis (common in arithmetic, QFT, chemistry). Commutation gives the router more freedom to find SWAPs that can be absorbed. In real benchmarks, **nearly 100%** of consecutive canonical-gate pairs commute.

### 14. Results

**14.1 Setup.** 6 ISAs (CX; ZZPhase = $\{\sqrt[3]{CX},\sqrt{CX},CX\}$; SQiSW = $\{\sqrt{i\text{SWAP}},i\text{SWAP}\}$; ZZPhase_ and SQiSW_ = those plus mirror gates; Het = ZZPhase + SQiSW), 3 topologies (chain, heavy-hex, square), 12 benchmarks → **216 cases**. Unit costs: CX = 1, $ZZ(\pi/t)$ scales proportionally ($ZZ(\pi/2)=\text{CX}=1$), $\sqrt{i\text{SWAP}}=0.75$, iSWAP $=1.5$, ECP $=1.25$. Metrics: $C_{count}$ (sum of 2Q gate costs) and $C_{depth}$ (cost-weighted critical path). **Routing overhead = routed cost ÷ pre-routed cost.** Baselines: Sabre, TOQM (depth-driven A*), BQSKit (numerical-optimization compiler).

**14.2 Headline.** Canopus has the lowest routing overhead for **every** ISA–topology combination. Average reductions:

| vs. | $C_{count}$ | $C_{depth}$ |
|---|---|---|
| Sabre | 16.06% | 26.44% |
| TOQM | 34.70% | 21.25% |
| BQSKit | 19.89% | 20.72% |

> **Selected Table IV rows (geometric-mean overhead, $C_{count}$):**
> | Topology / ISA | Sabre | TOQM | BQSKit | **Canopus** |
> |---|---|---|---|---|
> | Chain / CX | 2.26 | 3.07 | 2.27 | **1.88** |
> | Chain / ZZPhase_ | 1.61 | 2.18 | 1.69 | **1.39** |
> | Square / CX | 1.64 | 2.18 | 2.06 | **1.38** |
> | Square / ZZPhase_ | 1.16 | 1.55 | 1.43 | **0.99** |
>
> Moving CX → ZZPhase_ cuts Canopus's overhead from 1.88× to 1.39× (−26%) on a chain and 1.38× → 0.99× (−28%) on a square grid; baselines gain much less. Canopus doesn't merely benefit from a better rebase — it **actively exploits ISA expressiveness during routing**. (Overhead below 1.0 means the routed circuit is *cheaper* than the unrouted CX circuit.)

TOQM wins on nothing consistently: it has the worst count overhead (e.g., 3.07× vs 1.88×, >63% worse on a chain with CX). BQSKit is slow (**~18 min per circuit vs ~17 s for Sabre**) and has high depth overhead on square topologies (e.g., 2.47× vs Canopus's 1.49× for CX).

**14.3 Case study 1 — QFT.** The minimum SWAP count to route an $n$-qubit QFT on a 1D chain is $\frac{n(n-1)}{2}-2$ (two fewer than the CPhase count), giving a symmetric "butterfly" schedule. Canopus finds this optimum — beating the scheme previously reported as optimal (which needed 2 more SWAPs) — while TOQM doesn't:

| Benchmark | Optimal | TOQM | Canopus |
|---|---|---|---|
| qft_6, chain (#Can / 2Q depth) | 15 / 9 | 16 / 10 | **15 / 9** |
| qft_12, chain | 66 / 21 | 67 / 22 | **66 / 21** |
| qft_6, 2D square | — | 21 / 13 | **15 / 9** |
| qft_12, 2D square | — | 100 / 39 | **75 / 33** (±10%) |

On real hardware (IBM `ibm_marrakesh`, Heron-R2, native $\{CZ,\sqrt X,Z(\theta),ZZ(\theta)\}$) vs. default Qiskit: **52.9% fewer CZ**, **66.4% lower 2Q depth**, and **26.89% / 34.98% lower error** for the CZ / $ZZ(\theta)$ gate sets.

**14.4 Case study 2 — qLDPC stabilizer circuits (fault-tolerant relevance).** qLDPC codes have long-range interactions that are painful on local superconducting chips. Using CX vs a hybrid **CX-iSWAP** ISA (both cost 1), simulated with Stim and decoded with BP-OSD:

| Logical error suppression vs. Sabre | Square | Heavy-hex |
|---|---|---|
| CX ISA | 49.4% | 11.4% |
| **CX-iSWAP ISA** | **52.6%** | **29.3%** |

The hybrid ISA gives many chances for SWAPs to piggyback on CX gates for free.

**14.5 Co-design guidelines the paper draws:**
- **Topology–program affinity beats raw connectivity:** heavy-hex has *higher* routing overhead than a chain despite higher connectivity, because most algorithms are built from chain-friendly subroutines (QFT is the example).
- **Heterogeneous ISAs give disproportionate gains:** on a chain, ZZPhase cuts count overhead 9.6% and SQiSW 7.9% vs CX, but **Het cuts 23.9%** — the two gate families cover complementary SWAP situations.
- **Gate mirroring is a route to a powerful ISA** (mirror-enhanced ZZPhase_/SQiSW_ perform close to Het).
- **Choose the ISA per program:** Hamiltonian-simulation circuits like `ising` (many $XX(\theta)$ rotations) want ZZPhase; CX/CZ-heavy circuits like `qec9` benefit most from heterogeneous ISAs.

**14.6 Ablation, runtime, sensitivity.** Turning on canonical commutativity gives average **2–11% fewer gates** and **2–10% lower depth** (peaks of 37–48% on single benchmarks; strongest on chains with CX; negligible for local circuits like `ising`/`wstate`). Runtime is Sabre-like in scaling (polynomial; reported as roughly 1–5× Sabre's runtime in different parts of the paper). The heuristic is robust: for $w_g,w_d\in[0.35,0.65]$ average count overhead varies <3.5%.

> **Takeaway:** the cost of a SWAP is *context-dependent* and *ISA-dependent*. Route in the canonical representation, price each SWAP by its marginal synthesis cost (including mirroring), and richer ISAs finally pay off.

---

## Part 3 — Promatch: Real-Time QEC with Adaptive Predecoding (Paper 22)

*(This paper is the hardware-realistic sequel to everything in Lecture 14: MWPM, the 1 µs timing wall, and the greedy trap.)*

### 15. The Problem: Real-Time MWPM Stops at $d=9$

**15.1 Surface code recap.** Distance $d$: $d^2$ data qubits, $d^2-1$ parity qubits; corrects error chains up to length $\lfloor\frac{d-1}{2}\rfloor$; threshold ~1%. Decoding uses $d$ consecutive syndrome rounds, giving a 3D decoding graph (Lecture 14, spacetime graph).

**15.2 Real-time constraint.** A syndrome round arrives about every **1 µs** on superconducting machines; the decoder must keep up or errors back up. Software Blossom-based MWPM can't guarantee a 1 µs worst case, so the target is **FPGA hardware**.

**15.3 State of the art before Promatch:**

| Decoder | What it does | Limit |
|---|---|---|
| LILLIPUT | Lookup table; 29 ns ($d=3$), 42 ns ($d=5$) | Table grows exponentially |
| **Astrea** | Brute-force exact MWPM in hardware; $d=7$ in 456 ns | Only syndromes with **Hamming weight (HW) ≤ 10** |
| Astrea-G | Greedy version of Astrea; RT up to $d=9$ | Inaccurate beyond $d=9$: **43× worse LER than MWPM at $d=13$** |
| AFS (Union-Find in hardware) | Fast, approximate | Inaccurate vs MWPM at $p=10^{-4}$ |
| NISQ+, QECOOL | Superconducting-logic decoders | Can't handle arbitrary measurement errors |

**15.4 Why HW ≤ 10 is a hard wall.** HW = number of flipped parity bits. The number of perfect matchings of $2n$ flipped bits is $(2n-1)!!$:

| HW | # matchings (derived) |
|---|---|
| 10 | $9!!=$ **945** (the number Astrea searches; matches the paper) |
| 12 | $11!!=$ 10,395 |
| 16 | $15!!=$ 2,027,025 |
| 20 | $19!!=$ 654,729,075 |

Exponential growth makes brute force impossible beyond $d=7$–9, where typical syndromes have higher HW.

> **Key reduction in the paper:** an error chain of *any* length flips only **two** syndrome bits — so HW counts chain *endpoints*, not errors.

### 16. Predecoding — and the Accuracy–Coverage Tradeoff

**16.1 Idea.** A **predecoder** matches some flipped bits *before* the main decoder, lowering the HW so the real-time MWPM decoder (Astrea) can finish exactly.

| Type | Behavior | Limitation |
|---|---|---|
| **NSM** (Non-Syndrome-Modified): Clique, Hierarchical | Tries to decode the *whole* syndrome; if it fails, sends the **unmodified** syndrome to the main decoder | Doesn't reduce main decoder's load; still bottlenecked |
| **SM** (Syndrome-Modified): Smith et al., Chamberland et al., NEO-QEC | Matches a *subset*, sends the **lower-HW remainder** on | May mis-match → **any predecoder error becomes a logical error** |

**16.2 Two metrics.**
- **Accuracy** — fraction of predecoder matches that are correct.
- **Coverage** — how many flipped-bit pairs it removes, enough that the main decoder can handle the rest in time.

Too conservative → low coverage → main decoder overwhelmed. Too aggressive → mistakes. Prior designs picked one extreme; the greedy predecoder of Smith et al. has high coverage but low accuracy (LER **>2 orders of magnitude** worse than MWPM).

### 17. Promatch's Two Insights

**17.1 Most errors are local.** Over **90%** of error chains (at $d=13$, $p=10^{-4}$) have length 1 — flipped bits are matched to *neighbors* in the decoding graph.

**17.2 Insight 1 (accuracy): avoid creating singletons.** The **decoding subgraph** contains only flipped bits and edges between flipped neighbors. A **singleton** is a flipped bit left with no flipped neighbor after other bits are matched away. Matching a singleton requires an error chain of length $L\ge2$, which has probability only ~$p^L$, so it contributes a lot of weight.

> **Worked example (Fig. 7):** four connected flipped bits 1–2–3–4 in a line. Six possible matchings exist. The correct one is **(1,2) and (3,4)** — total weight ≈ **8**. If you wrongly match (2,3), bits 1 and 4 become singletons and are forced together over a long path — total weight ≈ **12**. The correct matching is the only one that creates **no new singletons**.
>
> *(Compare to Lecture 14's greedy trap, "1+9 = 10 vs 3+3 = 6": Promatch is a greedy method designed specifically to avoid walking into that trap.)*

**17.3 Insight 2 (coverage): simple steps enable more simple steps.** After a good match, the leftover pattern is often simpler — in the 4-bit example, matching (1,2) leaves (3,4) as a trivially isolated pair. So predecode **iteratively, one safe match at a time**, and stop as soon as the remaining HW is low enough for the main decoder.

### 18. The Promatch Algorithm and Hardware

**18.1 Bookkeeping per flipped bit $i$:** $\deg_i$ (number of flipped neighbors) and $\#\text{dependent}_i$ (how many of its neighbors have degree 1 and depend only on $i$ to avoid becoming singletons).

> **Worked example (Fig. 9):** bit $a$ has neighbors $b,c,d,e$; $b,c,d$ have degree 1 (their only neighbor is $a$). If $a$ pairs with $b$, then $c$ and $d$ become singletons. $e$ is safe because it also neighbors $f$.

**18.2 Four steps, ordered from least to most risky:**

| Step | Action | Risk |
|---|---|---|
| **1** | Match all **isolated pairs** (two flipped bits whose only neighbor is each other) — done in parallel | Lowest: no singletons created, and leaving either bit unmatched would orphan the other |
| **2** | Match a **non-isolated neighboring pair that creates no singleton**; 2.1 prefers pairs where one bit has degree 1 (lowest weight); 2.2 otherwise lowest weight | Low |
| **3** | Match an **existing singleton** to another flipped bit via the lowest-weight (shortest) path, still creating no new singleton | Medium; few paths to check since few singletons |
| **4** | Same as step 2 **without** the no-singleton condition (the only step that may create singletons) | **Highest** — a last resort to guarantee coverage |

Steps 2–4 match **one pair at a time** and re-check whether the main decoder can now finish in the remaining time. Priority when choosing among candidates: 2.1 → 2.2 → 3 → 4.1 → 4.2. After predecoding, HW is reduced to **6, 8, or 10**, which Astrea can decode exactly.

**18.3 Hardware.** Implemented on a **Kintex UltraScale+ FPGA** at **250 MHz**: just **3% LUT, 1% FF**. An **edge table** (3.6 KB at $d=11$; 6 KB at $d=13$) holds edge weights; a **path table** (129 KB; 345 KB) holds shortest-path weights, bucketed into four groups because Promatch doesn't need exact weights. The locality of the algorithm lets the data be streamed in *while* the previous syndrome is being decoded. A pipeline walks the edges of the subgraph, flagging step candidates and singleton creation with simple logic.

### 19. Promatch ∥ Astrea-G

Run Promatch (+ Astrea) **in parallel** with Astrea-G and keep the better answer (10 cycles reserved for the final comparison).

| Situation | Winner |
|---|---|
| Sparse flipped bits | Both succeed |
| Components close together but correct matching stays within components | **Promatch** (local, safe matches); Astrea-G can't prune the MWPM graph and wrongly matches across components |
| Components far apart, **odd-sized components** needing cross-component matches | **Astrea-G** (selective pruning, wider search); Promatch's local focus fails |
| Very dense patterns | Both fail (rare; adds only ~$10^{-17}$ to LER at $d=13$) |

Telling statistic: **99.9%** of Promatch's failures involve components with an odd number of nodes (vs. 61% of Astrea-G's) — the two decoders have complementary failure modes.

### 20. Results

**20.1 Methodology.** Rotated surface codes, $d=11$ and $13$; Stim with uniform circuit-level noise at $p=10^{-4}$ to $5\times10^{-4}$; memory experiments. To reach LER ~$10^{-15}$ without trillions of trials, inject up to $k=24$ errors and use $\text{LER}=\sum_k P_o(k)\,P_f(k)$ (occurrence probability × failure probability).

**20.2 Logical error rate at $p=10^{-4}$:**

| Decoder | $d=11$ | $d=13$ |
|---|---|---|
| Ideal (non-real-time) MWPM | $1.8\times10^{-13}$ | $3.4\times10^{-15}$ |
| **Promatch ∥ Astrea-G** | $1.8\times10^{-13}$ (**1×**) | $3.4\times10^{-15}$ (**1×**) |
| Promatch + Astrea | $4.5\times10^{-13}$ (2.5×) | $2.6\times10^{-14}$ (7.7×) |
| Astrea-G alone | $4.5\times10^{-13}$ (2.5×) | $1.4\times10^{-13}$ (**43×**) |
| Smith ∥ Astrea-G | $2.5\times10^{-13}$ (1.3×) | $1.5\times10^{-14}$ (4.5×) |
| Smith + Astrea | $4.4\times10^{-11}$ (240×) | $6.9\times10^{-11}$ (20,412×) |

Promatch beats Astrea-G alone at $d=13$ (by ~5.6×), and **Promatch ∥ Astrea-G matches ideal MWPM** — the **first real-time decoder that is MWPM-accurate up to $d=13$**. Across $p=10^{-4}$–$5\times10^{-4}$: Promatch stays within 5.9×–202× of MWPM; Astrea-G up to 22×/2064×; Promatch ∥ AG within 1.1×/13.9× vs. Smith ∥ AG at 25×/152×. Clique + Astrea fails badly (too little coverage: LER ~$p$-scale at $d=13$).

**20.3 Latency (high-HW syndromes only).**

| | $d=11$ | $d=13$ |
|---|---|---|
| Predecoding: max / average | 824 / 68.2 ns | 928 / 70.0 ns |
| Predecode + Astrea: max / average | 904 / 524.2 ns | 960 / 526.0 ns |

Time budget = **960 ns** (1 µs minus 10 cycles at 250 MHz = 40 ns reserved for the Astrea-G comparison — derived check: $1000-40=960$). Probability of exceeding 1 µs is only $1.5\times10^{-17}$ at $d=13$.

**20.4 Step usage.** Almost every syndrome needs only Step 1 (**99.56%** at $d=11$, **99.83%** at $d=13$); Step 2 handles 0.44%/0.17%; Steps 3 and 4 fire ~$10^{-11}$ of the time. Yet they matter: they still occur far more often than the target LER, so omitting them would raise the LER floor.

> **Takeaway:** the right predecoder isn't the most aggressive or the most careful — it's **adaptive**: start with the safest matches, take more risk only as needed, and stop the moment the main decoder can finish in time.

---

## Part 4 — Putting the Three Papers Together

| Question | Paper 20 | Paper 21 | Paper 22 |
|---|---|---|---|
| What does the "ideal" assume? | Any qubit can talk to 4 neighbors | SWAP = 3 CX | Decoder has unlimited time |
| What does reality look like? | Degree 2–3 chips (and defects) | Rich native ISAs (iSWAP, $ZZ(\theta)$) | 1 µs syndrome cycle |
| Method | Exact constraint solving (MaxSAT/SAT) + partition heuristic | Canonical-form cost model inside Sabre-style heuristic | Locality-aware greedy hardware heuristic |
| Exact vs. heuristic | **Exact** for small, heuristic partition for large | Heuristic, optimal on QFT chains | Heuristic that hands off to an **exact** decoder |
| What it protects | Fixed data-qubit positions, low CNOT count | Low 2Q gate count and depth | Logical error rate at real-time speed |
| Recurring lesson | Exploit QEC structure instead of generic tools | Match the cost model to the hardware | Match the algorithm to the time budget |

**Connections to the lectures.**
- **Lecture 13:** Paper 20's ESM circuits are exactly the ancilla/CNOT stabilizer measurement circuits, and the Steane code and rotated surface code reappear as test cases.
- **Lecture 14:** Paper 22 is the real-world version of "MWPM is accurate but slow; Union-Find is fast but less accurate" (AFS is the hardware UF decoder it beats). The singleton insight is the fix for the greedy trap, and the 1 µs wall is the timing slide. Paper 20 also decodes its results with PyMatching (MWPM).
- **Lecture 15:** Paper 20/21's mapping-and-routing problems are the same congestion-minimizing engineering as Paper 19's factory layout. Paper 21's qLDPC case study ties to the lecture's industry-architecture slide.

---

## Quick-Fire Glossary

| Term | Meaning |
|---|---|
| **ESM circuit** | Error syndrome measurement circuit: syndrome qubit + controlled-Pauli gates on data qubits, measured to read one stabilizer |
| **Ancilla bridge** | A chain of extra ancilla qubits, prepared in a GHZ state, that extends the syndrome qubit to reach distant data qubits |
| **GHZ state** | Maximally entangled multi-qubit state used to prepare the ancilla bridge while preserving error detection |
| **Code topology mapping** | Stage 1 of QECC-Synth: choose data-qubit placement and ancilla bridges (MaxSAT) |
| **Compatible stabilizers** | Stabilizers whose ancilla bridges share no qubits, so they can run in parallel |
| **MaxSAT** | SAT variant with hard constraints (must hold) and weighted soft constraints (maximize satisfied weight) |
| **Surf-Stitch** | Surface-code-specific bridging heuristic; baseline in Paper 20 |
| **Qubit mapping/routing** | Choosing initial placement and inserting SWAPs so 2Q gates act on adjacent qubits |
| **ISA** | Instruction set architecture: here, the set of native 2Q basis gates (CX, iSWAP, $ZZ(\theta)$…) |
| **Canonical gate $\text{Can}(a,b,c)$** | Unique representative of a 2Q gate's local-equivalence class: $e^{-i\frac\pi2(aXX+bYY+cZZ)}$ |
| **Weyl chamber** | Tetrahedron of all valid canonical coordinates $(a,b,c)$ |
| **Monodromy polytope** | Region of the Weyl chamber reachable with a given number/type of basis gates; gives exact synthesis cost |
| **SWAP mirroring / absorption** | Folding a SWAP into the preceding 2Q gate on the same qubit pair; marginal cost $c_g=\text{COST}(\text{SWAP}\cdot U)-\text{COST}(U)$ |
| **Last mapped layer $L$** | Set of already-routed 2Q gates with no following interaction; candidates for SWAP absorption |
| **Routing overhead** | Routed circuit cost ÷ pre-routed circuit cost |
| **Hamming weight (HW)** | Number of flipped parity bits in a syndrome |
| **RT-MWPM** | Real-time MWPM decoder (decodes within ~1 µs) |
| **Astrea / Astrea-G** | Brute-force (HW ≤ 10) / greedy-pruned hardware MWPM decoders |
| **Predecoder** | Hardware stage that matches easy flipped bits before the main decoder |
| **NSM vs. SM predecoder** | Doesn't modify the syndrome (passes it whole) vs. sends a reduced-HW remainder |
| **Accuracy vs. coverage** | Correctness of predecoder matches vs. how much syndrome complexity it removes |
| **Decoding subgraph** | Subgraph of the decoding graph containing only flipped bits and edges between them |
| **Singleton** | A flipped bit with no flipped neighbors; forces a rare length-$\ge2$ error chain |
| **Isolated pair** | Two flipped bits whose only neighbor is each other; the safest match |
| **Promatch ∥ Astrea-G** | Running both decoders in parallel and taking the better result |

---

## Self-Test Questions

1. Explain why SWAP-based routing is a poor fit for ESM circuits, naming at least two specific problems.
2. How does an ancilla bridge reduce the connectivity requirement of a surface-code stabilizer from degree 4 to degree 3, and why does it still detect the same errors?
3. Why do extra CNOTs from the bridge matter, and how does that justify making "total ancilla bridge size" the Stage 1 soft objective?
4. Using the Steane stabilizers $s_1=X_1X_2X_3X_4$, $s_2=X_2X_4X_5X_6$, $s_3=X_3X_4X_6X_7$, compute the syndrome for a $Z$ error on $q_5$.
5. Two stabilizers $Z_1Z_2$ and $X_1X_2$ share two data qubits. Explain which gate orderings give correct outcomes, using the "even number of anticommuting pairs" rule.
6. Describe how QECC-Synth's heuristic scales to large codes (partitioning, ordering the sub-problems, and integrating the pieces), and explain why only data qubits need SWAPs in the integration layers.
7. Why did the ablation justify solving CNOT count (Stage 1) before depth (Stage 2)? Quote the two thresholds.
8. State the canonical form of a 2Q gate and give the canonical coordinates of CX and SWAP.
9. Using the cost table, compute $c_g$ for absorbing a SWAP into a CX under (a) the CX basis and (b) the $\sqrt{i\text{SWAP}}$ basis. Why does the same circuit lead to different routing decisions?
10. Explain how SWAP mirroring can produce a **negative** marginal cost, with the iSWAP-in-CX-basis example.
11. Write the Canopus heuristic cost function and describe what each of the three terms contributes.
12. State Theorem 1 (canonical gate commutation) and explain why it generalizes CX commutation.
13. List two of the four co-design guidelines from Paper 21 and the evidence behind each.
14. Why is $\text{HW}\le10$ a hard limit for Astrea? Compute the number of perfect matchings for HW = 12.
15. Define a singleton and explain, using the 4-bit chain example, why matching (2,3) is worse than matching (1,2) and (3,4). How does this relate to the greedy trap from Lecture 14?
16. Give the four steps of Promatch in order of risk and explain why steps 2–4 match only one pair at a time.
17. Explain why Promatch ∥ Astrea-G reaches MWPM-level LER even though neither alone does. Which kinds of syndromes does each handle best?
18. Compute Promatch's effective time budget (1 µs minus the Astrea-G comparison cycles at 250 MHz) and compare it to the reported maximum latency at $d=13$.
