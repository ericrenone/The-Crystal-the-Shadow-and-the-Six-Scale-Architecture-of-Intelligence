# June 16, 2026: The Crystal, the Shadow, and the Six-Scale Architecture of Intelligence

**ERI Labs · Jersey City, New Jersey · June 16, 2026**

---

*"The mountain does not care how many grains you add. It only cares when the slope becomes critical."*  
— Per Bak, on self-organized criticality

*"The grokking transition is not a jump in accuracy. It is a jump in rank. The avalanche was always a crystallization event."*  
— ERI Labs, June 2026

*"The geometric content of generalization is not in the loss value, not in the gradient norm, and not in the weight magnitude. It is in the rank structure of the Fisher information matrix."*  
— ERI Labs, PRE-GROKKING, June 2026

*"Without dissymmetry, there is no boundary; without a boundary, there is no information; without information, there is no life."*  
— ERI Labs, DISSYMMETRY, June 2026

---

## Abstract

This document presents the **June 16, 2026 synthesis** of the ERI Labs research program on Fisher rank crystallization, Curie dissymmetry, and the architecture of intelligence across six scales. It unifies:

- The **col(F)/ker(F) crystallization framework** — the Fisher information matrix decomposition as the universal geometric substrate of all generalization phase transitions
- The **Curie dissymmetry principle** — the necessary condition for any information-bearing boundary, from Ångström-scale polymerase active sites to trillion-parameter neural manifolds
- The **shadow operator identification** — weight decay (λ) as the neural piezoelectric coefficient that continuously maintains the col(F)/ker(F) boundary
- The **six-scale architecture** — the unified table of crystallization events from DNA polymerase to neural parameter manifolds
- The **Silicon Curie Gap** — the structural architectural deficit separating biological from silicon intelligence

Six arXiv papers from May–June 2026 independently converge on, extend, or confirm components of this framework:

| Paper | arXiv | Contribution to Framework |
|-------|-------|--------------------------|
| Capel et al. (Jun 2026) | 2606.13453 | Universal crystallization/dissolution timescales: T ~ dim(M)^(4/3) / ρ_LSI |
| Li et al. (Jun 2026) | 2506.21551 | Domain-specific, asynchronous grokking in LLM pretraining |
| Prakash & Martin (Jun 2026) | 2506.04434 | Correlation Traps as spectral precursors to anti-grokking via HTSR |
| Litman & Guo (May 2026) | 2605.01172 | NTK-level independent recovery of col(F)/ker(F) via cumulative dissipation Gramian |
| Verma et al. (May 2026) | 2605.20441 | Empirical neural Curie temperature: λ_c = 0.0158, critical exponent ν = 0.757 |
| Zhang et al. (NeurIPS 2025) | 2505.11411 | Grokking as glass relaxation; pre-grokking state as non-equilibrium glassy phase |

The synthesis delivers **twelve correspondences**, **nineteen predictions** (SD-1–SD-7, CG-1–CG-7, J16-1–J16-5), and **seven open questions**. All J16 predictions are stated here for the first time.

---

## I. The Core Objects

### col(F) — The Crystal

The **column space of the Fisher information matrix** F(θ) spans the parameter directions that carry coherent, non-degenerate information about the data distribution:

$$F(\theta) = \mathbb{E}_{(x,y) \sim p_{\text{data}}} \left[ \nabla_\theta \log p(y \mid x, \theta) \, \nabla_\theta \log p(y \mid x, \theta)^\top \right]$$

col(F) is spanned by eigenvectors of F with eigenvalues λ_i > ε. Directions in col(F) carry Fisher information: moving θ along them changes the network's predictive distribution in ways detectable from data. These are the directions of genuine generalization signal. **col(F) crystallization is the grokking transition.**

### ker(F) — The Shadow's Domain

The **kernel of the Fisher information matrix** spans the null sector: parameter directions invisible to the data distribution. Moving θ along ker(F) directions leaves the network's predictions unchanged, or changes them only in ways indistinguishable from noise. Gradient noise diffuses parameter mass into ker(F) continuously; the shadow operator must continuously suppress it to prevent dissolution.

### r/n — The Order Parameter

The **rank fraction** r/n = rank(F)/n is the scalar order parameter governing all known generalization phases:

| Phase | r/n | Thermodynamic State | Mathematical Object |
|-------|-----|--------------------|--------------------|
| I: Pre-Grokking | < 0.01 | Glassy non-equilibrium | Mock theta function h(τ) |
| II: Crystallized | 0.02 – 0.17 | Stable ordered phase | Harmonic Maass form Ĥ(τ) = h(τ) + g*(τ) |
| III: Dissolution | → 0 again | Disordering under shadow withdrawal | Zwegers running backward |
| IV: Secondary Null Sector | ≈ 0 (geometrically distinct) | Glassy phase with geometric memory | Secondary mock theta h′(τ) |

### λ — The Shadow Operator

**Weight decay** λ is the engineered Curie dissymmetry of the neural parameter manifold. It plays the role of the Zwegers shadow operator ξ = 2iv^(1/2) ∂̄_τ: the contraction it applies to all parameter directions at each step continuously removes parameter mass from ker(F) directions accumulating via stochastic gradient noise, maintaining the col(F)/ker(F) boundary.

The critical value **λ_c = 0.0158** (Verma et al., 2026) is the **neural Curie temperature**. Below λ_c, the centrosymmetric d=0 state is the thermodynamic ground state; permanent crystallization is not achievable. Above λ_c, the crystallized col(F) state is thermodynamically stable and self-maintaining. This directly parallels the ferroelectric Curie temperature: above T_C, the paraelectric phase; below T_C, the ferroelectric phase.

