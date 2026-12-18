# QEC Study Guide: Decoding & Magic State Generation (Lectures 14-15)

This guide covers **Lecture 14** (Decoding — from flipped checks to a correction, via MWPM and Union-Find) and **Lecture 15** (Magic State Generation and Distillation), plus the two required readings: **Paper 18**, "Reducing T Gates with Unitary Synthesis," and **Paper 19**, "Magic-State Functional Units: Mapping and Scheduling Multi-Level Distillation Circuits." The papers are woven into Part 2 exactly where the lecture itself raises the problem they solve — Paper 18 under "Magic-Aware Compilation," Paper 19 under "Implementing a Magic Factory in Hardware."

---

## Part 1 — Decoding (Lecture 14)

### 1. From Flipped Checks to a Decoding Graph

**1.1 One physical error can flip two checks.** A single physical fault on a data qubit typically violates (flips) its two neighboring stabilizer checks. The lecture's framing: *physical checks → decoding graph*. The two flipped checks are **endpoints** — "the endpoints are what the decoder observes," not the actual fault location itself. The decoder never sees the error directly; it only sees which checks fired.

**1.2 A detection event is a change between rounds, not a raw outcome.** Because checks are measured every QEC cycle, what matters is whether a check's outcome *changed* from the previous round:

$$\text{round 0: } +1 \;\to\; \text{round 1: } +1 \;\to\; \text{round 2: } -1 \;\to\; \text{round 3: } -1$$

The flip happens **between round 1 and round 2** — that transition is the detection event. Formally: **"A detection event marks a change in a check outcome."** This is why decoding graphs track *changes*, not snapshots.

**1.3 The decoder sees a graph, not a syndrome diagram.** Vertices = checks; edges = possible faults. "Dots are detection events. Edges are possible faults." Crucially, **different physical error chains can produce the exact same pair of detection events** — the decoder cannot distinguish between them from the syndrome alone; it can only pick the *most likely* explanation.

**1.4 Why decoding is a matching problem.** Each detection event must either be **paired with another event**, or **connected to a valid boundary** (for codes with a boundary, like a planar surface-code patch, an error chain can run off the edge of the patch rather than terminating at a second defect). This two-event-or-event+boundary structure is exactly what turns decoding into a *matching* problem on a graph.

**1.5 The graph grows into time — the spacetime decoding graph.** Since checks repeat every round, "repeated rounds add a time direction." The resulting decoding graph has two distinct kinds of edges:

| Edge type | Represents |
|---|---|
| **Space-like edge** | A data-qubit fault within a single round |
| **Time-like edge** | A measurement fault — the check's own outcome was misread, so it looks like a flip without a real data error underneath |

A real decoding problem is solved over this full 3D (2D space + 1D time) graph, never a single flat syndrome snapshot.

### 2. Not Every Edge Costs the Same — Building MWPM Weights

**2.1 The weight formula.** "Higher error probability means lower matching weight" — i.e., the decoder should find it *cheap* to explain the syndrome using the error that was statistically more likely to have actually happened:

$$w = \log\left(\frac{1-p}{p}\right)$$

> **Worked example (from the lecture):** $p=10\% \Rightarrow w \approx 2.20$. $p=1\% \Rightarrow w \approx 4.60$. Checking the math: $\ln(0.9/0.1) = \ln(9) \approx 2.197$, and $\ln(0.99/0.01) = \ln(99) \approx 4.595$ — a **rarer** fault ($p=1\%$) costs **more** to use in a matching (weight 4.60) than a more common one ($p=10\%$, weight 2.20). This is the opposite of what intuition about "distance" might suggest — weight tracks *improbability*, not physical length.

**2.2 MWPM's three-step procedure.**

1. **Build pair costs via shortest paths** — for every candidate pair of detection events, find the cheapest (lowest-total-weight) path connecting them through the graph; that shortest-path distance *becomes* the matching edge's weight. ("A graph of possible event pairings — not all pairs are equally expensive.")
2. **Choose pairs by comparing complete matchings, not isolated local choices** — consider every way of pairing up *all* the detected events simultaneously, and pick the one **global** pairing with the lowest total cost.
3. **Convert the chosen matches back into physical paths on the lattice** — the resulting correction is literally the lattice path connecting each matched pair.

> **Worked example (4 events, A/B on top, C/D on bottom):** Three possible complete pairings exist:
> | Pairing | Total weight |
> |---|---|
> | AB + CD | **4** |
> | AC + BD | 10 |
> | AD + BC | 10 |
>
> MWPM selects **AB + CD** — the complete pairing with the smallest total cost — even though AC or AD might individually look like "closer" or more tempting pairs in isolation. **"Compare complete matchings, not isolated local choices"** is the core MWPM principle.

**2.3 Boundary matching.** On a planar surface-code patch, "an unpaired event can match a valid boundary" — a single, otherwise-unmatched detection event can be explained by an error chain that ran off the edge of the patch rather than needing a second defect to pair with. Boundary matching is a required part of real planar surface-code decoding, not an edge case.

### 3. Why Not Just Take the Closest Pair? The Greedy Trap

**3.1 Greedy vs. global — worked counterexample.**

| Strategy | Pairing chosen | Total cost |
|---|---|---|
| **Greedy** (nearest-neighbor) | Takes the cheapest first edge | $1 + 9 = 10$ |
| **Global** (MWPM) | Considers the complete matching | $3 + 3 = 6$ |

> **"The cheapest first edge can force an expensive last edge."** By grabbing the locally cheapest match first (cost 1), greedy strands the remaining two defects with only a very expensive pairing left (cost 9) — total 10. MWPM, by evaluating complete matchings up front, finds a pairing where both edges cost 3 — total 6, strictly better. This is the exact reason MWPM solves a *global* optimization instead of a greedy local rule.

