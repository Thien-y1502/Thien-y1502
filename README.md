<p align="center">
  <a href="https://buiphihung.vercel.app/en">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
      <img alt="Bui Phi Hung — Quantum Systems, Quantum AI, and Cybersecurity Assurance" src="./assets/banner-light.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://buiphihung.vercel.app/en"><img src="https://img.shields.io/badge/Website_%26_Open_Textbooks-buiphihung.vercel.app-0f4c5c?style=flat-square" alt="Website and Open Textbooks"></a>
  <a href="https://buiphihung.vercel.app/downloads/Bui_Phi_Hung_CV_2026_Academic_EN.pdf"><img src="https://img.shields.io/badge/Academic_CV-PDF-1f2937?style=flat-square" alt="Academic CV PDF"></a>
  <a href="https://buiphihung.vercel.app/downloads/Bui_Phi_Hung_CV_2026_Industry_EN.pdf"><img src="https://img.shields.io/badge/Industry_CV-PDF-1f2937?style=flat-square" alt="Industry CV PDF"></a>
  <a href="https://buiphihung.vercel.app/en/qosys"><img src="https://img.shields.io/badge/QOSys-Portal-9a6700?style=flat-square" alt="QOSys Portal"></a>
  <a href="https://www.linkedin.com/in/albertpotter0205/"><img src="https://img.shields.io/badge/LinkedIn-albertpotter0205-0a66c2?style=flat-square" alt="LinkedIn"></a>
  <a href="https://orcid.org/0009-0002-0292-1017"><img src="https://img.shields.io/badge/ORCID-0009--0002--0292--1017-4d7c0f?style=flat-square" alt="ORCID"></a>
  <a href="mailto:phihungktsx@gmail.com"><img src="https://img.shields.io/badge/Email-phihungktsx%40gmail.com-374151?style=flat-square" alt="Email"></a>
</p>

---

Student researcher in the **five-year integrated Talented Engineer Program in Information Security** (B.S. + M.S. track, GPA `3.70/4.00`) at **Posts and Telecommunications Institute of Technology (PTIT), Ho Chi Minh City**, researcher at the **Quantum Intelligence Algorithms Laboratory**, and President of the **PTIT Science & Technology Club (STC)**.

My work connects bare-metal systems engineering with falsification-first scientific verification — from freestanding `no_std` Rust quantum microkernels and 300K diamond NV-center control stacks to published PyPI libraries (`qmemnet`, `bilinear-quantum`, `qverify`, `assurance-lab`) and reproducible physical-QPU evaluations across **Rigetti**, **IonQ**, **Quantum Inspire Tuna-17**, and **Ojanvu Planck 2**.