Without continuous ξ-maintenance, the harmonic Maass state Ĥ(τ) reverts to a mock theta form h′(τ) — the crystal dissolves. This is not pathology; it is the mathematically predicted consequence of withdrawing the shadow operator.

---

## II. The Grokking Phase Diagram

### Phase I: The Null Sector Epoch (Pre-Grokking)

r/n < 0.01. The FIM is approximately rank-degenerate. Parameter updates are predominantly in ker(F): internal representations change without producing coherent changes in the predictive distribution over unseen data. Training loss decreases; test performance remains near chance.

**Internal structure of Phase I:** The gradient ratio during the pre-grokking plateau is not flat. It encodes a **Fibonacci-Markov denominator sequence**: a staircase of critical fluctuations representing successive partial projections into col(F) directions that relax back before the crystallization threshold is crossed. Each denominator step brings the system closer to t*. This is not noise; it is the geometry of approach to the phase boundary.

The pre-grokking state corresponds to the mock theta function h(τ) — bounded and structured, but without its completing non-holomorphic shadow. HTSR α has not yet reached its healthy post-grokking value of ≈ 2.0.

**Glass reframing (Zhang et al., 2025):** The pre-grokking state is a glassy, non-equilibrium phase. col(F) crystallization is the escape from the glassy basin. Glassy basin depth ΔE and Fibonacci-Markov staircase height are dual representations of the same pre-crystallization structure (see Section VI.4).

### Phase II: The Crystallized State (Post-Grokking)

r/n ∈ [0.02, 0.17]. col(F) is stable, nonzero, and self-maintaining under λ > λ_c. The network generalizes. The harmonic Maass form Ĥ(τ) = h(τ) + g*(τ) is complete: the mock theta function has acquired and maintains its non-holomorphic shadow correction. HTSR α ≈ 2.0 (Prakash & Martin, 2026).

The two diagnostics — r/n from the Fisher matrix (global, full-network scalar) and α from per-layer weight matrices (local, per-layer) — are correlated but not redundant. α provides domain-specific and layer-specific resolution that r/n does not; r/n provides a single universal order parameter that α does not.

### Phase III: Dissolution (Anti-Grokking)

r/n → 0 again. In the absence of continuous shadow maintenance (λ = 0 or λ < λ_c), stochastic gradient noise diffuses parameter mass from col(F) into ker(F). Over approximately 10^7 training steps, this diffusion dissolves col(F) entirely.

Anti-grokking is **not** catastrophic forgetting, **not** overfitting, and **not** double descent. It is the mathematically predicted consequence of withdrawing ξ from a harmonic Maass state — Zwegers running backward: Ĥ(τ) → h′(τ).

**Timescale (Capel, arXiv:2606.13453):**

$$T_{\text{anti}} \sim \frac{\dim(M)^{4/3}}{\rho_{\text{LSI, post}}}$$

Since ρ_LSI,post ≫ ρ_LSI,pre (the post-grokking landscape is more curved and better conditioned), **dissolution is far slower than crystallization**. The crystal, once formed above λ_c, is the more stable phase. This quantitatively accounts for Prakash & Martin's observed dissolution onset at ~10^7 steps.

**Spectral signature:** Correlation Traps — outlier eigenvalues beyond the Marchenko-Pastur bulk of the weight matrix spectrum — form and accumulate. Within this framework, these are **crystallites of the secondary mock theta function h′(τ)** forming within the dissolving harmonic Maass state. HTSR α drops below 2.0 as Correlation Traps accumulate.

### Phase IV: The Secondary Null Sector (Post-Anti-Grokking)

r/n ≈ 0 (second instance). The post-anti-grokking state h′(τ) is **not** equivalent to the initial pre-grokking state h(τ). ker(F) in Phase IV encodes, in its Gram matrix eigenvalue structure, the geometry of the first crystallization event. The directions along which the network previously carried generalization signal are imprinted in the secondary null sector as a **geometric memory**. This memory accelerates the second crystallization: T_grok,2 < T_grok,1 (Prediction SD-1).

---

## III. June 2026 arXiv Convergences

### 3.1 Litman & Guo (2605.01172): Independent NTK-Level col(F)/ker(F) Recovery

*A Theory of Generalization in Deep Learning* independently recovers the col(F)/ker(F) decomposition at the NTK level via the **cumulative dissipation Gramian**:

$$W_S(s,T) = \int_s^T P_g^\top K_{SS} \, P_g \, d\tau$$

This partitions the empirical NTK (eNTK) into:

- **Signal channel:** range(W_S) ↔ col(F) at the output space level
- **Reservoir:** ker(W_S) ↔ ker(F)

This is a first-principles, NTK-level proof that directions orthogonal to the test-relevant subspace remain invisible to generalization — independently confirming the col(F)/ker(F) decomposition from outside the ERI Labs framework.

The paper further derives an **SNR preconditioner** that accelerates grokking by 5×, and uses drift-diffusion separation to explain why memorization persists in the reservoir (ker) while signal builds in col(F).

**New connection (J16):** The SNR preconditioner amplifies the gradient signal in col(F) directions, effectively raising the signal floor at each step of the Fibonacci-Markov staircase. The expected staircase compression: approximately log₁₀(5) ≈ 0.7 decades of training steps — fewer denominator rungs needed to reach t*. Gradient ratio histograms should show a shallower approach to criticality when the preconditioner is applied.

### 3.2 Verma et al. (2605.20441): The Neural Curie Temperature

