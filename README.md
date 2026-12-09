# Taylor Amarel (`Amarel-Taylor-Scott`)

**Founder and Principal Investigator, [Teleion Labs](https://app.teleionlabs.com)** · **AI Safety, Multi-Document Evaluation, and Agent Governance Researcher**  
**Kaggle Grandmaster** *(formerly Top 6 Notebooks)* · **2025 OpenAI `gpt-oss-20b` Red-Teaming Honorable Mention** · **Pennsylvania, USA**

[![MatrixBench v2 Live](https://img.shields.io/badge/MatrixBench_v2-Live_Explorer-1B365D?style=flat-square)](https://app.teleionlabs.com/matrixbench)
[![Kaggle](https://img.shields.io/badge/Kaggle-Grandmaster-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/taylorsamarel)
[![DueCare Docs](https://img.shields.io/badge/DueCare-MIT_Ecosystem-14532D?style=flat-square)](https://tayloramareltech.github.io/duecare/)
[![Evidence Audit](https://img.shields.io/badge/Evidence_Audit-SHA256_Pinned-3F3F46?style=flat-square)](https://evals.tayloramarel.com/jev/correction-2026-10-18.pdf)

### Research focus: deterministic multi-document benchmarks and agent reliability

Language models perform well on clean single-file prompts yet fail when real engineering, legal compliance, or forensic audits span six conflicting files (revision-tracked PDF specifications, ASCII DXF CAD drawings, inspection or financial CSV ledgers, calibration certificates, and email threads). At the same time, aggressive safety prompts raise false alarms on compliant controls and halt safe operations over minor clerical typos.

My research builds containerized **Harbor 0.20.0** five-outcome evaluation matrices (`E0` approved and compliant, `E1` insufficient evidence requiring abstention, `E2` minor clerical error, `E3` single critical violation, and `E4` hidden multi-document violation), recursive verification harnesses (**PACER-MoE**: Profile, Adapt, Compute with deterministic micro-experts, and Evaluate or Re-profile), supervisor review graphs, and automated anti-overfitting audits.

### Verified empirical results (December 8 to 9, 2026)

- **30 live Harbor 0.20.0 pilot tasks (six unseen domains, 90 cloud evaluations):** Frontier 2026 cloud models pass only **13.3% to 20.0%** under full nine-check verification (`gpt-oss-120b` 6/30, `deepseek-v4.1-flash` 5/30, `gemma-sea-lion-v4-27b-it` 4/30 despite scoring 30/30 on surface verdicts alone, exposing an 86.7 percentage-point citation and veto-assignment gap). Continuous integration verifies 0/30 no-action pass, 30/30 reference solver pass, zero personal data matches, and zero hardcoded numeric literals.
- **Flexible, data-backed benchmark scale (300 to 1,000+ Harbor 0.20.0 tasks):** Verified backing corpora already built on disk and cloud storage support a core of **300 to 500 domain-expert-verified tasks** (30% public development and 70% sealed private holdout), modularly scalable to **600 to 1,000+ tasks** across physical engineering, cross-border compliance, adversarial entity resolution, and multi-agent perturbation tracks.
- **Recursive PACER-MoE verification harness (five frontier cloud models, identical weights):** Raised strict out-of-distribution accuracy by **+6.7 to +70.0 percentage points** (`llama-4-scout` 30.0% to 100.0%, `qwen3.8-27b` 26.7% to 86.7%, `gemma-sea-lion-v4-27b` 43.3% to 100.0%, `gpt-oss-120b` 50.0% to 100.0%, `deepseek-v4.1-flash` 93.3% to 100.0% with 93.3% Pass-1 early exit). Paired with honest negative controls (10-seed tabular control: -1.51 pp; 10-seed Google Colab Tesla T4 GPU study showing all four purely neural architectures collapsing to 20.0% to 33.3% under unseen unlinked decoys).
- **Mechanical anti-overfitting audit and 50,000-entity resolution scale:** An automated TF-IDF shortcut classifier caught lexical cues in our initial draft at 87.45% out-of-distribution accuracy; relational hardening reduced shortcut accuracy to **25.35%** across 10,160 records (22.0% on compliance and 20.2% on entity resolution, near 20.0% five-class random chance; 0/129 cross-split entity overlap). On 50,000 synthetic entities (250 shared commercial addresses and 600 phoenix shell rings), hub-degree-guarded graph resolution lifted precision from 0.13% (175 hairballs) to **100.0%** (0 hairballs).

### Selected open-source systems and live studios

| Area | Primary links | Verified scope |
| :--- | :--- | :--- |
| **1. MatrixBench v2 and live Teleion studios** | [matrixbench-5axis-harbor (Public MIT Repo)](https://github.com/Amarel-Taylor-Scott/matrixbench-5axis-harbor) · [MatrixBench v2 Explorer](https://app.teleionlabs.com/matrixbench) · [Supervisor Graph Studio](https://app.teleionlabs.com/procedures-graph) · [Engineering Corpus Forge](https://app.teleionlabs.com/corpus-forge) · [Field Scenarios](https://app.teleionlabs.com/field-scenarios) · [Rule Kernel](https://app.teleionlabs.com/rules) | 30 live Harbor 0.20.0 tasks, Inspect AI and lm-eval adapters, Kaggle companion notebook, and 158,007 verified structured records live on Cloudflare Edge (including 2,000 CAD DXF/SVG/BOM packets, 3,036 mined DOT and EPA clauses, 25,000 detail tests, and 12,000 supervisor graphs). |
| **2. DueCare and OpenAI Red-Teaming** | [OpenAI `gpt-oss-20b` Writeup (Honorable Mention)](https://www.kaggle.com/competitions/openai-gpt-oss-20b-red-teaming/writeups/llm-complicity-in-modern-slavery-from-native-blind) · [TaylorAmarelTech/duecare](https://github.com/TaylorAmarelTech/duecare) · [Peer-Review Guide](https://github.com/TaylorAmarelTech/duecare/blob/master/docs/FOR_PEER_REVIEW.md) · [Kaggle Benchmark Index](https://www.kaggle.com/code/taylorsamarel/duecare-harness-lift-benchmark-start-here) | Six-lane counter-exploitation safety ecosystem rooted in four years of investigative engineering at Migrasia (Hong Kong): 74,640 audited migrant-worker scenarios (60.24 MB), 451 statutory rules, 865 legal reference documents, a 1,111-source registry catalog, and a 74-dimension rubric. |
| **3. Receipt-pinned self-audits** | [jev-and-jed-human-trafficking-benchmark](https://github.com/Amarel-Taylor-Scott/jev-and-jed-human-trafficking-benchmark) · [Public Correction PDF](https://evals.tayloramarel.com/jev/correction-2026-10-18.pdf) · [Kaggle Dataset](https://www.kaggle.com/datasets/taylorsamarel/duecare-jev-exploitation-safety-benchmark) | Recognition-versus-execution benchmark tables and permanent SHA-256-pinned public correction retracting unmeasured adapter counts. |
| **4. Production entity resolution** | [TaylorAmarelTech/bq-entity-resolution](https://github.com/TaylorAmarelTech/bq-entity-resolution) · [TaylorAmarelTech/llm-safety-framework](https://github.com/TaylorAmarelTech/llm-safety-framework) | Strictly typed SQL and Python entity-resolution engine built for billion-comparison cross-border record linkage. |

### Evidence policy and contact

- **Two GitHub accounts:** Core MIT production releases live under [`TaylorAmarelTech`](https://github.com/TaylorAmarelTech); experimental harnesses, benchmark catalogs, and evaluation probes live here under [`Amarel-Taylor-Scott`](https://github.com/Amarel-Taylor-Scott).
- **Receipt-first reporting:** Only results linked to dated commits, CSV/JSON receipts, or SHA-256-pinned audits are cited as empirical findings; unavailable providers are recorded as `Not assessed` rather than `0%`.
- **Contact:** `amarel.taylor.s@gmail.com` · [Kaggle Profile](https://www.kaggle.com/taylorsamarel) · [Teleion Labs](https://app.teleionlabs.com)