- **Featured Hardware Validation:** Independent 126-job validation of **Ojanvu Planck 2 (336Q)** featured on [Ojanvu Quantum Labs](https://www.ojanvu.com/research/validations/bui-phi-hung-qosys-planck2-validation/) and cited in the *Planck 2 Technical Whitepaper* (Dec 2026).
- **Peer-Reviewed Output:** Published and accepted papers in **IEEE (I-SMAC 2026)**, **Springer LNNS (IC2IT 2026)**, **Human-Centric Intelligent Systems**, **Machine Learning for Computational Science and Engineering**, and **RTIS 2026**.
- **Open Education:** Four free bilingual open textbooks (38 chapters, 126 sections), interactive browser labs, a 7-link Paper Dissection Workbench, and a 90-entry KaTeX symbol glossary at **[buiphihung.vercel.app/en/learn](https://buiphihung.vercel.app/en/learn)** *(also in [Vietnamese](https://buiphihung.vercel.app/vi/learn))*.

---

## Flagship Systems, Packages & Workshops

| Repository | Stack & License | Verified Technical Scope | Docs / Package |
| :--- | :--- | :--- | :--- |
| **[`qosys`](https://github.com/Thien-y1502/qosys)** | Rust `no_std` · Python<br>`Apache-2.0` | Capability-enforced hybrid classical-quantum microkernel (7 CR3 spaces, 9 CPL3 crates, `148.11×` blocking IPC), formal 7-tuple contract `qosys.exec.v1`, Stim + PyMatching QEC, `5,100` Rigetti/IonQ shots, and `126` Ojanvu Planck 2 live jobs (`12/12` `qosys.qhal.v1`). | [QOSys Portal](https://buiphihung.vercel.app/en/qosys) · [Ojanvu Report](https://www.ojanvu.com/research/validations/bui-phi-hung-qosys-planck2-validation/) |
| **[`VietQPU-OpenControl`](https://github.com/Thien-y1502/VietQPU-OpenControl)** | Python · OpenSCAD · RP2040<br>`Apache-2.0 / CERN-OHL-P` | Open-architecture room-temperature `300K` diamond NV-center QPU & ODMR magnetometer: Stage 0 Spin-1 Lindblad twin (`hardware_executed: false` until Stage 1 benchtop acquisition), `28.5 dB` SNR software Lock-In DSP, `8 ns` RP2040 PIO, and fabrication-ready RS-274X Gerbers. | [Architecture Brief](https://buiphihung.vercel.app/en/projects/vinqpu) |
| **[`qmemnet`](https://github.com/Thien-y1502/qmemnet)** | Python · Qiskit · PyTorch<br>`Apache-2.0` | Tri-modal quantum-memory deep learning, 64Q MPS, 336Q optical compiler, circuit-cutting safeguards, and Qiskit V2 SDK for Ojanvu Planck 2 optical hardware. | [PyPI `v3.0.1`](https://pypi.org/project/qmemnet/) |
| **[`bilinear-quantum`](https://github.com/Thien-y1502/bilinear-quantum)** | Python · PyTorch<br>`BQPLA` (Compiled Wheels) | Dual-mode quantum & structured-algebraic ML library exposing **34 public task APIs** across 6 domains and `bilinear_quantum.nn` layers (Mode A circuit/statevector `≤ 4Q`; Mode B polynomial-time algebraic `≥ 5Q`) with explicit `qpu_validated` reporting. | [PyPI `v5.0.1`](https://pypi.org/project/bilinear-quantum/) · [Guide](https://buiphihung.vercel.app/en/projects/bilinear-quantum) |
| **[`assurance-lab-community`](https://github.com/Thien-y1502/assurance-lab-community)** | Python · Docker<br>`Apache-2.0` | Evidence-to-decision cybersecurity assurance engine with 6 deterministic fail-closed states (`PASS` / `FAIL` / `UNKNOWN` / `EXPIRED` / `CONFLICT` / `NOT_TESTED`), live Docker fault-injection suites, and CISA KEV / Loghub telemetry audits. | [PyPI](https://pypi.org/project/assurance-lab/) · [Assurance Hub](https://buiphihung.vercel.app/en/assurance) |
| **[`research-agent-skills`](https://github.com/Thien-y1502/research-agent-skills)** | Python · Markdown<br>`MIT` · `6 ★` | Sanitized, evidence-first research, experimental reproducibility, and Q1 academic writing agent skills for Codex CLI, Claude Code, Claude.ai, and ChatGPT. | [Paper Workbench](https://buiphihung.vercel.app/en/learn/paper-workbench) |
| **[`qverify`](https://github.com/Thien-y1502/qverify)** | Python<br>`Apache-2.0` | Finite-shot quantum property certification (`TAQV-R`), Dynamic QEM decision certification, risk-limited quantum program testing, and Ojanvu Planck 2 SDK. | [PyPI](https://pypi.org/project/qverify/) |
| **[`ftqc-probabilistic-certification`](https://github.com/Thien-y1502/ftqc-probabilistic-certification)** | Python · LaTeX<br>`MIT` | Symbolic verifier, source data, and core demonstrations for limits and guarantees of logical quantum certification from syndrome data. | [Research Index](https://buiphihung.vercel.app/en/research) |
| **[`pqc-quantum-security-ptit-workshop-2026`](https://github.com/Thien-y1502/pqc-quantum-security-ptit-workshop-2026)** | JavaScript · Python<br>`Workshop Notice` | PTIT HCMC technical workshop (29 Nov 2026): post-quantum cryptography (`ML-KEM`, `ML-DSA`, `SLH-DSA`), Shor/Grover threat demos, reproducible benchmarks, and slides. | [Workshop Page](https://buiphihung.vercel.app/en/resources/pqc-workshop) |

---

## Selected Peer-Reviewed Publications & Hardware Recognition

- **Ojanvu Quantum Labs (Dec 2026):** *Independent Hardware Validation & QOSys Integration on Ojanvu Planck 2 (336Q)* — 126 live provider jobs across 3 waves; diagnosed post-CX marginal collapse (`S = 1.570 ± 0.067`) and live-verified `HYBRID_CIRCUIT_CUTTING` restoration (`S = 2.895 ± 0.069`, `+12.97σ > 2.0`). → [Official Feature](https://www.ojanvu.com/research/validations/bui-phi-hung-qosys-planck2-validation/) · [QOSys Validation Archive](https://github.com/Thien-y1502/qosys/tree/main/reports/ojanvu-planck2-validation)
- **IEEE I-SMAC 2026 (Published):** *FedPUC: Support-Adaptive Perturbed Summary Communication* → [DOI: `10.1109/I-SMAC70384.2026.11747489`](https://doi.org/10.1109/I-SMAC70384.2026.11747489)
- **Springer LNNS · IC2IT 2026 (Published):** *SLOT-GUARD-LRU: A Smoothing and Pressure-Aware LRU-Based Page Replacement Policy for Heterogeneous Slot-Based Caches* → [DOI: `10.1007/978-3-032-28048-0_9`](https://doi.org/10.1007/978-3-032-28048-0_9)
- **Journal Acceptances (Nov 2026):** *A Stochastic Feedback Theory of Human–AI Coevolution* (**Human-Centric Intelligent Systems**) · *Failure Boundaries of a Rigid Wave Prior* (**Machine Learning for Computational Science and Engineering**)
- **Conferences (2026):** 5 accepted papers at **RTIS 2026** (XAI for IDS, Bilinear Malware Detection, Cooperative Multi-Agent Assistance, Ophthalmic XAI) + **ASIANComNet 2026** (*CABLE-MAAL*) · *Best Research Collaboration Award (RTIS/STMeT 2026)*
- **Hardware QPU Reproducibility Under Review:** *Falsification-First Evaluation of Quantum Kernel Suitability* (`145,408` Quantum Inspire Tuna-17 shots, `INS-D-26-12029`) → [`quantum-kernel-falsification-artifact`](https://github.com/Thien-y1502/quantum-kernel-falsification-artifact)

Full publication ledger and CV downloads: **[buiphihung.vercel.app/en/research](https://buiphihung.vercel.app/en/research)** · **[buiphihung.vercel.app/en/cv](https://buiphihung.vercel.app/en/cv)**

---

## Complete Repository Directory (Research vs. Coursework)

Every public repository is indexed below so reviewers, faculty, and engineering teams can distinguish **core systems & peer-reviewed reproducibility artifacts** from **undergraduate coursework and study notes**.

<details>
<summary><strong>Pillar I — Quantum OS, Hardware Control, QEC &amp; Open-System Theory Artifacts (14 repositories)</strong></summary>

| Repository | Focus |
| :--- | :--- |
| [`qpage-symmetry-qec-artifact`](https://github.com/Thien-y1502/qpage-symmetry-qec-artifact) | Stim/PyMatching surface-code calibration tables, N=3..12 typed-orbit Bellman DP, and QFT/QAOA/MSD traces |
| [`leakage-budgeted-qcalib-artifact`](https://github.com/Thien-y1502/leakage-budgeted-qcalib-artifact) | DRAG transmon gate calibration under OU/telegraph drift with Bayesian tracking and leakage-budgeted PPO |
| [`bath-robust-qcontrol-artifact`](https://github.com/Thien-y1502/bath-robust-qcontrol-artifact) | Multi-target HEOM verification (K=12, depth 6) and 2-qubit CZ/CNOT correlated Drude-Lorentz bath confirmation |
| [`amplitude-capped-cptp-artifact`](https://github.com/Thien-y1502/amplitude-capped-cptp-artifact) | Exact feasibility thresholds, minimum-l1 time reallocation, and CPTP stability bounds for impulsive control |
| [`observable-bounds-cptp-artifact`](https://github.com/Thien-y1502/observable-bounds-cptp-artifact) | Matched second-level control histories, degree-three minimax lower bounds, and factorwise CPTP realization proofs |
| [`four-factor-cartan-cptp-artifact`](https://github.com/Thien-y1502/four-factor-cartan-cptp-artifact) | Symbolic Cartan semigroup bridges and exact four-factor GKSL-CPTP realization scripts |
| [`param-amortized-cp-maps-artifact`](https://github.com/Thien-y1502/param-amortized-cp-maps-artifact) | Reproducibility ledgers and vector figures for parameter-amortized CPTP memory-map dynamics |
| [`nonmarkov-memory-bounds-artifact`](https://github.com/Thien-y1502/nonmarkov-memory-bounds-artifact) | Block Hankel spectral memory bounds, ERA/CPTP embeddings, and damped pseudomode obstructions |
| [`causal-qec-memory-cost-artifact`](https://github.com/Thien-y1502/causal-qec-memory-cost-artifact) | Haar isometry stress samples and manifests for exact quantum-memory cost in causal QEC |
| [`coherent-codespace-conv-artifact`](https://github.com/Thien-y1502/coherent-codespace-conv-artifact) | QASM circuits, ideal statevector observations, and restricted X-noise tables for coherent codespace conversion |
| [`matroid-phase-correction-artifact`](https://github.com/Thien-y1502/matroid-phase-correction-artifact) | Circuit reproducibility scripts and evidence tables for coherent regular-matroid phase correction |
| [`repeater-chain-converse-artifact`](https://github.com/Thien-y1502/repeater-chain-converse-artifact) | Policy-independent waiting-time converse bounds and datasets for quantum repeater chains |
| [`quantum-consistency-benchmark-artifact`](https://github.com/Thien-y1502/quantum-consistency-benchmark-artifact) | Five-axis physical consistency benchmark for open quantum dynamics neural surrogates (HEOM, Lindblad, gauge-ring) |
| [`quantumwalk-hitting-certification`](https://github.com/Thien-y1502/quantumwalk-hitting-certification) | Reference implementation for target-dependent hitting-time certification in reversible Markov chains |

</details>

<details>
<summary><strong>Pillar II — Quantum AI, Bilinear ML, Scientific Computing &amp; Comms Artifacts (20 repositories)</strong></summary>

| Repository | Focus |
| :--- | :--- |
| [`quantum-kernel-falsification-artifact`](https://github.com/Thien-y1502/quantum-kernel-falsification-artifact) | 25-seed simulator suite + `145,408` Quantum Inspire Tuna-17 physical QPU shots (`INS-D-26-12029`) |
| [`quantum-utility-survey-artifact`](https://github.com/Thien-y1502/quantum-utility-survey-artifact) | Structured CSV/JSON evidence catalogues across 132 studies, 82 bounded outcomes, and 24 mathematical bridges |
| [`anytime-descent-vqe-artifact`](https://github.com/Thien-y1502/anytime-descent-vqe-artifact) | Simulation parameters and provenance metadata for anytime-valid descent certification in VQE |
| [`gqin-instrument-collision-artifact`](https://github.com/Thien-y1502/gqin-instrument-collision-artifact) | CPU ring-scaling benchmarks (N=6..12) for gauge-covariant quantum instrument networks |
| [`hirotabridge-neural-operator-artifact`](https://github.com/Thien-y1502/hirotabridge-neural-operator-artifact) | R2-reconciled baselines and 5-seed N=256 GPU confirmation across Hirota-NLS and Perturbed KdV PDEs |
| [`sd-hbf-bilinear-vl-artifact`](https://github.com/Thien-y1502/sd-hbf-bilinear-vl-artifact) | Frozen CLASH, SugarCrepe, ARO, and Winoground benchmarks for bilinear vision-language fusion |
| [`bilinear-emotion-qwen3-artifact`](https://github.com/Thien-y1502/bilinear-emotion-qwen3-artifact) | Eight-seed metrics, branch trajectories, and figure pipelines for bilinear emotion adaptation on Qwen3 |
| [`classifier-head-geometry-artifact`](https://github.com/Thien-y1502/classifier-head-geometry-artifact) | Split manifests, `.npz` predictions, and 5-seed analysis of classifier-head geometry in LoRA+ |
| [`An-Energy-Constrained-Invader-Depth-First-Search-Algorithm-for-N-ary-Tree-Traversal`](https://github.com/Thien-y1502/An-Energy-Constrained-Invader-Depth-First-Search-Algorithm-for-N-ary-Tree-Traversal) | Reference C++ implementation, paper, and test cases for Energy-Constrained Invader DFS (IDFS) on N-ary trees |
| [`idfs-contour-forest-artifact`](https://github.com/Thien-y1502/idfs-contour-forest-artifact) | Budgeted multi-tree DFS with contour-fragment interleaving (HiGHS MIP, DFF bounds, SFM-IDFS) |
| [`branch-closure-set-inversion-artifact`](https://github.com/Thien-y1502/branch-closure-set-inversion-artifact) | Branch-closure-certified set inversion across 1D/2D Bratu and Frank-Kamenetskii fold-bifurcation systems |
| [`battery-kinetic-identif-artifact`](https://github.com/Thien-y1502/battery-kinetic-identif-artifact) | Local sensitivity rank, branch admissibility, and OOD battery kinetic recovery ledgers |
| [`thermoelectric-observability-artifact`](https://github.com/Thien-y1502/thermoelectric-observability-artifact) | Thermoelectric current-pair determinant convergence, 40-case OOD recovery, and 177-record teMatDb holdout |
| [`magnetic-nanofluid-crossover-artifact`](https://github.com/Thien-y1502/magnetic-nanofluid-crossover-artifact) | Closure-rescaled magnetic wall-shear crossover diagnostics for a rotating-sphere Cross nanofluid |
| [`C002-cross-ternary-nanofluid-artifact`](https://github.com/Thien-y1502/C002-cross-ternary-nanofluid-artifact) | Public generated-data release for Cross ternary-nanofluid computational study |
| [`matched-moment-sir-artifact`](https://github.com/Thien-y1502/matched-moment-sir-artifact) | Matched-second-moment Local/Gaussian/Laplace spatial SIR under Caputo fractional memory (1D/2D tori) |
| [`epidemic-hospital-bounds-artifact`](https://github.com/Thien-y1502/epidemic-hospital-bounds-artifact) | Wave-level calibrated hospital-capacity verification under partial epidemic observability |
| [`rsma-fnm-qos-artifact`](https://github.com/Thien-y1502/rsma-fnm-qos-artifact) | FNM quantile bounds and scalar RSMA QoS feasibility benchmarks |
| [`quantile-polytope-rsma-artifact`](https://github.com/Thien-y1502/quantile-polytope-rsma-artifact) | Sionna UMi & synthetic channel benchmarks and 5-seed Safe-PPO ablations for RSMA |
| [`oran-uncertainty-steering-artifact`](https://github.com/Thien-y1502/oran-uncertainty-steering-artifact) | Paired seed-block utility contrasts and scenario breakdowns for O-RAN uncertainty steering |

</details>

<details>
<summary><strong>Pillar III — Cybersecurity Assurance &amp; Post-Quantum Cryptography Artifacts (9 repositories)</strong></summary>

| Repository | Focus |
| :--- | :--- |
| [`assurancelab-factorial-artifact`](https://github.com/Thien-y1502/assurancelab-factorial-artifact) | Live 5-container Docker Compose (`SIGKILL` + SQLite recovery + `tc netem`), Walsh-Hadamard attribution (`N=1,920`) |
| [`assurancelab-risk-limited-artifact`](https://github.com/Thien-y1502/assurancelab-risk-limited-artifact) | Risk-limited security assurance with public Loghub / NSL-KDD MNAR telemetry validation |
| [`assurancelab-tvc-artifact`](https://github.com/Thien-y1502/assurancelab-tvc-artifact) | CISA KEV longitudinal benchmark data and two-layer temporal validity contracts |
| [`assurancelab-plan-outcome-artifact`](https://github.com/Thien-y1502/assurancelab-plan-outcome-artifact) | Evidence-bound plan-to-outcome verification in cloud service recovery |
| [`assurancelab-rsap-artifact`](https://github.com/Thien-y1502/assurancelab-rsap-artifact) | Bi-RSAP-ONS: bidirectional risk-sensitive evidence acquisition with anytime-valid assurance decisions |
| [`assurancelab-scpc-artifact`](https://github.com/Thien-y1502/assurancelab-scpc-artifact) | Scope- and conflict-aware semantic crosswalks for cybersecurity requirements with finite verification |
| [`assurancelab-arqa-artifact`](https://github.com/Thien-y1502/assurancelab-arqa-artifact) | ARQA: common-domain quorum coherence across 7-host Loghub audits and a live 5-collector Docker testbed |
| [`pqc-entropy-containment-artifact`](https://github.com/Thien-y1502/pqc-entropy-containment-artifact) | Entropy-containment testing for post-quantum hybrid and dual-KEM implementations |
| [`game2api-pqc-artifact`](https://github.com/Thien-y1502/game2api-pqc-artifact) | Hash-bound trace contracts and provider validation summaries for `ML-KEM` and `ML-DSA` |

</details>

<details>
<summary><strong>Undergraduate Coursework &amp; Open Study Notes — PTIT (5 repositories · Kept Public for Transparency)</strong></summary>

> These repositories are university assignments, practice exercises, and student study checklists kept public for open learning and archival transparency — distinct from the flagship systems and peer-reviewed research artifacts above.

| Repository | Context & Scope |
| :--- | :--- |
| [`fruitshop-team`](https://github.com/Thien-y1502/fruitshop-team) | **[PTIT Coursework · Team]** *Vườn Quả Việt* — Security-by-design Django 5.2 LTS web app for Web & Database Security (runs locally on SQLite) |
| [`web-programming-practice-1`](https://github.com/Thien-y1502/web-programming-practice-1) | **[PTIT Coursework]** Multi-page React + Vite + React Router frontend practice submission ([GitHub Pages demo](https://thien-y1502.github.io/web-programming-practice-1/)) |
| [`Python-DSA-Algorithm-Sourcecode`](https://github.com/Thien-y1502/Python-DSA-Algorithm-Sourcecode) | **[Study Notes]** Python Data Structures & Algorithms reference implementations and practice solutions |
| [`Simlpe-Anomaly-Detector-`](https://github.com/Thien-y1502/Simlpe-Anomaly-Detector-) | **[Learning Exercise]** Simple statistical-threshold (`mean ± σ`) network anomaly detector with Streamlit UI |
| [`OffsecNoteReadme`](https://github.com/Thien-y1502/OffsecNoteReadme) | **[Study Notes]** Defensive-first offensive security checklists (SQLi, XSS, SSRF, SSTI, IDOR, Race Conditions) for authorized labs |

</details>

---

## Open Textbooks & Learning Portal

Everything taught in STC Club seminars and self-study tracks is published freely at **[buiphihung.vercel.app](https://buiphihung.vercel.app/en)**:

- **Four Multi-Part Open Textbooks** (`38` chapters, `126` sections, `84` diagnostic quizzes): Mathematical Foundations, Quantum Systems & Microkernels, Cybersecurity & Red-Team Assurance, and Scientific Paper Reading.
- **Interactive Browser Labs & Tools:** 5 zero-install browser labs, the [7-Link Paper Dissection Workbench](https://buiphihung.vercel.app/en/learn/paper-workbench), and a [90-Entry Bilingual KaTeX Symbol Glossary](https://buiphihung.vercel.app/en/learn/glossary).
- **Open for Collaboration:** Graduate research inquiries, hardware QPU benchmarking, post-quantum cryptography engineering, and systems security R&D — reach out via [phihungktsx@gmail.com](mailto:phihungktsx@gmail.com) or [LinkedIn](https://www.linkedin.com/in/albertpotter0205/).