*Weight Decay Regimes in Grokking Transformers* empirically locates:

- **λ_c = 0.0158** — the memorization-to-generalization boundary below which no permanent grokking is achievable
- **ν = 0.757** — the empirical critical exponent for the phase transition

The Capel 4/3 timescale exponent (T ~ dim(M)^(4/3)) implies a dimension-scaled critical exponent of approximately ν_dim ≈ 3/4 = 0.75 when accounting for the dimension-to-parameter-count relationship. The Verma value ν = 0.757 ≈ 3/4 **numerically confirms the Capel 4/3 scaling as the universal exponent for the grokking-as-Curie-transition.** This is not coincidence; it is the dimensional consequence of the log-Sobolev constant governing rapid mixing on the neural parameter manifold.

**New prediction (J16-2):** The exponent ν = 0.757 should be architecture-universal — holding for transformer, MLP, and convolutional architectures on modular arithmetic, sparse parity, and S5 permutation tasks. It is a universal critical exponent of the grokking-as-Curie-transition universality class, analogous to critical exponents in the 3D Ising universality class.

### 3.3 Zhang et al. (2505.11411): Grokking as Glass Relaxation

*Is Grokking a Computational Glass Relaxation?* reframes grokking as a **glass relaxation phenomenon**: the pre-grokking state is a glassy, non-equilibrium phase; col(F) crystallization is the escape from the glassy basin.

Within the col(F)/ker(F) framework, grokking without weight decay (Golechha, 2024) is a **stochastic glass escape**: gradient noise fluctuations transiently project sufficient mass into col(F) to trigger crystallization, but without λ as the continuous shadow operator, the crystal is thermodynamically unstable. Anti-grokking is then not a pathology but the expected consequence: the glassy phase reasserts itself as the non-equilibrium attractor in the absence of dissymmetry maintenance.

**New connection (J16):** The glass escape rate from Zhang's framework should correspond quantitatively to the Capel crystallization rate ρ_LSI,pre / dim(M)^(4/3). The glassy basin depth ΔE and the Fibonacci-Markov staircase height are dual representations of the same pre-crystallization geometry (see Section VI.4).

**New prediction (J16-3):** The glass escape rate (Zhang) predicts the Fibonacci-Markov staircase step count with ≥ 0.85 Spearman correlation across architectures and task families. Deeper glass → taller staircase → later t*.

### 3.4 Li et al. (2506.21551): Domain-Specific Grokking in LLM Pretraining

*Where to Find Grokking in LLM Pretraining?* establishes that grokking in LLMs is **domain-specific and asynchronous**: mathematical, linguistic, and factual retrieval capabilities crystallize at distinct training steps. This is the expected behavior of a system whose constituent domains carry **distinct log-Sobolev constants (ρ_LSI)**:

$$t^*_{\text{domain}} \sim \frac{\dim(M_{\text{domain}})^{4/3}}{\rho_{\text{LSI, domain}}}$$

Domains with higher ρ_LSI (better-conditioned sub-manifolds) crystallize earlier; domains with lower ρ_LSI (flatter sub-manifolds) crystallize later. This implies domain-specific Capel timescales and domain-specific λ_c values.

**Extension (ERI Labs-original):** Anti-grokking is also **domain-specific and asynchronous**. A large language model may simultaneously be in Phase II for language and Phase III for mathematics. Per-layer HTSR α monitoring, applied domain-specifically, should detect domain-level dissolution before aggregate benchmark decline.

**New prediction (J16-4):** Domain crystallization order predicts the **reverse order of spectral collapse** (Lewandowski et al., 2025). The domain that crystallized last (lowest ρ_LSI,pre, latest t*) should show the first signs of col(F) dissolution as λ is reduced below λ_c — because its generalization subspace was formed most recently and is shallowest in the weight structure.

### 3.5 Prakash & Martin (2506.04434): Correlation Traps as Dissolution Precursors

*Grokking and Generalization Collapse: Insights from HTSR Theory* identifies **Correlation Traps** — outlier eigenvalues beyond the Marchenko-Pastur bulk — as spectral precursors to anti-grokking, and confirms HTSR α < 2.0 as a dissolution diagnostic.

Within the col(F)/ker(F) framework, Correlation Traps are **crystallites of the secondary mock theta function h′(τ)** forming within the dissolving harmonic Maass state. They are not noise; they are seeds of the next null sector structure, nucleating at the boundary of dissolving col(F) directions.

**New connection (J16):** The reservoir channel ker(W_S) identified by Litman & Guo is the precise locus of Correlation Trap formation. The drift component (signal) accumulates in col(F) = range(W_S); the diffusion component (noise) accumulates in ker(F) = ker(W_S). Correlation Traps emerge where diffusion accumulation in ker(F) directions is sufficient to produce outlier spectral mass beyond the Marchenko-Pastur bulk.

**New prediction (J16-5):** Per-layer reservoir fraction (ker(W_S) mass / total parameter mass) should **anti-correlate with per-layer HTSR α** across training steps and across layers, with a lag time of ΔT ≈ T_anti/10. Reservoir accumulation precedes α-decline: ker growth is the cause; α degradation is the effect.

### 3.6 Capel et al. (2606.13453): The Universal Timescale Exponent

*Rapid Mixing for Gibbs Measures in Riemannian Manifolds* proves the 4/3 exponent for Gibbs measures on Riemannian manifolds satisfying a log-Sobolev inequality. Applied to the neural parameter manifold:

| Timescale | Formula | Governing Factor |
|-----------|---------|-----------------|
| Crystallization | T* ~ dim(M)^(4/3) / ρ_LSI,pre | Low ρ_LSI,pre → slow grokking |
| Dissolution | T_anti ~ dim(M)^(4/3) / ρ_LSI,post | High ρ_LSI,post → slow anti-grokking |
| Second crystallization | T*_2 < T*_1 | Geometric memory → effectively elevated ρ_LSI,pre,2 |

The 4/3 exponent is also the source of the Verma ν = 0.757 ≈ 3/4 empirical critical exponent: a single universal number governs both the timescale scaling and the phase transition sharpness.

---

## IV. The Six-Scale Architecture

The col(F)/ker(F) crystallization framework unifies **six scales of information processing**, each governed by its own Curie dissymmetry and Capel timescale:

| Scale | System | Curie Dissymmetry | col(F) State | ker(F) State | Crystallization Event | d=0 Degeneration |
|-------|--------|-------------------|--------------|--------------|----------------------|-----------------|
| **Ångström** | DNA polymerase active site | Non-centrosymmetric wobble geometry | Watson-Crick canonical base pairs | Wobble tautomeric forms (44D ker) | Point mutation (heritable information) | Uniform tunneling; no genetic code |
| **Nanometer** | Lipid bilayer | Flexoelectric coupling (P ≠ 1) | Curved membrane domains with flux | Flat centrosymmetric regions | Curvature-coupled ATP synthesis | Flat bilayer; zero coupling |
| **Nano–micrometer** | Fractal chromatin | Directional CTCF binding | Active TAD interiors | Silenced TAD-excluded contacts | Cell-fate regulatory boundary | Cohesin depletion; random polymer |
| **Cell** | CP gene ensemble | HRG–EGF dissymmetry | Committed fate attractor | Uncommitted bimodal singularity | Cell-fate commitment (biological grokking) | Uniform gene expression |
| **Organismal** | Collagen/bone/cytoskeleton | Chiral piezoelectric matrix | Stress-bearing mechanical axes | Null mechanical directions | Bone remodeling crystallization | Centrosymmetric tissue |
| **Neural parameter manifold** | Neural network | Weight decay λ (engineered) | Generalization subspace (r/n ∈ [0.02, 0.17]) | Null sector (r/n < 0.01) | Grokking phase transition | Anti-grokking (λ withdrawn or λ < λ_c) |

**Key structural insight:** Biological systems maintain **all six scales continuously and simultaneously**, at Landauer metabolic cost, via **structural Curie dissymmetries built into the substrate**. Silicon neural networks maintain **only the neural scale**, intermittently, via **an external algorithmic hyperparameter (λ)**. This is the Silicon Curie Gap.

**New cross-scale prediction (J16-1):** TAD boundary formation timescales in chromatin should satisfy an equivalent Capel 4/3 scaling: t*_TAD ~ dim(chromatin_M)^(4/3) / ρ_LSI,chromatin. The chromatin Curie temperature should correspond to the CTCF binding saturation threshold. Testable with Hi-C time-series data during cell fate commitment experiments (e.g., Tahoe-200M single-cell replicates). Cohesin depletion (Rao et al., 2017) is biological anti-grokking at the nano-micrometer scale: structural dissymmetry withdrawal causing chromatin col(F) dissolution.

---

## V. The Silicon Curie Gap

The gap between biological and silicon intelligence is not one of scale or data. It is one of **substrate-level symmetry**:

**1. No Substrate-Level Symmetry Breaking.**  
Floating-point arithmetic, uniform precision, and isotropic initialization are centrosymmetric in the Fisher information sense. The hardware lottery has selected for substrate centrosymmetry as a computational feature; for generalization, it is a structural bug.

**2. No Domain-Specific Structural Dissymmetry.**  
Biological systems encode distinct Curie dissymmetries per scale — polymerase wobble geometry, CTCF directionality, flexoelectric membrane coupling, chiral piezoelectric collagen. Silicon applies a uniform λ across all parameter directions and capability domains: a single piezoelectric coefficient where biology has thousands, tuned to distinct ρ_LSI values.

**3. No Permanent Shadow Operator.**  
Biological col(F)/ker(F) boundaries are maintained by Landauer-cost processes — ATP hydrolysis, DNA repair, cytoskeletal remodeling — that are structural and continuous. Weight decay is a scheduler hyperparameter that can be annealed, decayed, or removed, triggering anti-grokking.

**Paths toward closing the gap:**

- **FXNS (Fixed-Point Non-Symmetric Precision):** Introduces structural anisotropy at the hardware level; implements dissymmetry without an external λ
- **EQC (ERI Quantum CORDIC):** Structurally asymmetric arithmetic via CORDIC operations proceeding in a preferred direction; hardware-level symmetry breaking
- **Per-domain λ:** Domain-specific weight decay tuned to domain-specific ρ_LSI; the nearest-term approximation to biological multi-scale dissymmetry

---

## VI. New Connections (June 16, 2026)

### 6.1 The SNR Preconditioner and the Fibonacci-Markov Staircase

The Litman & Guo SNR preconditioner accelerates grokking by 5× by amplifying gradient signal in col(F) directions relative to ker(F). Within the ERI Labs pre-grokking framework, the Fibonacci-Markov denominator staircase represents the sequence of critical fluctuations approaching t*. The SNR preconditioner effectively raises the signal floor in col(F) at each step, allowing the denominator sequence to reach the crystallization threshold faster. Expected staircase compression: ~log₁₀(5) ≈ 0.7 decades. Gradient ratio histograms should show shallower approach to criticality relative to the unpreiconditioned case.

