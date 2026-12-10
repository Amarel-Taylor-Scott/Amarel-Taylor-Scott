# Taylor Amarel

Founder and Principal Investigator, [Teleion Labs](https://app.teleionlabs.com) (Pennsylvania, USA). Research focuses on containerized AI agent evaluation, multi-document verification, deterministic workflow governance, and adversarial entity resolution. Kaggle Grandmaster ([taylorsamarel](https://www.kaggle.com/taylorsamarel)) and 2025 OpenAI `gpt-oss-20b` Red-Teaming Honorable Mention ([writeup](https://www.kaggle.com/competitions/openai-gpt-oss-20b-red-teaming/writeups/llm-complicity-in-modern-slavery-from-native-blind), [winners](https://www.kaggle.com/competitions/openai-gpt-oss-20b-red-teaming/hackathon-winners)).

Portals: [Benchmarks Portal](https://benchmarks.teleionlabs.com/) | [Portfolio Hub](https://amarel-taylor-scott.github.io/) | [Papers Reading Room](https://benchmarks.teleionlabs.com/papers/) | [Live MatrixBench Explorer](https://app.teleionlabs.com/matrixbench) | [Kaggle Dataset](https://www.kaggle.com/datasets/taylorsamarel/fieldops-matrixbench-v2-open-datasets)

## Flagship repositories

| Repository | Scope | Live surface |
|---|---|---|
| [`matrixbench-5axis-harbor`](https://github.com/Amarel-Taylor-Scott/matrixbench-5axis-harbor) | Harbor `0.20.0` multi-document agent benchmark (30 tasks across five outcome states E0 through E4, Inspect AI and `lm-eval` adapters, offline Docker `29.10.1` isolation traces, recursive PACER-MoE harness). | [benchmarks.teleionlabs.com](https://benchmarks.teleionlabs.com/) · [GitHub Pages](https://amarel-taylor-scott.github.io/matrixbench-5axis-harbor/) |
| [`harbor-audit-shield`](https://github.com/Amarel-Taylor-Scott/harbor-audit-shield) | Zero-dependency MIT Python CLI and GitHub Actions gate enforcing separate verifier containers, `no-network` isolation, read-only workspaces, and zero credential or sealed-holdout leaks (`30/30` pass on MatrixBench v2). | [Docs](https://amarel-taylor-scott.github.io/harbor-audit-shield/) |
| [`teleion-open-engineering-and-safety-datasets`](https://github.com/Amarel-Taylor-Scott/teleion-open-engineering-and-safety-datasets) | 101,896 privacy-audited (zero PII) Apache Parquet rows across 12 datasets plus 7 SHA-256 empirical receipts. | [Kaggle Dataset](https://www.kaggle.com/datasets/taylorsamarel/fieldops-matrixbench-v2-open-datasets) · [Data Card](https://amarel-taylor-scott.github.io/teleion-open-engineering-and-safety-datasets/) |
| [`ai-safety-papers-and-monographs-2026`](https://github.com/Amarel-Taylor-Scott/ai-safety-papers-and-monographs-2026) | Five two-column arXiv-style technical reports (`TR 2026-01` through `TR 2026-05`) and 14 supporting monographs with BibTeX, SHA-256 checksums, and a 72-question convention audit suite. | [Reading Room](https://amarel-taylor-scott.github.io/ai-safety-papers-and-monographs-2026/) · [Mirror](https://benchmarks.teleionlabs.com/papers/) |
| [`Amarel-Taylor-Scott.github.io`](https://github.com/Amarel-Taylor-Scott/Amarel-Taylor-Scott.github.io) | Static ranked research, benchmark, dataset, and publication index. | [amarel-taylor-scott.github.io](https://amarel-taylor-scott.github.io/) |

## Technical reports (`TR 2026-01` through `TR 2026-05`)

All five reports use two-column `STIXGeneral` academic typesetting with formal definitions and propositions, Wilson 95% confidence intervals, exact McNemar tests, and SHA-256 empirical receipts:

| ID | Title and direct PDF | Pages |
|---|---|---:|
| `TR 2026-01` | [FieldOps-MatrixBench v2: Five-Outcome Counterfactual Matrix & Container Isolation](https://benchmarks.teleionlabs.com/FieldOps_MatrixBench_v2_ArXiv_Technical_Report_2026.pdf) | 6 |
| `TR 2026-02` | [When Inference-Time Verification Works and Fails: Recursive PACER-MoE with Deterministic Micro-Experts](https://benchmarks.teleionlabs.com/Recursive_PACER_MoE_Deterministic_Verification_2026.pdf) | 5 |
| `TR 2026-03` | [Degree-Guarded Graph Blocking for Adversarial Entity Resolution: Preventing Commercial-Hub Hairballs](https://benchmarks.teleionlabs.com/Hub_Guarded_Adversarial_Entity_Resolution_2026.pdf) | 4 |
| `TR 2026-04` | [Harbor Audit Shield: Fail-Closed Static and Dynamic Container Isolation Governance](https://benchmarks.teleionlabs.com/Harbor_Audit_Shield_Container_Governance_2026.pdf) | 4 |
| `TR 2026-05` | [Deterministic Cognitive Execution Graphs: Atomic Reasoning Steps, Blocking Checklist Gates, and Six-Supervisor Quorum Governance](https://benchmarks.teleionlabs.com/Deterministic_Cognitive_Execution_Graphs_2026.pdf) | 5 |

## Empirical summary

- **Harbor `0.20.0` pilot (30 tasks, 90 cloud evaluations):** Conjunctive nine-check pass rates were `6/30 (20.0%)` for `gpt-oss-120b`, `5/30 (16.7%)` for `deepseek-v4.1-flash`, and `4/30 (13.3%)` for `gemma-sea-lion-v4-27b-it` despite `30/30 (100.0%)` final-label accuracy on `gemma-sea-lion-v4-27b-it` (`86.7 pp` surface-verdict illusion). Offline Docker `29.10.1` probes verified `6/6` network blocks, `6/6` read-only blocks, `0/6` empty-output passes, and `6/6` reference passes.
- **Shortcut resistance and 50K entity resolution:** Relational de-biasing lowered OOD TF-IDF linear-probe accuracy from `87.45%` to `25.35%` across 10,160 records (`0/129` cross-split entity overlap). On 50,000 synthetic entities (250 commercial hubs, 600 phoenix shell rings), degree-guarded graph blocking raised precision from `0.13%` (175 hairballs) to `100.00%` (0 hairballs) in `6.25 s`.
- **Recursive verification harness and negative controls:** Across 150 paired cloud episodes on five frozen models, PACER-MoE raised strict pass rates by `+6.7` to `+70.0 pp` (exact McNemar `p < 0.0001` on four models; `1.07x` mean passes on `deepseek-v4.1-flash`). Controlled negative ablations report `-1.51 pp` on pre-extracted tabular features and `20.0%–33.3%` collapse across four neural-only architectures under unseen unlinked decoys on a 10-seed Tesla T4 GPU study.

## Open datasets, community directories, and live Edge studios

- **Live Kaggle dataset (101,896 privacy-audited Parquet rows, 12 files):** [fieldops-matrixbench-v2-open-datasets](https://www.kaggle.com/datasets/taylorsamarel/fieldops-matrixbench-v2-open-datasets).
- **Live Cloudflare Edge studios (`app.teleionlabs.com`):** [MatrixBench Explorer](https://app.teleionlabs.com/matrixbench) | [Cognitive Execution Graph Studio](https://app.teleionlabs.com/procedures-graph) | [Corpus Forge](https://app.teleionlabs.com/corpus-forge) | [Field Scenarios](https://app.teleionlabs.com/field-scenarios) | [Rule Kernel](https://app.teleionlabs.com/rules).
- **Active open-source directories:** [`ai-agent-skills-directory`](https://github.com/Amarel-Taylor-Scott/ai-agent-skills-directory) | [`mcp-servers-directory`](https://github.com/Amarel-Taylor-Scott/mcp-servers-directory) | [`document-ai-ocr-directory`](https://github.com/Amarel-Taylor-Scott/document-ai-ocr-directory) | [`ai-agent-tools-directory`](https://github.com/Amarel-Taylor-Scott/ai-agent-tools-directory) | [`ai-voice-agents-directory`](https://github.com/Amarel-Taylor-Scott/ai-voice-agents-directory) | [`ai-browser-agents-directory`](https://github.com/Amarel-Taylor-Scott/ai-browser-agents-directory).

## Cross-account ecosystem and contact

- **[`TaylorAmarelTech`](https://github.com/TaylorAmarelTech):** Production safety corpora and entity-resolution engines, including [`duecare`](https://github.com/TaylorAmarelTech/duecare) (74,640 audited migrant-worker scenarios, 451 statutory rules, 865 legal documents, 74-dimension rubric; [FOR_PEER_REVIEW.md](https://github.com/TaylorAmarelTech/duecare/blob/master/docs/FOR_PEER_REVIEW.md)), [`bq-entity-resolution`](https://github.com/TaylorAmarelTech/bq-entity-resolution), and [`llm-safety-framework`](https://github.com/TaylorAmarelTech/llm-safety-framework).
- **Multi-agent systems and utilities:** Meta AI Developer Hackathon `#4607` ([gallery](https://cerebralvalley.ai/e/meta-ai-developer-hackathon/hackathon/gallery?q=teleion&project=4607), [`ta-amps/teleionlabs-teleion-fabric`](https://github.com/ta-amps/teleionlabs-teleion-fabric)); Hermes Agent Hackathon ([`aidonerightcorp/continuum`](https://github.com/aidonerightcorp/continuum)); standalone evaluation packages [`bad-investigator-multi-hop-benchmark`](https://github.com/Amarel-Taylor-Scott/bad-investigator-multi-hop-benchmark), [`verdictkit`](https://github.com/Amarel-Taylor-Scott/verdictkit), [`diffapply`](https://github.com/Amarel-Taylor-Scott/diffapply), [`bm25lite`](https://github.com/Amarel-Taylor-Scott/bm25lite), and [`chunklib`](https://github.com/Amarel-Taylor-Scott/chunklib).
- **Contact:** `taylor@teleionlabs.com` · `amarel.taylor.s@gmail.com`.