**3.2 A matching can still cause a logical error.** Even a *syndrome-consistent* correction can fail: "The same syndrome can hide a logical error." If the decoder's guessed correction path and the actual physical error path, **together**, connect the two opposite boundaries of the patch, the net effect (actual error + applied correction) is a logical operator — a real logical failure — *even though the decoder's correction perfectly explained every observed check outcome*. **"A correct syndrome explanation can be the wrong logical class."** This is the same zero-syndrome-but-logical-error danger seen with surface codes generally — it's a structural property of finite-distance decoding, not a decoder bug.

### 4. Why Must Decoding Be Fast?

**4.1 The timing constraint.** A new superconducting syndrome round arrives roughly every **1 microsecond**. If decoding one round's worth of syndrome data takes longer than that, the decoder falls behind — "one result may take several rounds of latency" before it's ready, and that backlog compounds every subsequent round unless the decoder's *throughput* (not just its per-round latency) keeps pace.

**4.2 Platform cycle times differ enormously.**

| Platform | Typical cycle time | Notes |
|---|---|---|
| **Superconducting** | **1.1 µs** | measured |
| **Trapped ions** | **10 – 1,000 µs** | highly variable |
| **Neutral atoms** | **4,450 µs** | measured example |

*(The lecture is explicit that these are "published QEC cycle times, not universal hard limits" — they are platform- and experiment-specific, not fixed physical constants.)*

**4.3 Why the clocks differ.** The physical operations underlying each platform directly set its syndrome-generation rate:

| Platform | Why its cycle is what it is |
|---|---|
| Superconducting | Fast gates + fast readout → "go" circuits |
| Trapped ions | Slow gates, ion motion → shuttle + reset overhead |
| Neutral atoms | Rydberg gates + moving atoms/arrays + imaging overhead |

A decoder's required throughput is therefore an **architecture-specific** design constraint, not a universal number — a decoder fast enough for a 4450 µs neutral-atom cycle could be hopelessly slow for a 1.1 µs superconducting cycle.

### 5. Union-Find — A Faster, Local Alternative

**5.1 Motivation.** MWPM optimizes a real matching cost globally; Union-Find (UF) "grows local clusters instead of solving global matching." Framed directly: **MWPM = optimize over matching cost** (global); **Union-Find = cluster-based merge** (local). UF trades some of MWPM's global optimality for dramatically better scaling.

**5.2 The six-step pass.**

| Step | What happens |
|---|---|
| **1. Initialize** | Each detection event starts as its own cluster of size one. **"1 event = odd."** |
| **2. Grow** | Every odd-parity cluster expands outward by one unit along the graph's edges — **all clusters grow in parallel.** |
| **3. Merge & count parity** | Clusters that touch during growth are merged (via a union-find/disjoint-set structure). Parity of a merged cluster = the sum of its defect counts — **a merge can remain odd**; if so, keep growing it. |
| **4. Freeze even clusters** | Once a cluster's defect count becomes **even**, it **stops growing** (it has a self-consistent, resolvable boundary). Clusters still odd keep growing. |
| **5. Build a tree** | Inside each finished (grown) cluster, build a **spanning tree**: remove cycles, keep a spanning forest connecting the cluster's detectors (red = detector, green = added tree edge). |
| **6. Peel the leaves** | Walk the tree from its leaves inward: **keep a correction edge for every leaf whose parity is odd**, then flip that leaf's neighbor's parity, and repeat up the tree. **"Syndrome leaves are odd."** |

> **One complete pass, in order:** *Initialize → Grow → Merge → Freeze → Tree → Peel.*

**5.3 Why this is fast.** Every step above only ever touches a cluster's own local neighborhood, merging via a near-constant-time union-find data structure — there's no global search over all possible complete matchings the way MWPM requires. The cost is that UF's cluster-local decisions are not guaranteed globally optimal, so it is slightly less accurate than MWPM in general.

### 6. MWPM vs. Union-Find — The Real Design Question

**6.1 Side-by-side.**

| | MWPM | Union-Find |
|---|---|---|
| Strategy | **Global** matching over a weighted graph | **Local** cluster growth and merging |
| Accuracy | More accurate in many settings | Somewhat lower, but often still good |
| Speed | Slower (global search) | Can be much faster (near-linear) |
| Picture | Same syndrome, red dots connected by a single global pairing | Same syndrome, red dots grouped into separate green clusters |

**6.2 The real tradeoff.** "One syndrome, many possible error histories." A real decoder architecture has to balance three axes simultaneously — **accuracy, speed, and hardware cost** — and the right balance point depends on the specific QEC platform's cycle time, error rate, and available classical compute. There is no universally "correct" decoder; MWPM and Union-Find sit at different points on that same tradeoff curve.

---

## Part 2 — Magic State Generation & Distillation (Lecture 15)

### 7. Logical Operators Must Be Fault Tolerant

A **logical operator** $U_L$ maps a code's codeword space $C$ onto itself: $U_L : C \to C$, sending $|0_L\rangle \to U_L|0_L\rangle$, $|1_L\rangle \to U_L|1_L\rangle$, and any $|\psi_L\rangle \to U_L|\psi_L\rangle$, all while staying inside $C$. Critically, this mapping must be implemented **fault-tolerantly** — the data must stay protected *during* the operation itself, not just before and after it. This single requirement is what makes "just apply the gate" much harder than it sounds for certain gates.

### 8. Two Routes to Fault-Tolerant Logical Gates — and Why Neither Is Enough Alone