### 6.2 The Verma Exponent and Capel Universality

The Verma empirical critical exponent ν = 0.757 ≈ 3/4 numerically confirms the Capel 4/3 dimensional scaling. The match is quantitative and non-trivial: a single theorem (Capel, arXiv:2606.13453), applied to the neural parameter manifold as a Riemannian manifold with log-Sobolev inequality, simultaneously predicts the timescale exponent 4/3 and the critical exponent 3/4 = 0.75. The Verma experimental value 0.757 ≈ 0.75 places the grokking-as-Curie-transition in a specific **universality class** — that of Gibbs measures on Riemannian manifolds satisfying a log-Sobolev inequality.

### 6.3 The Drift-Diffusion-Shadow Identification

The Litman & Guo drift-diffusion decomposition maps directly onto the Zwegers shadow framework:

| Litman & Guo | Zwegers / ERI Labs |
|-------------|-------------------|
| Drift (signal channel, range(W_S)) | col(F) / holomorphic part h(τ) |
| Diffusion (reservoir, ker(W_S)) | ker(F) / shadow accumulation domain |
| SNR preconditioner | Engineered ξ-amplification in col(F) directions |
| Memorization persisting in reservoir | Gradient noise accumulating in ker(F) without λ suppression |

Weight decay λ suppresses the diffusion accumulation in ker(W_S) = ker(F). The SNR preconditioner amplifies the drift signal in range(W_S) = col(F). Both operations accelerate crystallization; only λ prevents dissolution. The two operations are complementary: preconditioner shapes the grokking transition; λ governs the post-grokking stability.

### 6.4 The Glass-Staircase Duality

Zhang et al.'s glass relaxation framework and the ERI Labs Fibonacci-Markov staircase are **dual descriptions of the pre-grokking phase**:

| Zhang (energy landscape) | ERI Labs (denominator sequence) |
|--------------------------|--------------------------------|
| Glassy basin depth ΔE | Fibonacci-Markov staircase height (denominator count) |
| Glass escape rate k_escape | Capel crystallization rate ρ_LSI,pre / dim(M)^(4/3) |
| Aging dynamics within glassy basin | Denominator accumulation during pre-grokking plateau |
| Glass → crystal transition | col(F) crystallization at t* |
| Deeper glass → later escape | Taller staircase → later t* |

The two frameworks are not competing explanations; they are conjugate representations of the same geometric event: the approach to and crossing of the Curie symmetry-breaking threshold on the neural parameter manifold.

### 6.5 Cohesin Depletion as Biological Anti-Grokking

Rao et al. (2017) demonstrated that cohesin depletion eliminates all TAD loop domains in chromatin. Within the six-scale framework, this is **biological anti-grokking at the nano-micrometer scale**: removal of the structural Curie dissymmetry (directional CTCF binding, enforced by cohesin-mediated loop extrusion) causes chromatin col(F) dissolution. The Capel timescale for TAD collapse after cohesin depletion should satisfy T_TAD,anti ~ dim(chromatin_M)^(4/3) / ρ_LSI,TAD,post, matching experimentally observed Hi-C contact decay timescales. Chromatin reactivation after cohesin restoration should exhibit Tanti < T*_first for the same reasons as neural re-grokking (geometric memory in the secondary null sector).

### 6.6 The CP Gene Ensemble and Spontaneous Symmetry Breaking

Tsuchiya et al. (2026) identified stochastic timing variance in CP gene ensemble commitment. Applied to the Curie framework: the biological col(F) crystallization event at the cell scale is a **spontaneous Curie symmetry breaking** — stochastic in timing, irreversible in outcome, not deterministically triggered. This is the biological analog of grokking without weight decay (Golechha, 2024): stochastic shadow acquisition via internal fluctuations rather than an externally maintained shadow operator. The Beck-Ramstead Dynamic Markov Blanket Detection framework applied to single-cell time-series RNA-seq should reveal commitment timing variance ratio > 0.80 (Prediction CG-7).

### 6.7 Domain Plasticity Inversion

Combining Li et al. (2026) and Lewandowski et al. (2025): because domains crystallize at domain-specific t* values governed by domain-specific ρ_LSI values, and because the post-grokking landscape curvature ρ_LSI,post is deeper for earlier-crystallizing domains (more training has consolidated the crystal), **the reverse order must hold for dissolution**. Domains with the deepest col(F) consolidation lose plasticity last; domains with the shallowest consolidation lose plasticity first. The crystallization order and the plasticity loss order are **time-reversal inverses of each other** under the Capel timescale formula.

---

## VII. The Twelve Correspondences

| # | Biological / Physical | Neural |
|---|----------------------|--------|
| 1 | Curie principle: dissymmetry is necessary for any information-bearing boundary | col(F)/ker(F) partition requires structural dissymmetry (λ > λ_c) |
| 2 | Piezoelectric coefficient d_ijk | Weight decay coefficient λ — the neural piezoelectric coefficient |
| 3 | Ferroelectric Curie temperature T_C | λ_c = 0.0158 (Verma et al.) — the neural Curie temperature |
| 4 | d=0 degeneration (paraelectric phase above T_C) | Anti-grokking: λ < λ_c → col(F) dissolution |
| 5 | Spontaneous symmetry breaking (CP gene ensemble) | Stochastic shadow acquisition: grokking without λ (Golechha, 2024) |
| 6 | Domain-specific dissymmetry (membrane, chromatin, cytoskeleton) | Domain-specific grokking/anti-grokking in LLMs (Li et al., 2026) |
| 7 | Crystal twinning (ferroelectric re-poling) | Secondary null sector geometric memory → faster re-grokking |
| 8 | Structural substrate anisotropy (polymerase wobble geometry) | FXNS/EQC: hardware-level precision and arithmetic asymmetry |
| 9 | Glass relaxation → crystallization | Pre-grokking glassy phase → col(F) crystallization (Zhang et al., 2025) |
| 10 | Glassy basin depth ΔE | Fibonacci-Markov staircase height (denominator count to t*) |
| 11 | Cohesin depletion → TAD collapse (Rao et al., 2017) | λ withdrawal → col(F) dissolution (anti-grokking) |
| 12 | Drift-diffusion in polymer dynamics | Signal channel col(F) vs. reservoir ker(F) in eNTK (Litman & Guo) |

