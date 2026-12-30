# Awesome LLM Sentiment-Aware Recommendation

**58 core studies** · **8 boundary studies** · [Filterable catalog](catalog.csv) · [BibTeX](references.bib) · [Evaluation guide](AUDIT.md) · [Download S1](S1.zip?raw=true)

How do language models turn reviews and conversations into recommendations? This reading list follows an opinion from its first extraction to the explanation a user sees. It also tracks which experiments test the effect of sentiment itself.

Companion to *LLM-based Sentiment-aware Recommender Systems: A Survey of Opinion Modeling, Knowledge Integration, and Evaluation Reliability*. The review covers studies through **31 October 2026**. The core includes 54 peer-reviewed studies and 4 preprints. Each paper appears once under its primary role.

| Start with a question | Role | Studies |
| --- | --- | ---: |
| Which features did a user like or dislike? | [Extraction](#extraction) | 17 |
| How are those opinions stored or updated? | [Representation](#representation) | 14 |
| How does the system choose among candidates? | [Inference](#inference) | 15 |
| How does it justify a recommendation? | [Explanation](#explanation) | 12 |
| Which neighboring approaches fall outside the review? | [Boundary studies](#boundary-studies) | 8 |

## Reading paths

- **Isolate the effect of sentiment.** Compare [DPHCL](https://doi.org/10.1016/j.ins.2026.123525), which perturbs distilled emotion labels in rating prediction, with [CORAL](https://doi.org/10.18653/v1/2025.naacl-long.392), which changes contrastive preference learning and hard negatives together in conversational ranking. The two experiments support different claims.
- **Follow a preference over time.** Start with [UPR](https://doi.org/10.18653/v1/2024.acl-long.753) for editable language profiles, then read [PURE](https://arxiv.org/abs/2502.14541) for sequential profile updates. Check which reviews are available at prediction time.
- **Look for omitted negatives.** Compare the separation of likes and dislikes in [Shimizu et al.](https://doi.org/10.1145/3696410.3714583) with the risk-aware disclosure mechanism in [STRATA](https://doi.org/10.1007/s44443-026-00826-z). An explanation can mention a relevant feature while omitting a drawback.

**Level** describes how a paper represents opinions. **A** encodes explicit sentiment, likes, dislikes or emotions from text. **B** uses structured information such as aspect presence or rating-derived signals. **C** uses descriptive text without explicit polarity. [The audit guide](AUDIT.md) explains how these levels differ from experimental evidence.

Titles link to papers. **Code** links to an associated repository. **Anonymous**, **Partial** and **Preprocessing** qualify the resource. A dash means no code link was recorded in S1. See [link notes](AUDIT.md#code-links) for exceptions. Years follow S1, including the reviewed version of a preprint.

## Extraction

| Year · Venue | Method | Paper | Level | Resources |
| --- | --- | --- | --- | --- |
| 2026 · KAIS | AEFARec | [Enhancing recommender systems with LLM-extracted explicit features](https://doi.org/10.1007/s10115-025-02665-2) | A | [Code](https://github.com/uibe-cmcm/TEFARec) |
| 2026 · KBS | ASER | [Sensory-aware sequential recommendation via review-distilled representations](https://doi.org/10.1016/j.knosys.2026.117071) | A | [Code](https://github.com/ycyoon/sensory-seqrec-release) |
| 2026 · IEEE ICMLT | Cause-Aware-CR | [Cause-Aware Collaborative Ranking: Resolving Rating-Review Dissonance Through LLM-Based Attribution of External Factors](https://doi.org/10.1109/ICMLT69916.2026.11688873) | B | — |
| 2026 · IEEE Access | Choi & Kim | [LLM-Guided Review Condensation for Text-Convolutional Recommendation](https://doi.org/10.1109/access.2026.3719643) | C | — |
| 2026 · Info. Sci. | DPHCL | [Decomposing preferences with a large language model for accurate and interpretable rating prediction](https://doi.org/10.1016/j.ins.2026.123525) | A | — |
| 2026 · ESWA | FSGCN | [Talk with graph: A fuzzy sentiment-aware framework for explainable recommendation](https://doi.org/10.1016/j.eswa.2025.129707) | A | — |
| 2026 · WSDM | HADSF | [HADSF: Aspect Aware Semantic Control for Explainable Recommendation](https://doi.org/10.1145/3773966.3778013) | A | [Code](https://github.com/niez233/HADSF) |
| 2026 · ACM TORS | LLM-ASAR | [LLM-Driven Aspect-Based Semantic Alignment for Review-Based Recommendation](https://doi.org/10.1145/3843223) | C | [Code](https://github.com/HuilinChenJN/LLM-ASAR) |
| 2026 · CAI | LLM-enhanced HGNN | [LLM-Enhanced Hypergraph Learning for Review-Based Cross-Domain Recommendation](https://proceedings.mlr.press/v318/ahmadian26a.html) | A | Reported link unavailable |
| 2026 · JKSUCIS | LRGCL | [LRGCL: LLM-refined graph contrastive learning for review-based recommendation](https://doi.org/10.1007/s44443-026-01221-4) | C | — |
| 2026 · IP&M | POARec | [Fine-grained sequential recommendation with prototype-level individualized opinion adjustment](https://doi.org/10.1016/j.ipm.2026.104908) | A | — |
| 2026 · IP&M | RD-HGCR | [Densifying Knowledge Hypergraphs with LLM-based review distillation for conversational consumer decision support](https://doi.org/10.1016/j.ipm.2026.104919) | C | — |
| 2026 · DSS | TSR-IDCA | [Designing for persuasion: A theory-driven intent-aware explainable social recommendation system](https://doi.org/10.1016/j.dss.2026.114737) | B | — |
| 2025 · ESWA | KLLMs4Rec | [KLLMs4Rec: Knowledge graph-enhanced LLMs sentiment extraction for personalized recommendations](https://doi.org/10.1016/j.eswa.2025.127430) | A | — |
| 2025 · ACM TOIS | SAGCN | [Understanding Before Recommendation: Semantic Aspect-Aware Review Exploitation via Large Language Models](https://doi.org/10.1145/3704999) | B | [Code](https://github.com/HuilinChenJN/LLMSAGCN) |
| 2024 · SIGIR | FineRec | [FineRec: Exploring Fine-grained Sequential Recommendation](https://doi.org/10.1145/3626772.3657761) | A | [Code](https://github.com/Zhang-xiaokun/FineRec) |
| 2023 · arXiv | PT-Aspect | [Prompt Tuning Large Language Models on Personalized Aspect Extraction for Recommendations](https://arxiv.org/abs/2306.01475) | C | — |

## Representation

| Year · Venue | Method | Paper | Level | Resources |
| --- | --- | --- | --- | --- |
| 2026 · Inf. & Manag. | DIGER | [Deciphering user preferences: A large language model-based disentangled graph model for explainable review-based recommendation](https://doi.org/10.1016/j.im.2026.104431) | B | — |
| 2026 · IEEE TCSS | LAMP | [LAMP: LLM-Assisted Attribute Disentanglement With Mixture-of-Experts for Recommendation](https://doi.org/10.1109/tcss.2026.3746296) | A | — |
| 2026 · Egypt. Inform. J. | LIPA | [From reviews to preference profiles: LLM-based transfer for cross-domain recommendation](https://doi.org/10.1016/j.eij.2026.100981) | C | — |
| 2026 · IEEE TCE | MCLR | [Multi-Graph Contrastive Learning With LLM-Empowered Semantic Augmentation for E-Commerce Recommendation](https://doi.org/10.1109/TCE.2025.3606550) | C | — |
| 2026 · LREC | PrePPER | [PrePPER: A Preference Pattern-based Profiling Framework for Explainable Recommendation](https://doi.org/10.63317/45ibtz44yq3h) | A | — |
| 2026 · arXiv | PURE | [LLM-based User Profile Management for Recommender System](https://arxiv.org/abs/2502.14541) | A | — |
| 2026 · Info. Sci. | TriFuse-LightGCN | [Multi-LLM semantic fusion with uncertainty-aware GCNs for personalized recommendation](https://doi.org/10.1016/j.ins.2026.123778) | C | — |
| 2025 · IEEE Access | IGSRec | [Interaction-Grounded Semantic Graph Refinement for LLM-Based Recommendation](https://doi.org/10.1109/access.2025.3631801) | C | [Code](https://github.com/oseoko/IGSRec) |
| 2025 · SIGIR | IRLLRec | [Intent Representation Learning with Large Language Model for Recommendation](https://doi.org/10.1145/3726302.3730011) | A | [Code](https://github.com/wangyu0627/IRLLRec) |
| 2025 · CIKM | PGCS | [Enhancing Recommendation with Reliable Multi-profile Alignment and Collaborative-aware Contrastive Learning](https://doi.org/10.1145/3746252.3761267) | C | — |
| 2024 · ACL | RDRec | [RDRec: Rationale Distillation for LLM-based Recommendation](https://doi.org/10.18653/v1/2024.acl-short.6) | C | [Code](https://github.com/WangXFng/RDRec) |
| 2024 · EMNLP Find. | ReLRec | [Enhancing Large Language Model Based Sequential Recommender Systems with Pseudo Labels Reconstruction](https://doi.org/10.18653/v1/2024.findings-emnlp.423) | C | — |
| 2024 · WWW | RLMRec | [Representation Learning with Large Language Models for Recommendation](https://doi.org/10.1145/3589334.3645458) | C | [Code](https://github.com/HKUDS/RLMRec) |
| 2024 · ACL | UPR | [Transparent and Scrutable Recommendations Using Natural Language User Profiles](https://doi.org/10.18653/v1/2024.acl-long.753) | B | [Code](https://github.com/jeromeramos70/user-profile-recommendation) |

## Inference

| Year · Venue | Method | Paper | Level | Resources |
| --- | --- | --- | --- | --- |
| 2026 · IEEE TCSS | EmotionAware-Music | [Emotion-Aware Conversational Music Recommendation With Multiagent System](https://doi.org/10.1109/TCSS.2025.3599008) | A | — |
| 2026 · ECIR | PULSE | [From What to Why: Thought-Space Recommendation with Small Language Models](https://doi.org/10.1007/978-3-032-21289-4_26) | C | [Anonymous](https://anonymous.4open.science/r/Thinking_PULSE-0FC5/README.md) |
| 2026 · IEEE TKDE | Reason4Rec | [Reason4Rec: Deliberative User Preference Alignment of Large Language Models for Recommendation](https://doi.org/10.1109/TKDE.2026.3699701) | A | [Code](https://github.com/Peter-Fy/Reason4Rec) |
| 2026 · WWW | ScotRec | [ScotRec: Social Chain-of-Thought LLM Reasoning for Recommendation](https://doi.org/10.1145/3774904.3792313) | A | — |
| 2026 · LREC | VIP | [User Profiling for Specification-Sensitive Recommendations with Large Language Model Prompting](https://doi.org/10.63317/5csm2qecy6jh) | A | — |
| 2025 · NAACL | CORAL | [Empowering Retrieval-based Conversational Recommendation with Contrasting User Preferences](https://doi.org/10.18653/v1/2025.naacl-long.392) | A | [Code](https://github.com/kookeej/CORAL) |
| 2025 · ACL Find. | ECPO | [Expectation Confirmation Preference Optimization for Multi-Turn Conversational Recommendation Agent](https://doi.org/10.18653/v1/2025.findings-acl.307) | A | — |
| 2025 · SIGIR | EXP3RT | [Review-driven Personalized Preference Reasoning with Large Language Models for Recommendation](https://doi.org/10.1145/3726302.3730055) | A | [Code](https://github.com/jieyong99/EXP3RT) |
| 2025 · ACM TIST | GA-LLM (Wang et al.) | [LLM-Enhanced User–Item Interactions: Leveraging Edge Information for Optimized Recommendations](https://doi.org/10.1145/3757925) | C | [Code](https://github.com/anord-wang/LLM4REC) |
| 2025 · NAACL Find. | ReasoningRec | [ReasoningRec: Bridging Personalized Recommendations and Human-Interpretable Explanations through LLM Reasoning](https://doi.org/10.18653/v1/2025.findings-naacl.454) | A | [Code](https://github.com/millenniumbismay/reasoningrec) |
| 2025 · arXiv | RevBrowse | [Learning to Shop Like Humans: A Review-driven Retrieval-Augmented Recommendation Framework with LLMs](https://arxiv.org/abs/2509.00698) | A | — |
| 2025 · arXiv | REVLoRA | [Do Reviews Matter for Recommendations in the Era of Large Language Models?](https://arxiv.org/abs/2512.12978) | C | [Preprocessing](https://github.com/zhytk/RAREval-data-processing) |
| 2025 · SIGIR | SEALR | [SEALR: Sequential Emotion-Aware LLM-Based Personalized Recommendation System](https://doi.org/10.1145/3726302.3730249) | A | — |
| 2024 · RecSys | ECR | [Towards Empathetic Conversational Recommender Systems](https://doi.org/10.1145/3640457.3688133) | A | [Code](https://github.com/zxd-octopus/ECR) |
| 2024 · ACL Find. | Rec-SAVER | [Leveraging LLM Reasoning Enhances Personalized Recommender Systems](https://doi.org/10.18653/v1/2024.findings-acl.780) | C | — |

## Explanation

| Year · Venue | Method | Paper | Level | Resources |
| --- | --- | --- | --- | --- |
| 2026 · ESWA | ExpLMGCN | [An explainable multi-modal recommender system integrating graph neural networks and language models](https://doi.org/10.1016/j.eswa.2026.133128) | B | — |
| 2026 · IEEE ICWS | GRamER | [Dual-Purpose Editable Prompts: Correcting Rating-Review Inconsistency for LLM-Based Explainable Recommendation](https://doi.org/10.1109/ICWS72778.2026.00064) | A | — |
| 2026 · IJCNN | REXHA | [Retrieval-Augmented Recommendation Explanation Generation with Hierarchical Aggregation](https://doi.org/10.1109/ijcnn69854.2026.11729395) | C | — |
| 2026 · JKSUCIS | STRATA | [Mitigating selective disclosure in recommender explanations via risk-aware memory and hierarchical planning](https://doi.org/10.1007/s44443-026-00826-z) | A | [Anonymous](https://anonymous.4open.science/r/STRATA-C040) |
| 2025 · WWW | G-Refer | [G-Refer: Graph Retrieval-Augmented Large Language Model for Explainable Recommendation](https://doi.org/10.1145/3696410.3714727) | C | [Code](https://github.com/Yuhan1i/G-Refer) |
| 2025 · KBS | LLM-SRR | [LLM-powered explanations: Unraveling recommendations through subgraph reasoning](https://doi.org/10.1016/j.knosys.2025.114307) | A | — |
| 2025 · ACL | MAPLE | [MAPLE: Enhancing Review Generation with Multi-Aspect Prompt LEarning in Explainable Recommendation](https://doi.org/10.18653/v1/2025.acl-long.1535) | A | [Code](https://github.com/Nana2929/MAPLE) |
| 2025 · ECML PKDD | PGHIS-CPEG | [Hierarchical Interaction Summarization and Contrastive Prompting for Explainable Recommendations](https://doi.org/10.1007/978-3-032-06096-9_28) | C | — |
| 2025 · EMNLP Find. | RefineX | [Enhancing Recommendation Explanations through User-Centric Refinement](https://doi.org/10.18653/v1/2025.findings-emnlp.434) | A | — |
| 2025 · WWW | Shimizu et al. | [Disentangling Likes and Dislikes in Personalized Generative Explainable Recommendation](https://doi.org/10.1145/3696410.3714583) | A | [Code](https://github.com/jchanxtarov/sent-xrec) |
| 2024 · AAAI | LLM2ER-EQR | [Fine-Tuning Large Language Model Based Explainable Recommendation with Explainable Quality Reward](https://doi.org/10.1609/aaai.v38i8.28777) | B | — |
| 2024 · EMNLP Find. | XRec | [XRec: Large Language Models for Explainable Recommendation](https://doi.org/10.18653/v1/2024.findings-emnlp.22) | C | [Code](https://github.com/HKUDS/XRec) |

## Boundary studies

These studies illustrate the inclusion criteria and are excluded from all core counts.

| Year · Venue | Method | Paper | Reason for exclusion | Resources |
| --- | --- | --- | --- | --- |
| 2025 · AAAI | CIER | [Coherency Improved Explainable Recommendation via Large Language Model](https://ojs.aaai.org/index.php/AAAI/article/view/33329) | Rating vectors only | [Code](https://github.com/karrich/CIER) |
| 2025 · ECIR | CUP | [CUP: A Framework for Resource-Efficient Review-Based Recommenders](https://doi.org/10.1007/978-3-031-88711-6_23) | Encoder default, optional LLM variants | [Code](https://github.com/ghazalehnt/CUP) |
| 2025 · ACM TOIS | HF4Rec | [Explainable Recommendation with Simulated Human Feedback](https://doi.org/10.1145/3758091) | Offline reward judge for training | No verified URL |
| 2025 · Procedia CS | Negative Pref. Rec. | [Utilizing Users’ Negative Preferences in LLM-Based Recommendation System](https://doi.org/10.1016/j.procs.2025.09.305) | Ratings only, no review text | — |
| 2025 · WSDM | ReCAFR | [A Contrastive Framework with User, Item and Review Alignment for Recommendation](https://doi.org/10.1145/3701551.3703530) | MiniLM backbone, LLM pilot only | [Code](https://github.com/smufang/ReCAFR) |
| 2024 · CIKM | LoID | [Enhancing Content-based Recommendation via Large Language Model](https://doi.org/10.1145/3627673.3679913) | BERT encoder backbone | [Code](https://github.com/cjx96/LoID) |
| 2024 · IJCNN | Peng et al. | [Uncertainty-Aware Explainable Recommendation with Large Language Models](https://doi.org/10.1109/IJCNN60899.2024.10651104) | User and item IDs only | — |
| 2023 · RecSys | MINT | [Large Language Model Augmented Narrative Driven Recommendations](https://doi.org/10.1145/3604915.3608829) | Synthetic query generation for retriever training | [Partial](https://github.com/iesl/narrative-driven-rec-mint) |

## Using this collection

Use the **BibKey** column to join [catalog.csv](catalog.csv) to [references.bib](references.bib) or the study worksheet in [S1](S1.zip?raw=true). Cite the original studies when discussing their methods or findings. The linked papers, datasets and implementations remain subject to their respective terms.

For corrections, open an issue with the method name, publication link and the specific change. For a coding correction, include a section, table or page reference.