**8.1 Transversal gates.** A transversal gate acts **bitwise** — independently on each physical qubit (or in matched pairs across blocks), with no two-qubit interactions *between* a qubit and a different logical block's qubits. Examples from the lecture: a transversal **CNOT** on the surface code (one physical CNOT per matched pair of physical qubits across two code blocks), and a transversal **H** on the Steane code (independent $H$ gates on each of the Steane code's 7 physical qubits, one at each vertex of its hexagonal 7-qubit geometry). Transversal gates are cheap and automatically fault-tolerant (an error on one physical qubit can't spread to others through the gate itself), but as you'll see in §8.4, no code gets a *complete* universal gate set this way.

**8.2 Lattice surgery.** Instead of acting bitwise, lattice surgery implements logical gates by physically **merging** two code patches into one larger patch (and later **splitting** them back apart). The lecture's example: a lattice-surgery **CNOT** is built from a specific sequence of merge/split operations between two surface-code patches — the mechanics behind this are shown as the standard "foundations of lattice surgery" merge/split diagram. Lattice surgery handles Clifford logic well on codes like the surface code, which don't have many native transversal gates beyond CNOT and a few single-qubit Cliffords.

**8.3 Fault-tolerant gatesets, code by code.**

| QEC Code | Fault-Tolerant (Transversal) Gateset |
|---|---|
| Surface Code | $\{X, Y, Z, H, S, \text{CNOT}\}$ |
| Steane Code | $\{X, Y, Z, H, S, \text{CNOT}\}$ |
| Shor Code | $\{X, Y, Z, H, S, \text{CNOT}\}$ |
| 15-qubit Reed-Muller Code | $\{X, Y, Z, T, \text{CNOT}\}$ |

**Universal Clifford+T gateset (what you actually need):** $\{X, Y, Z, H, S, \text{CNOT}, T\}$.

Notice the pattern: the first three codes all get the Clifford group transversally ($H$, $S$, CNOT) but **not $T$**. The Reed-Muller code is the flip side — it gets $T$ transversally but **not $H$**. No single code in this table has a transversal $\{H, S, \text{CNOT}, T\}$ — i.e., no code here is transversally universal on its own.

**8.4 The Eastin-Knill Theorem.** This pattern isn't a coincidence — it's provably unavoidable:

> **Eastin-Knill Theorem:** *It is mathematically impossible to create a quantum error-correcting code with a universal transversal gateset.*

The lecture's own worked contrast makes this concrete:

| | Surface Code | 15-qubit Reed-Muller Code |
|---|---|---|
| $H$ transversal? | ✅ | ❌ |
| $T$ transversal? | ❌ | ✅ |

Every code faces this exact tradeoff in some form: whichever gates you get "for free" transversally, at least one gate needed for universality (almost always a non-Clifford gate like $T$) will **not** be among them.

### 9. Magic & Teleportation — Applying $T$ Without a Transversal $T$

The lecture poses the obvious follow-up directly: *"So how will we ever achieve quantum computation on surface codes if we can't directly apply a T-gate?"* — Answer: **"MAGIC!!!! (and Teleportation)."**

**9.1 The magic $T$-state.**

$$|T\rangle = \frac{1}{\sqrt2}\left(|0\rangle + e^{i\pi/4}|1\rangle\right) = T|+\rangle$$

This is a specially-prepared single-qubit ancilla state — *not* itself the data qubit — that encodes the effect of a $T$ gate.

**9.2 The $T$-gate teleportation circuit.**

1. Prepare the magic state $|T\rangle$ as an ancilla alongside the data qubit $|\psi\rangle$.
2. CNOT **from** $|T\rangle$ (control) **into** $|\psi\rangle$ (target).
3. Measure the (former) magic-state qubit in the **Z basis**, yielding a classical bit.
4. Classically controlled on that outcome, apply an **S correction** to the data qubit.
5. Output: the data register now holds $T|\psi\rangle$ — labeled in the circuit as **"Fault-Tolerant T gate applied to data."**

**9.3 The catch.** The magic state is **consumed** by this process — every single logical $T$ gate in your algorithm needs a *fresh* $|T\rangle$ ancilla. The lecture immediately asks the obvious next question: *"But how do we prepare this 'magic state'?"* — raw, directly-prepared $|T\rangle$ states on real hardware are far too noisy to use as-is. That's exactly the problem **magic state distillation** solves.

### 10. Magic State Distillation

**10.1 The basic idea.** Many **noisy** copies of $|T\rangle$ go in; fewer, much **cleaner** copies come out:

$$\underbrace{15 \text{ noisy } |T\rangle \text{ states (error} \approx p)}_{\text{input}} \;\longrightarrow\; \boxed{\text{Magic state factory (15-to-1 distillation)}} \;\longrightarrow\; \underbrace{1 \text{ clean state (error} \approx 35p^3)}_{\text{output}}$$

If any internal check fails, the entire batch is **discarded** rather than output — distillation is inherently probabilistic; you only keep the result when the checks say it's clean.

**10.2 Process overview — three key steps.**

1. **Prepare** a concatenated Reed-Muller code in the logical $|+\rangle$ state.
2. **Transversally apply** the (noisy) $T$ gate to that concatenated Reed-Muller code.
3. **Apply corrective measurement and post-select** on the parity measurement results.

**10.3 Interpreting the circuit — nested encoding.** The 15 "logical" qubits feeding the distillation circuit are **themselves each individually encoded in a surface code** — i.e., this is a concatenated-code construction: 15-qubit Reed-Muller code *on top of* individual surface-code patches. A 16th qubit, initialized to $|+\rangle$, is reserved purely to **store the resulting output magic state**.

**10.4 Step 1 in detail — preparing the Reed-Muller $|+\rangle$ state.**

- Prepare $|0_L\rangle_{RM}$: this is a superposition of 15-bit strings where the number of 1s is either **zero or eight** (the specific bitstring structure of the Reed-Muller code's logical zero).
- Apply a logical $CX(|+\rangle, |0_L\rangle_{RM})$ — entangling the dedicated output qubit with the Reed-Muller block — which produces $|+_L\rangle_{RM}$ entangled with that output qubit.
- This step uses the Reed-Muller code's **transversal logical $X$**: $X_L = X_9 X_{10} \cdots X_{15}$ (bitwise $X$ across qubits 9 through 15).

**10.5 Step 2 in detail — "growing" a noisy $|T\rangle$ state, then injecting 15 of them.**

Each of the 15 noisy $T$-injections follows a 3-part "growing" procedure:
1. **Inject** — one qubit is set to (noisy) $|T\rangle$.
2. **Measure stabilizers** — this spreads the injected $T$-state information into the surrounding code.
3. **Grow** — the code distance around that injection is grown, e.g., from distance 3 up to distance 5.

> **Key subtlety called out directly in the lecture:** *"The amber qubit's error is never checked. It becomes a logical error of about $p$, then gets protected."* In other words, the raw injected error isn't actively detected at injection time — it's simply carried forward as a roughly-$p$-sized logical error, which then becomes something the surrounding distillation protocol (not the injection step itself) is responsible for catching.

Each of the 15 injections is itself performed via the same gate-teleportation circuit from §9.2 — this step is literally "apply 15 noisy $T$ gates" via 15 copies of that teleportation circuit.

**10.6 Step 3 in detail — measure, correct, and post-select.**

- Measure the **parity of all 15 Reed-Muller qubits in the X basis**.
  - If the parity is **odd**: output state is $|0\rangle + e^{i\pi/4}(-1)^0|1\rangle = |T\rangle$ — already correct, no correction needed.
  - If the parity is **even**: output state is $|0\rangle + e^{i\pi/4}(-1)^1|1\rangle = Z|T\rangle$ — apply a **Z correction** to fix it back to $|T\rangle$.
- Separately, compute the parity of the code's **four stabilizers**. If **any** stabilizer parity comes back negative, **discard** the output state entirely (a detected error means the whole distillation round failed and must be retried).

### 11. Distillation Metrics — In Theory

| Metric | Formula / Value |
|---|---|
| **Error suppression** | $p_{out} \approx 35\,p_{in}^{3}$ — a **cubic** improvement per round |
| **Space cost** | Footprint = **16 logical qubits** (15 Reed-Muller qubits + 1 output-storage qubit) |
| **Time cost** | Distillation time = **$8d$ QEC cycles** (where $d$ = code distance) |

> **Why cubic suppression matters:** going from $p_{in} = 10^{-3}$ to $p_{out} \approx 35 \times (10^{-3})^3 = 3.5\times10^{-5}$ is already a ~30× improvement in a single round — this is exactly why distillation, despite its heavy resource cost, is worth doing, and why *chaining* multiple rounds (multi-level distillation) can drive error rates down extremely fast at a steep but bounded additional cost.

### 12. A More Space-Efficient Circuit — Litinski's 15-to-1

The 16-logical-qubit Reed-Muller construction above is not the only way to implement 15-to-1 distillation. **Litinski's circuit** (from "A Game of Surface Codes," 2019) achieves the *same* 15-noisy-states-in, 1-distilled-state-out functional mapping using only **5 qubits and 11 $\pi/8$ rotations** — a dramatically leaner footprint for the identical distillation task. This illustrates that *circuit-level* optimization of a distillation protocol (not just the choice of error-correcting code) is itself a meaningful, separate design lever — exactly the theme that Paper 19 (§21) explores in much greater depth for multi-level factories.

---

## Magic & Architecture

### 13. Chips Have Two Kinds of Regions

A NISQ-era chip is modeled simply as a grid of connected physical qubits. A **fault-tolerant surface-code (FTQC) chip**, by contrast, is explicitly partitioned into two functionally distinct zones:

- **Resource Generation Region** — dedicated to producing magic states (running distillation factories).
- **Compute Region** — where the actual algorithm's logical qubits live and interact.

Logical operations move information between (and within) these regions via **lattice surgery merge operations** — physically joining adjacent code patches to implement a logical gate, then splitting them apart again.

### 14. Implementing a Magic Factory in Hardware

The lecture walks through the literal circuit for consuming a magic state to perform a $\pi/8$ rotation (Figure 7: "circuit to perform a π/8 rotation by consuming a magic state"), decomposed as $P^{1/8} = P \cdot (\text{magic-state-consuming correction block}) \cdot P^{1/8}$-style structure. It then shows this translated into an actual **23-step hardware routine** on a small patch of surface-code tiles — a real sequence of lattice-surgery moves (merges, splits, and measurements) that physically consumes four $|m\rangle$ magic-state tiles plus one $|+\rangle$ ancilla tile, moving qubit labels 1–5 around the patch step by step, and ending with an $X/Z$ classical correction. The punchline: **consuming a magic state is itself a nontrivial sequence of physical lattice operations**, not a single instantaneous gate.

### 15. Full Chip Layout — "The Unfortunate Truth"

Two example full-chip layouts, at two different target physical error rates, make the resource imbalance visible directly:

| | (a) $p = 10^{-4}$ | (b) $p = 10^{-3}$ |
|---|---|---|
| Setup | Fast data block + **11** 15-to-1 distillation blocks | Fast data block + **5** 116-to-12 distillation blocks |
| Distillation footprint | Large (orange), surrounding a small central data block (blue) | Even larger — lower physical fidelity needs a bigger distillation apparatus |

In both layouts, the **distillation blocks (orange) occupy dramatically more chip area than the "fast data block" (blue) where the actual algorithm computation happens.** This is the lecture's "unfortunate truth": for realistic near-term error rates, a fault-tolerant chip's physical-qubit budget is dominated by magic-state production infrastructure, not by useful compute qubits.

### 16. The "Real-World" Cost of Magic — A Full Worked Example

**16.1 Space cost.**

| Quantity | Value |
|---|---|
| Target logical error rate (LER) | $10^{-16}$ |
| Physical error rate $P_{phys}$ | $10^{-3}$ |
| Required code distance $d$ | $29$ |
| Physical qubits per surface-code patch | $\approx 2d^2 = 2(29)^2 = 1682$ |
| Surface-code patches per (single-level) factory | $11$ |
| Factories per 2-level factory | $16$ |
| **Total space cost** | $1682 \times 11 \times 16 = \mathbf{296{,}032}$ **physical qubits** |

**16.2 Time cost.**

| Quantity | Value |
|---|---|
| Circuit's total $T$-gate count | $10^{8}$ |
| Distillation time per round | $11d = 11 \times 29 = 319$ QEC cycles |
| Average superconducting QEC cycle time | $\approx 4\,\mu s$ |
| **Total runtime** | $10^{8} \times 319 \times (\text{cycle time}) \approx \mathbf{35.2}$ **hours** |

> **The takeaway isn't the specific numbers** (they're architecture- and algorithm-dependent) — it's the *scale*: nearly 300,000 physical qubits and over a day and a half of wall-clock runtime, dominated almost entirely by magic-state production, for a single moderately-sized fault-tolerant algorithm run. This is exactly why both compilation-level optimization (§17.1, Paper 18) and factory layout/scheduling optimization (Paper 19, §21) are active, high-value research problems rather than solved engineering details.

### 17. Three Strategies for Combating High Distillation Costs

#### 17.1 Magic-Aware Compilation

**(a) Magic-cost-aware gate synthesis.** Don't synthesize rotations in isolation — merge them first.

| Approach | T-count |
|---|---|
| Synthesize each $R_z(\varphi)$, $R_z(\theta)$, $R_z(\lambda)$ separately, then chain the three resulting sequences | **12** |
| Merge all three into a single $U3(\theta,\varphi,\lambda)$ gate, then synthesize *that* directly as one sequence | **4** |

Same net logical operation, **3× fewer T gates** — purely from choosing *when* to synthesize relative to *when* to merge. (This is precisely the problem Paper 18's `trasyn` method, §20, is built to exploit systematically.)

**(b) Efficient magic scheduling.** Even with a fixed T-count, *when* you schedule those T gates relative to your distillation factory's output rate matters:

| Schedule | Pattern | Stalls | Total cycles |
|---|---|---|---|
| **Naive** — run T gates as soon as possible | wait–T–wait–T–wait–T–wait–T–C–C–C–C | **4** | 12 |
| **Magic-aware** — reorder Cliffords to pace T gates to the factory's supply rate | C–T–C–T–C–T–C–T | **0** | 8 |

By interleaving Clifford gates between T gates to match the factory's actual production cadence, the naive schedule's 4 stall cycles disappear entirely — a 1/3 reduction in total circuit time for the exact same gate count.

#### 17.2 Alternative Magic State Generation Methods

**(a) Magic State Cultivation.** Rather than distilling from many noisy copies, grow a single high-fidelity state directly, in three stages:

1. **Stage 1 — Injection:** prepare the initial state in a small $d=3$ color code.
2. **Stage 2 — Cultivation:** gradually grow the fault distance, using a $d=5$ color code.
3. **Stage 3 — Escape!:** rapidly grow the code distance up to a $d=15$ "grafted" code.

After escape, the procedure waits for the decoder to compute a "complementary gap" before the state is considered usable.

**(b) Distill Exotic States — the CCZ Factory.** Rather than building a CCZ (Toffoli-like) gate out of several T gates, distill the CCZ magic state **directly**: three $T_1$-type factory blocks feed into a central CCZ distillation block (overall footprint roughly $6d \times 12d$), producing **1 $|CCZ\rangle$ state** at depth $5.5d$, with a distillation-limited error $\varepsilon \approx 3\times10^{-14}$ and a minimal-distance error $\varepsilon \approx 5\times10^{-11}$. For algorithms with many Toffoli-like operations (common in arithmetic-heavy circuits), this is more resource-efficient than assembling the equivalent operation from individual T gates.

**(c) Catalyzed Rotation Circuits.** A reusable **catalyst** state $Z^\theta|+\rangle$ is passed through a sequence of controlled operations alongside two data states $|\psi_0\rangle$, $|\psi_1\rangle$, applying the *same* rotation $Z^\theta$ to both inputs — $Z^\theta|\psi_0\rangle$ and $Z^\theta|\psi_1\rangle$ — while the catalyst itself comes back out as $Z^\theta|+\rangle$, ready to be reused. The catalyst is never "spent" the way a normal magic state is, so one prepared catalyst can amortize its preparation cost across many rotations.

#### 17.3 Remove Magic Entirely

*("Sponsored by the Puritans of Salem, Massachusetts" — the lecture's own joke about simply banning magic.)*

**(a) Code Switching.** Temporarily switch from one code to a *different* code that happens to support the needed gate transversally, then switch back. The lecture's example relates the 15-qubit Reed-Muller code's stabilizer group $S_{RM} = \langle H_{1X}, H_{1Z}, H_{2Z}\rangle$ to a Hadamard-related code's stabilizer group $S_B = \langle H_{1X}, H_{1Z}, H_{2X}\rangle$ via the transversal Hadamard relation $H^{\otimes 15}$, with both sharing a common 15-qubit quantum-Hamming stabilizer subgroup $S = \langle H_{1X}, H_{1Z}\rangle$ and a joint gauge group $\mathcal{G} = \langle H_{1X}, H_{1Z}, H_{2X}, H_{2Z}\rangle$. Since $(T^\dagger)^{\otimes 15}$ acts as a transversal $T$ on the Reed-Muller code $\mathcal{C}_{RM}$, switching into the RM code to perform $T$ and then switching back (via $H^{\otimes 15}$) to the Hadamard-related code to perform $H$ avoids ever needing a *distilled* magic state for either gate.

**(b) Analog "Fault-Resistant" Rotations (STAR).** Apply an arbitrary rotation $R_Z(\theta)$ **directly**, via "transversal multi-rotation injection" combined with "repeat-until-success teleportation" — injecting the rotation into a surface-code patch and **post-selecting** over just **2–4 syndrome rounds**, rather than running a full many-state distillation protocol. This trades a (small) post-selection failure probability for a much cheaper, more direct way of applying non-Clifford-like rotations.

### 18. The Prevalence of Magic — Real Industry Architectures

Every cited real-world architecture dedicates explicit, separately-labeled hardware regions to magic-state production:

| Architecture | Magic-state-related hardware |
|---|---|
| **Infleqtion's Resource Estimator** | Multiple named surface-code layout strategies (Column, Sandwich s=10/t=20, Sandwich s=15/t=5, Embedded, Movement t=10/t=20) — each explicitly tracking dedicated **T Factory** and **S Factory** regions alongside data and ancilla patches |
| **Iceberg Quantum's QLDPC "Pinnacle" Architecture** | Chip explicitly partitioned into Memory (62kq), Processing Unit (10kq), and a dedicated **Magic Engine (2kq)** region |
| **IBM's "Tour De Gross" Architecture (BB codes)** | Circuit-level diagrams with explicit magic-state injection circuitry (labeled $f_{00}$ injection) feeding the main computation |
| **Q-CTRL's Q-NEXUS Architecture** | QPU modules and QSF modules connected via a quantum bus, with explicitly labeled **Magic State Factory** blocks feeding transfer patches into the compute fabric |

The pattern is universal across hardware modalities and code families: **every serious fault-tolerant architecture proposal sets aside dedicated, clearly-delineated chip real estate purely for magic-state generation.**

### 19. Key Takeaways (Lecture 15, verbatim)

1. Non-Clifford gates are difficult to implement fault-tolerantly on surface codes and require consuming magic states.
2. Magic state distillation uses many noisy magic states to generate a higher-fidelity magic state.
3. Quantum architectures dedicate entire regions of hardware to generating resource states.
4. A lot of current research is going on to reduce the cost of resource state generation.

---

## Paper Spotlights

### 20. Paper 18 — Reducing T Gates with Unitary Synthesis

This paper attacks the **compilation-level** lever from §17.1(a) head-on: given an arbitrary single-qubit unitary (or a decomposable multi-qubit one), how few $T$ gates does it actually need, beyond what naive per-gate synthesis gives you?

**20.1 The method — `trasyn`.** A tensor-network-based synthesis approach, in four steps:
1. **Tensor preparation** — represent the target unitary and candidate Clifford+T decompositions as tensors.
2. **MPS construction** — build a matrix-product-state representation of the search space to keep it tractable.
3. **Sampling** — sample candidate low-T-count circuits from that MPS-structured space.
4. **Post-processing** — refine and verify sampled candidates to the required approximation precision.

**20.2 The $U3$-merging insight.** The paper's core practical observation (also the basis for the lecture's §17.1(a) worked example): many real circuits let you merge multiple adjacent $R_z$/$R_x$ rotations into a *single* $U3$ gate before synthesizing — rather than synthesizing each rotation separately and chaining the results. Concretely:
- Adjacent single-qubit gates can trivially be merged into one $U3$ (e.g., VQE-style hardware-efficient ansätze with adjacent axial rotations).
- Two $R_z$ gates separated by an $H$ gate can also be merged into a $U3$.
- Even gates separated by a CNOT can sometimes be merged, when the intervening rotation **commutes** through the CNOT (e.g., $R_z$ commutes through a CNOT's control qubit, $R_x$ through its target).
- For **QAOA** circuits specifically (quadratic Hamiltonians on 3-regular graphs), this commutation-based merging gives a consistent **40% reduction** in the number of rotations that need to be synthesized at all.
- Across all tested circuits, $U3$-merging alone yields **up to a 2.5× reduction** in the number of rotations needing synthesis, before synthesis quality is even considered.

**20.3 Results — RQ1 (synthesis quality vs. `gridsynth`/`Synthetiq`).** Compared to `gridsynth` (the standard baseline `Rz`-synthesis tool) at a fixed error threshold:
- **Geometric mean $T$-count reduction: 1.38×** (up to **3.5×** in the best cases).
- **Up to 7× reduction in Clifford gate count.**
- `trasyn` is **orders of magnitude faster** than `gridsynth`'s analytical method, typically finishing in seconds.
- Compared to `Synthetiq` (a general arbitrary-unitary synthesizer), `trasyn` reaches **orders of magnitude lower errors**, and is far more reliable — `Synthetiq` fails outright on a large share of test instances and frequently hits the paper's 10-minute time limit without finishing.

**20.4 Results — RQ2 (logical vs. synthesis error tradeoff).** Tighter synthesis precision costs more gates, so there's a genuine tradeoff: `trasyn` clearly **outperforms `gridsynth` at the 0.1 and 0.01 error thresholds** specifically — i.e., it is best suited to the **early fault-tolerant era**, where physical error rates (and therefore the synthesis-error budget the rest of the stack can spare) are relatively loose rather than extremely tight.

**20.5 Results — RQ3 (circuit benchmarks, including QAOA).** Across **187 benchmark circuits** (quantum chemistry, materials simulation, and other FT algorithm categories, plus QAOA), `trasyn` achieves a geometric-mean **$T$-count reduction of 1.39×** (up to 3.5×) over the `gridsynth`-based baseline workflow. For **QAOA** specifically — which benefits from the Section 20.2 commutation-based merging — `trasyn` attains a consistent **1.6× $T$-count improvement**, achieved by commuting $R_x$ gates through CNOTs and merging them with $R_z$ gates. Reported log-infidelity-ratio / log-unitary-distance-ratio and $T$-depth-ratio figures across four benchmark categories (QAOA, Quantum Hamiltonian, Classical Hamiltonian, FT Algorithm) were **1.64 / 1.46 / 1.09 / 1.17** and **1.66 / 1.45 / 1.11 / 1.15** respectively — QAOA benefits the most of the four categories, consistent with its especially favorable rotation-merging structure.

**20.6 Results — RQ4 (application fidelity).** Beyond raw gate counts, `trasyn`'s reductions translate into measurable end-to-end **application fidelity** improvements once realistic logical error rates are factored in — confirming the gate-count wins aren't just a synthesis-time accounting artifact.

**20.7 Results — RQ5 (does post-optimization erase the advantage?).** Running the state-of-the-art $T$-count optimizer **PyZX** on both `trasyn`'s and `gridsynth`'s synthesized circuits narrows the gap somewhat (PyZX reclaims some Clifford-count advantage for `gridsynth`), but **`trasyn`-synthesized circuits still end up with fewer Clifford gates than optimized `gridsynth` circuits**, and PyZX is **unable to reclaim `trasyn`'s $T$-count advantage** at all. Synthesis choice, not post-hoc optimization, is the dominant factor.

> **Why it matters for the lecture's framing:** this paper is a fully worked, measured instance of exactly the "Magic-Aware Compilation" lever from §17.1 — concrete, reproducible evidence that smarter *synthesis* (not just smarter distillation hardware) meaningfully cuts how many magic states a given algorithm actually consumes.

### 21. Paper 19 — Magic-State Functional Units: Mapping and Scheduling

This paper attacks a different lever: given that you're building a Bravyi-Haah-style multi-level distillation factory on a surface-code chip, how do you **lay out and schedule** the circuit to minimize the space-time resources it consumes — independent of which distillation *protocol* you picked?

**21.1 Setup.** Surface-code logical operations are performed via **braids** — topological operations between code patches. The paper works with the Bravyi-Haah $n\to k$ generalization of 15-to-1 distillation (§10 above was the $k=1$ special case), considering both single-level and multi-level (cascaded) factories.

**21.2 Scheduling optimizations.**
- **Gate scheduling** (reordering for commutativity/parallelism) is found to have **limited effectiveness** here: the block-code structure requires checkpoint "barriers" between distillation rounds for error-checking, which caps gate mobility to only a small constant number of gates moved early, regardless of overall circuit size. Barriers do, however, usefully expose each round's *planarity* (each single round's interaction graph is planar; stacking rounds without barriers destroys that planarity), making the circuit easier to map even if it doesn't change the schedule's latency much.
- **Qubit reuse** trades space for time: between rounds, ancilla qubits are measured, error-checked, and reinitialized — a "sharing-after-measurement" **false dependency** resolvable via qubit renaming. Always allocating fresh qubits per round minimizes latency at the cost of more qubits; strategically reusing qubits saves area at some latency cost. The paper finds this tradeoff direction depends on the mapping algorithm used (§21.3).

**21.3 Mapping optimizations.** Three congestion-related heuristics correlate with simulated circuit latency to different degrees:

| Heuristic | Correlation ($r$) with latency |
|---|---|
| Edge distance minimization | $0.601$ |
| Edge density uniformity (spacing) | $-0.625$ |
| Edge crossing minimization | $0.831$ |

Two mapping algorithms are compared:
- **Force-directed (FD) annealing** — a local, physics-inspired method (vertex-vertex attraction toward each vertex's neighborhood centroid, edge-edge repulsion inversely proportional to the square of inter-edge midpoint distance, and a magnetic-dipole-style rotational force — via a 2-coloring of the schedule's degree-≤2 interaction graph — that discourages edge crossings). FD performs very well on small, single-level (planar) factories, and is complemented by **community-structure optimizations** (detecting tightly-connected qubit subsets via k-means clustering and separately repulsing/attracting whole communities) to escape local minima.
- **Recursive graph partitioning (GP)** — a global, min-cut-based technique (recursive bisection with heavy-edge-matching contraction). GP underperforms FD on small single-level circuits, but **scales much better** to large multi-level factories, where the inter-round permutation structure breaks the single-round planarity that FD depends on.
- **Scalability:** FD's per-iteration cost is roughly $O(m)$ for attraction, $O(m^2)$ for repulsion, and $O(n^2)$ for rotation (n = vertices, m = edges) — quadratic terms that bite as circuits grow. GP costs $O((n+m)\log_2 n)$ total via its recursive bisection — asymptotically more favorable at scale.

**21.4 Hierarchical Stitching — the paper's proposed synthesis.** Combines both techniques by exploiting the factory's hierarchical structure:
- **Intra-round optimization:** since modules within one round don't interact with each other, use FD or GP to nearly-optimally embed each module individually, then concatenate them to form the full round's mapping.
- **Inter-round optimization:** separately address the costly "permutation step" between rounds via (1) **qubit reuse and module arrangement** decisions, (2) **port reassignment** — choosing which specific output port of a prior-round module feeds which input of the next round, free to pick whichever minimizes congestion — and (3) **intermediate hop routing**, a Valiant-style routing scheme using randomized or force-directed-annealed intermediate destinations between each output and its next-round input, which the paper shows reduces inter-round permutation latency by **1.3×**.

**21.5 Headline result.** For a capacity-100, two-level distillation factory, **Hierarchical Stitching achieves a 5.64× reduction** in realized space-time (quantum) volume compared to a naive linear mapping without qubit reuse — and it's the only method (of linear mapping, force-directed, graph partitioning, and hierarchical stitching) that stays close to the theoretical critical-path lower bound as factories scale up to multiple levels. Table I from the paper (quantum volumes, in qubit·cycles) shows this concretely at capacity $K=100$, level 2: Hierarchical Stitching reaches $5.93\times10^{6}$, versus $3.34\times10^{7}$ for linear mapping without reuse — roughly the claimed 5.64× gap — while the theoretical critical-path lower bound sits at $2.43\times10^{6}$, showing there's still real headroom even for the best method evaluated.

> **Why it matters for the lecture's framing:** Paper 19 is the concrete, measured version of §14-16 ("Implementing a Magic Factory in Hardware" / "The Real-World Cost of Magic") — it's exactly the layout-and-scheduling engineering that determines whether a 296,032-physical-qubit estimate stays as-is or shrinks by several-fold, entirely independent of which distillation *protocol* (15-to-1, Litinski's variant, CCZ factories, etc.) was chosen in the first place.

---

## Quick-Fire Glossary

| Term | Meaning |
|---|---|
| **Detection event** | A change in a stabilizer check's outcome between consecutive QEC rounds |
| **Spacetime decoding graph** | Decoding graph with space-like edges (data faults) and time-like edges (measurement faults) |
| **MWPM** | Minimum-Weight Perfect Matching — pairs all detection events (or pairs one with a boundary) via the globally lowest-total-weight matching |
| **MWPM edge weight** | $w = \log((1-p)/p)$ — rarer faults get higher weight |
| **Greedy trap** | A nearest-neighbor matching can cost more overall than the true minimum-weight matching (e.g. $1+9=10$ vs. $3+3=6$) |
| **Union-Find (UF) decoder** | Near-linear-time decoder: initialize → grow → merge → freeze → tree → peel |
| **Logical operator $U_L$** | A fault-tolerant map $C \to C$ from a code's codeword space onto itself |
| **Transversal gate** | A gate applied bitwise, independently, across a code's physical qubits |
| **Lattice surgery** | Implementing logical gates via merge/split operations between code patches |
| **Eastin-Knill theorem** | No QEC code has a universal transversal gateset — some needed gate is always non-transversal |
| **Magic state** | A specially prepared ancilla (e.g. $|T\rangle$) consumed via teleportation to implement a non-Clifford gate |
| **$T$-gate teleportation circuit** | CNOT the magic state into the data qubit, measure, apply a classically-controlled $S$ correction |
| **Magic state distillation** | Converts many noisy magic states into fewer, higher-fidelity ones via encode → noisy-apply → measure/post-select |
| **15-to-1 protocol** | Classic Reed-Muller-code-based distillation: 15 noisy $|T\rangle$ in, 1 purified $|T\rangle$ out, $p_{out}\approx 35p_{in}^3$ |
| **Litinski's circuit** | A 5-qubit, 11-rotation circuit implementing the same 15-to-1 functional mapping far more compactly |
| **Resource Generation Region / Compute Region** | The two functional zones of an FTQC chip: magic-state factories vs. algorithm logic |
| **Magic-aware compilation** | Reducing T-count/stalls via smarter gate synthesis (e.g. $U3$ merging) and scheduling (pacing T gates to factory output) |
| **Magic state cultivation** | Growing a high-fidelity magic state directly (injection → cultivation → escape) instead of distilling from noisy copies |
| **CCZ factory** | Distills the Toffoli-like CCZ magic state directly rather than building it from several T gates |
| **Catalyzed rotation circuit** | Reuses a non-consumed "catalyst" resource state across multiple rotation applications |
| **Code switching** | Temporarily switching to a code with a transversal version of the needed gate, then switching back |
| **`trasyn`** | Paper 18's tensor-network-based unitary synthesis method for low-T-count circuit decomposition |
| **Braid** | A topological surface-code operation implementing a logical gate via patch deformation |
| **Force-directed (FD) annealing** | Local, physics-inspired mapping optimization (attraction/repulsion/rotation forces) |
| **Graph partitioning (GP) mapping** | Global, min-cut-based recursive mapping; scales better than FD to large/multi-level circuits |
| **Hierarchical Stitching** | Paper 19's combined intra-round (FD/GP) + inter-round (permutation routing) mapping/scheduling method |
| **Space-time (quantum) volume** | Resource metric = physical qubits (area) × circuit latency (time) |

---

## Self-Test Questions

1. Explain why a detection event is defined as a *change* in a check's outcome between rounds, rather than simply a $-1$ outcome on its own.
2. Write the MWPM edge-weight formula, and compute (or recall) the weight for $p=10\%$ and $p=1\%$. Why does the rarer error get the *higher* weight?
3. Work through the 4-point worked MWPM example (A, B on top; C, D on bottom) and explain why MWPM picks AB+CD over the other two pairings.
4. Construct the greedy-trap counterexample ($1+9=10$ vs. $3+3=6$) and explain in your own words why greedy nearest-neighbor matching can underperform global MWPM.
5. Explain how a decoder's matching can correctly explain every observed check outcome and *still* cause a logical error.
6. List the six steps of the Union-Find decoding algorithm in order, and briefly describe what happens in each.
7. Why is a surface code's distance-5 patch "frozen" in Union-Find once a cluster becomes even, while an odd cluster keeps growing?
8. State the Eastin-Knill theorem, and use the lecture's Surface Code vs. 15-qubit Reed-Muller Code table to explain concretely what it forbids.
9. Walk through the T-gate teleportation circuit step by step, and explain why the magic state is consumed in the process.
10. Outline all three steps of the 15-to-1 magic state distillation protocol, and state its approximate error-suppression formula.
11. In the "Real-World Cost of Magic" worked example, redo the space-cost calculation: with $d=29$ giving ~1682 physical qubits per patch, 11 patches per factory, and 16 factories per 2-level factory, confirm the total of 296,032 physical qubits.
12. Name the two magic-aware compilation techniques from the lecture (gate synthesis and scheduling), and explain the worked T-count-12-vs-4 and stalls-4-vs-0 examples for each.
13. Describe two of the three "alternative magic state generation" methods (cultivation, CCZ factories, catalyzed rotation circuits) in your own words.
14. What does Paper 18's `trasyn` method do differently from `gridsynth`, and what specific T-count/Clifford-count improvements did it show in RQ1?
15. Why does Paper 19 find gate scheduling only marginally effective for reducing distillation-circuit latency, even though the block-code structure is highly modular?
16. Explain how Hierarchical Stitching (Paper 19) combines force-directed annealing and graph partitioning, and why it outperforms either technique alone on multi-level factories.