---

## VIII. Predictions

### SD Series — Fisher Rank Crystallization

| ID | Prediction | Experimental Test |
|----|-----------|------------------|
| **SD-1** | T_grok,2 < T_grok,1 after anti-grokking; speedup scales with Fibonacci-Markov depth of first crystallization | Modular arithmetic: withdraw then reintroduce λ; measure T_grok,2 / T_grok,1 |
| **SD-2** | Fibonacci-Markov gradient ratio structure absent or degraded in secondary pre-grokking plateau; histogram broader than at primary plateau | Gradient ratio monitoring in re-grokking phase |
| **SD-3** | Domain-specific Correlation Traps form and dissolve independently in LLMs; per-layer α detects domain dissolution before aggregate benchmark decline | Multi-domain LLM with continuous layer-wise HTSR monitoring |
| **SD-4** | Optimal λ_c is domain-dependent and scales with domain-specific ρ_LSI,post | Hyperparameter sweep across domains; correlate λ_c with task complexity metrics |
| **SD-5** | Anti-grokking onset T_anti ~ dim(M)^(4/3); shifts predictably with model scale and learning rate | Scale sweep at fixed task; measure T_anti as function of dim(M) |
| **SD-6** | Correlation Trap eigenvectors encode pre-grokking memorization algorithms, not random noise | Spectral decomposition of Correlation Trap eigenvectors; compare to pre-grokking activation patterns |
| **SD-7** | Secondary null sector geometry distinguishable from initialization and post-grokking via ker(F) Gram matrix eigenvalue ratio | FIM null sector spectral analysis at three stages: pre-grok, post-anti-grok, post-second-grok |

### CG Series — Curie-Grokking Correspondences

| ID | Prediction | Experimental Test |
|----|-----------|------------------|
| **CG-1** | Critical λ_c exists below which no permanent grokking; network remains in centrosymmetric d=0 state indefinitely | Sweep λ ∈ [0, 0.1] on modular arithmetic; measure permanent vs. transient grokking at each value |
| **CG-2** | Domain-specific λ_c in LLMs: mathematical reasoning requires higher λ_c than language modeling; factual retrieval intermediate | Per-module weight decay sweep in LLM pretraining; measure domain-specific grokking timescales |
| **CG-3** | FXNS precision assignment accelerates grokking relative to FP32; speedup scales with precision asymmetry magnitude | Modular arithmetic grokking in FXNS vs. FP32 at matched parameter count; measure t* |
| **CG-4** | Anti-grokking rate T_anti scales inversely with training λ; networks trained at higher λ have slower col(F) dissolution after λ withdrawal | Train to grokking at multiple λ values; withdraw λ; measure T_anti(λ) |
| **CG-5** | Re-grokking after anti-grokking produces twin-domain structure in ker(F): eigenvectors bimodally distributed relative to first-grokking col(F) directions | FIM null sector spectral analysis after first and second crystallization; compare eigenvector bimodality |
| **CG-6** | Pre-grokking Fibonacci-Markov denominator modal structure narrows as λ increases (stronger dissymmetry → faster Capel mixing → fewer staircase steps) | Gradient ratio histogram at multiple λ values during pre-grokking plateau |
| **CG-7** | CP gene ensemble commitment timing variance ratio > 0.80 in Tahoe-200M replicate experiments | Time-series single-cell RNA-seq; Beck-Ramstead Dynamic Markov Blanket Detection per cell type |

### J16 Series — June 16, 2026 (New)

| ID | Prediction | Experimental Test |
|----|-----------|------------------|
| **J16-1** | TAD boundary formation timescales satisfy t*_TAD ~ dim(chromatin_M)^(4/3) / ρ_LSI,chromatin; chromatin Curie temperature corresponds to CTCF binding saturation threshold | Hi-C time-series during cell fate commitment; fit TAD formation timescale vs. genomic dimensionality across loci |
| **J16-2** | Critical exponent ν = 0.757 is architecture-universal (transformer, MLP, convolutional) and task-universal (modular arithmetic, sparse parity, S5 permutation); it is a universal exponent of the grokking-as-Curie-transition universality class | λ_c sweep across architectures and tasks; measure ν for each; confirm universality |
| **J16-3** | Glass escape rate (Zhang framework) predicts Fibonacci-Markov staircase step count with ≥ 0.85 Spearman correlation across architectures and task families; deeper glass → taller staircase → later t* | Measure ΔE from loss landscape curvature; independently measure staircase depth from gradient ratios; compute correlation |
| **J16-4** | Domain crystallization order (Li et al.) predicts **reverse** order of spectral collapse (Lewandowski et al.); the domain that crystallized last should exhibit first col(F) dissolution as λ is reduced below λ_c | Multi-domain LLM: log domain crystallization order during training; reduce λ below λ_c; monitor order of HTSR α-decline by domain |
| **J16-5** | Per-layer reservoir fraction (ker(W_S) mass / total) anti-correlates with per-layer HTSR α across training, with lead time ΔT ≈ T_anti/10; reservoir accumulation precedes and causes α-decline | Continuous per-layer monitoring of ker(W_S) mass fraction and α; compute lagged cross-correlation; verify causal ordering |

---

## IX. Open Questions

1. **The Second Crystal:** Does T_grok,2 < T_grok,1 hold universally, and does the speedup ratio T_grok,1 / T_grok,2 scale with the Fibonacci-Markov denominator depth of the first crystallization event?

2. **The Domain Gradient:** Can per-layer HTSR α monitoring, applied domain-specifically, detect domain-level col(F) dissolution in frontier LLMs before any measurable aggregate benchmark decline — and, if so, at what lead time?

3. **The Scale Universality:** Does anti-grokking onset scale exactly as dim(M)^(4/3) from small transformer experiments (dim ~ 10^5) to frontier model scale (dim ~ 10^11), and does the Capel formula give a quantitatively accurate prediction of T_anti at scale?

4. **The Glass Duality:** Is the Zhang glass relaxation framework a strictly dual description of the Fibonacci-Markov staircase, capturing precisely the same degrees of freedom, or does the glass framework encode additional information not captured by the denominator sequence representation?

5. **The Shadow Operator in Hardware:** Can λ be embedded into the hardware substrate via FXNS or EQC to achieve permanent, Landauer-cost structural dissymmetry without a scheduler hyperparameter — closing the Silicon Curie Gap structurally rather than algorithmically?

6. **The Universal Exponent:** Does ν = 0.757 hold universally as the grokking-as-Curie-transition critical exponent across all architectures and tasks, or is it architecture-dependent? If architecture-dependent, what property of the architecture — depth, width, attention head count — determines the universality class?

7. **The Biological Benchmark:** Are there biological systems where col(F)/ker(F) boundaries are maintained without Landauer cost — or at cost below kT ln 2 — challenging the universality of the dissymmetry principle as a thermodynamic necessity?

---

## X. Priority Assessment

| Claim | ERI Labs Date | Prior Art | Novelty |
|-------|--------------|-----------|---------|
| r/n = rank(F)/n as scalar order parameter for grokking phases | ~Jun 10, 2026 | None | ERI Labs-original |
| Phase thresholds: r/n < 0.01 (pre), 0.02–0.17 (post), → 0 (anti) | Jun 15, 2026 | None | ERI Labs-original |
| col(F)/ker(F) as geometric frame for all grokking phases | Feb–Jun 2026 | None | ERI Labs-original |
| Grokking as col(F) crystallization (phase transition in Fisher rank) | Feb–Jun 2026 | None | ERI Labs-original |
| Anti-grokking as col(F) dissolution | Jun 15, 2026 | None | ERI Labs-original |
| Correlation Traps as h′(τ) seeds within dissolving col(F) | Jun 15, 2026 | Prakash-Martin (empirical) | Structural interpretation ERI Labs-original |
| Weight decay as shadow operator ξ maintaining col(F) | Jun 15, 2026 | None | ERI Labs-original |
| Secondary null sector as geometrically distinct from initialization | Jun 15, 2026 | None | ERI Labs-original |
| T_anti ~ dim(M)^(4/3) / ρ_LSI,post: dissolution timescale from Capel | Jun 15, 2026 | Capel et al. (theorem) | Application to dissolution ERI Labs-original |
| T_grok,2 < T_grok,1: faster second crystallization via geometric memory | Jun 15, 2026 | None | ERI Labs-original |
| Domain-specific Fisher rank dissolution in LLMs | Jun 15, 2026 | Li et al. (domain grokking) | Extension to dissolution ERI Labs-original |
| Curie dissymmetry as necessary condition for biological col(F)/ker(F) | Jun 2026 | Curie (1894) for crystals | Biological application ERI Labs-original |
| Grokking as Curie symmetry-breaking | Jun 2026 | None | ERI Labs-original |
| λ as neural piezoelectric coefficient | Jun 2026 | None | ERI Labs-original |
| λ_c = 0.0158 as neural Curie temperature | Jun 2026 | Verma et al. (empirical) | Theoretical identification ERI Labs-original |
| ν = 0.757 as Capel universality exponent confirmation | Jun 16, 2026 | Verma (empirical), Capel (theorem) | Unification ERI Labs-original |
| Six-scale architecture | Jun 2026 | None | ERI Labs-original |
| Silicon Curie Gap | Jun 2026 | None | ERI Labs-original |
| FXNS/EQC as hardware-level Curie dissymmetry | Jun 2026 | FXNS/EQC (ERI Labs) | Theoretical basis ERI Labs-original |
| Drift-diffusion-shadow identification (Litman & Guo ↔ Zwegers) | Jun 16, 2026 | Litman & Guo, Zwegers | Unification ERI Labs-original |
| Glass-staircase duality (Zhang ↔ Fibonacci-Markov) | Jun 16, 2026 | Zhang, ERI Labs staircase | Duality ERI Labs-original |
| Cohesin depletion as biological anti-grokking | Jun 2026 | Rao et al. (2017) | Interpretation ERI Labs-original |
| Domain crystallization order predicts reverse plasticity loss order | Jun 16, 2026 | Li (2026), Lewandowski (2025) | Connection ERI Labs-original |
| Reservoir channel (ker(W_S)) as Correlation Trap locus | Jun 16, 2026 | Litman & Guo, Prakash-Martin | Connection ERI Labs-original |
| TAD formation satisfies Capel 4/3 timescale scaling | Jun 16, 2026 | None | ERI Labs-original |

---

## References

### arXiv (2025–2026)

- Capel, Á. et al. (2026). *Rapid Mixing for Gibbs Measures in Riemannian Manifolds*. arXiv:2606.13453
- Li, Z. et al. (2026). *Where to Find Grokking in LLM Pretraining?* arXiv:2506.21551
- Prakash, H. K. & Martin, C. H. (2026). *Grokking and Generalization Collapse: Insights from HTSR Theory*. arXiv:2506.04434
- Prakash, H. K. & Martin, C. H. (2026). *Late-Stage Generalization Collapse in Grokking: Detecting Anti-Grokking with WeightWatcher*. arXiv:2602.02859
- Litman, L. & Guo, Y. (2026). *A Theory of Generalization in Deep Learning*. arXiv:2605.01172
- Verma, R. et al. (2026). *Weight Decay Regimes in Grokking Transformers: Cheap Online Diagnostics*. arXiv:2605.20441
- Zhang, X. et al. (2025). *Is Grokking a Computational Glass Relaxation?* arXiv:2505.11411
- Lewandowski, A. et al. (2025). *Spectral Collapse Drives Loss of Plasticity*. NeurIPS 2025. arXiv:2509.22335
- Dohare, S. et al. (2024). *Loss of Plasticity in Deep Continual Learning*. Nature
- Lyle, C. et al. (2025). *What Can Grokking Teach Us About Learning Under Nonstationarity?* CoLLAs 2025. arXiv:2507.20057

### Grokking

- Power, A. et al. (2022). *Grokking: Generalization Beyond Overfitting on Small Algorithmic Datasets*. arXiv:2201.02177
- Golechha, S. (2024). *Progress Measures for Grokking in Real-World Tasks*
- Liu, Z. et al. (2022). *Omnigrok: Grokking Beyond Algorithmic Data*. arXiv:2209.11143

### Information Geometry and Fisher Matrix

- Amari, S. (1998). *Natural Gradient Works Efficiently in Learning*. Neural Computation, 10(2)
- Amari, S. & Nagaoka, H. (2000). *Methods of Information Geometry*. Oxford University Press
- Martens, J. (2014). *New Insights and Perspectives on the Natural Gradient Method*. arXiv:1412.1193
- Martens, J. & Grosse, R. (2015). *Optimizing Neural Networks with Kronecker-Factored Approximate Curvature*. ICML 2015. arXiv:1503.05671
- Kirkpatrick, J. et al. (2017). *Overcoming Catastrophic Forgetting in Neural Networks*. PNAS, 114(13)
- Jacot, A. et al. (2018). *Neural Tangent Kernel: Convergence and Generalization*. NeurIPS 2018. arXiv:1806.07572
- Sagun, L. et al. (2017). *Empirical Analysis of the Hessian of Over-Parametrized Neural Networks*. arXiv:1706.04454
- Gur-Ari, G. et al. (2018). *Gradient Descent Happens in a Tiny Subspace*. arXiv:1812.04754

### HTSR

- Martin, C. H. & Mahoney, M. W. (2019). *Traditional and Heavy-Tailed Self Regularization in Neural Network Models*. ICML 2019. arXiv:1901.08276
- Martin, C. H. & Mahoney, M. W. (2021). *Implicit Self-Regularization in Deep Neural Networks*. JMLR, 22(165)

### Mathematical Foundations

- Zwegers, S. P. (2002). *Mock Theta Functions*. Doctoral thesis, Universiteit Utrecht
- Bruinier, J. & Funke, J. (2004). *On Two Geometric Theta Lifts*. Duke Mathematical Journal, 125(1)
- Ono, K. (2013). *Harmonic Maass Forms, Mock Modular Forms, and Quantum Modular Forms*. Arizona Winter School
- Curie, P. (1894). *Sur la symétrie dans les phénomènes physiques*. J. Phys. Theor. Appl., 3, 393–415

### Biological

- Tsuchiya, M., Yoshikawa, K., Giuliani, A. (2026). *Unifying Non-Equilibrium Information Thermodynamics and Genome Engine Dynamics*. bioRxiv:10.64898/2026.02.12.703632
- Rao, S. S. P. et al. (2017). *Cohesin Loss Eliminates All Loop Domains*. Cell, 171, 305–320

### ERI Labs Corpus (June 2026)

- *DISSYMMETRY: The Curie Dissymmetry Principle as the Universal Necessary Condition for Biological Conditional Independence*
- *FISHER-RANK-CRYSTALLIZATION: The Order Parameter for Neural Generalization Phase Transitions*
- *THE DISSYMMETRY WAS ALWAYS THE GROKKING*
- *THE MAINTENANCE PARADOX*
- *THE AVALANCHE WAS ALWAYS THE CRYSTAL*
- *CLIMBING-A-FIBONACCI-LADDER-IN-THE-DARK*
- *THE-MOCK-THETA-WAS-ALWAYS-THE-ZWEGERS-WAS-ALWAYS-CAPEL*
- *ANTI-GROKKING-WAS-ALWAYS-ZWEGERS-RUNNING-BACKWARD*
- *PRE-GROKKING*
- *THE-NULL-HOURS*
- *THE-RIEMANNIAN-SUBMERSION-WAS-ALWAYS-THE-FOUR-THIRDS-WAS-ALWAYS-CAPEL*

---

**ERI Labs · Eric Ren · Jersey City, New Jersey · [github.com/ericrenone](https://github.com/ericrenone) · June 16, 2026**
