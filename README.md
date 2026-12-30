# Awesome LLM Sentiment-Aware Recommendation

**60 core studies** · **8 boundary studies** · [Browse the catalog](catalog.csv) · [BibTeX](references.bib) · [Evaluation guide](AUDIT.md) · [Download S1](S1.zip?raw=true)

Companion to *Opinion and Sentiment Modeling in LLM-Based Recommendation: A Survey*. The review covers work through **31 October 2026**, including 56 peer-reviewed studies and four preprints in the core set.

## Find a paper by its role

| Survey | Primary role | What does the LLM do? | Studies |
| --- | --- | --- | ---: |
| §3.2 · Table 4 | [Extraction](#extraction) | Identify aspects, opinions or useful review snippets | 17 |
| §3.3 · Table 5 | [Representation](#representation) | Build or align a lasting user or item profile | 16 |
| §3.4 · Table 6 | [Inference](#inference) | Score an item, rerank candidates or guide a dialogue | 15 |
| §3.5 · Table 7 | [Explanation](#explanation) | Justify a recommendation with supporting evidence | 12 |
| §3.6 | [Boundary studies](#boundary-studies) | Clarify which neighboring methods fall outside the review | 8 |

The list follows the mechanism families in the text. Each paper appears once. **Ref.** matches the survey bibliography. **Level** follows Table 8. **A** covers explicit sentiment, likes, dislikes or emotions from text (30). **B** covers structured non-affective or rating-derived signals (8). **C** covers descriptive text without explicit polarity (22).

Use [catalog.csv](catalog.csv) to filter by primary and secondary role, task, dataset, LLM stage or evaluation protocol. A dash in the resource column means no code link was reported. [Link notes](AUDIT.md#code-links) distinguish full, partial and anonymous resources.

## Reading paths

- **Compare the two additions to §3.3.** [SIP-Rec](https://doi.org/10.1109/CW68232.2025.00062) builds similarity graphs from Qwen profiles. [SemAlignRec](https://doi.org/10.1109/TCSS.2025.3640149) aligns review profiles and collaborative signals through gated fusion. Both evaluate top-N recommendation on Amazon-Book, Yelp and Steam. Neither reports verified target-review exclusion.
- **Trace a preference over time.** Compare [UPR](https://doi.org/10.18653/v1/2024.acl-long.753) and [PURE](https://arxiv.org/abs/2502.14541) to see how profile updates change which opinions are available at prediction time.
- **Test what sentiment contributes.** [DPHCL](https://doi.org/10.1016/j.ins.2026.123525) perturbs emotion labels for rating prediction. [CORAL](https://doi.org/10.18653/v1/2025.naacl-long.392) changes preference learning and hard negatives together for ranking. [The evidence tiers](AUDIT.md#test-a-claim-about-sentiment) explain what each intervention can establish.
- **Look for omitted drawbacks.** Compare how [Shimizu et al.](https://doi.org/10.1145/3696410.3714583) separates likes from dislikes with how [STRATA](https://doi.org/10.1007/s44443-026-00826-z) decides which risks to mention.

## Extraction

**§3.2 · Opinion extraction via LLMs for preference modeling**

The model converts reviews into aspects, snippets or other signals for a downstream scorer.

### Schema-constrained aspect extraction (6)

| Ref. | Method | Paper | Venue · Year | Level | Resources |
| ---: | --- | --- | --- | --- | --- |
| 70 | SAGCN | [Understanding Before Recommendation: Semantic Aspect-Aware Review Exploitation via Large Language Models](https://doi.org/10.1145/3704999) | ACM TOIS · 2025 | B | [Code](https://github.com/HuilinChenJN/LLMSAGCN) |
| 47 | FineRec | [FineRec: Exploring Fine-grained Sequential Recommendation](https://doi.org/10.1145/3626772.3657761) | SIGIR · 2024 | A | [Code](https://github.com/Zhang-xiaokun/FineRec) |
| 71 | POARec | [Fine-grained sequential recommendation with prototype-level individualized opinion adjustment](https://doi.org/10.1016/j.ipm.2026.104908) | IP&M · 2026 | A | — |
| 72 | HADSF | [HADSF: Aspect Aware Semantic Control for Explainable Recommendation](https://doi.org/10.1145/3773966.3778013) | WSDM · 2026 | A | [Code](https://github.com/niez233/HADSF) |
| 73 | KLLMs4Rec | [KLLMs4Rec: Knowledge graph-enhanced LLMs sentiment extraction for personalized recommendations](https://doi.org/10.1016/j.eswa.2025.127430) | ESWA · 2025 | A | — |
| 81 | PT-Aspect | [Prompt Tuning Large Language Models on Personalized Aspect Extraction for Recommendations](https://arxiv.org/abs/2306.01475) | arXiv · 2023 | B | — |

### Offline snippet and hypergraph caching (6)

| Ref. | Method | Paper | Venue · Year | Level | Resources |
| ---: | --- | --- | --- | --- | --- |
| 74 | AEFARec | [Enhancing recommender systems with LLM-extracted explicit features](https://doi.org/10.1007/s10115-025-02665-2) | KAIS · 2026 | A | [Code](https://github.com/uibe-cmcm/TEFARec) |
| 75 | FSGCN | [Talk with graph: A fuzzy sentiment-aware framework for explainable recommendation](https://doi.org/10.1016/j.eswa.2025.129707) | ESWA · 2026 | A | — |
| 78 | LRGCL | [LRGCL: LLM-refined graph contrastive learning for review-based recommendation](https://doi.org/10.1007/s44443-026-01221-4) | JKSUCIS · 2026 | C | — |
| 77 | LLM-enhanced HGNN | [LLM-Enhanced Hypergraph Learning for Review-Based Cross-Domain Recommendation](https://proceedings.mlr.press/v318/ahmadian26a.html) | CAI · 2026 | A | Reported link unavailable |
| 79 | LLM-ASAR | [LLM-Driven Aspect-Based Semantic Alignment for Review-Based Recommendation](https://doi.org/10.1145/3843223) | ACM TORS · 2026 | C | [Code](https://github.com/HuilinChenJN/LLM-ASAR) |
| 80 | Choi & Kim | [LLM-Guided Review Condensation for Text-Convolutional Recommendation](https://doi.org/10.1109/access.2026.3719643) | IEEE Access · 2026 | C | — |

### Multi-factor decomposition and teacher distillation (5)

| Ref. | Method | Paper | Venue · Year | Level | Resources |
| ---: | --- | --- | --- | --- | --- |
| 76 | DPHCL | [Decomposing preferences with a large language model for accurate and interpretable rating prediction](https://doi.org/10.1016/j.ins.2026.123525) | Info. Sci. · 2026 | A | — |
| 82 | ASER | [Sensory-aware sequential recommendation via review-distilled representations](https://doi.org/10.1016/j.knosys.2026.117071) | KBS · 2026 | A | [Code](https://github.com/ycyoon/sensory-seqrec-release) |
| 83 | Cause-Aware-CR | [Cause-Aware Collaborative Ranking: Resolving Rating-Review Dissonance Through LLM-Based Attribution of External Factors](https://doi.org/10.1109/ICMLT69916.2026.11688873) | IEEE ICMLT · 2026 | B | — |
| 84 | RD-HGCR | [Densifying Knowledge Hypergraphs with LLM-based review distillation for conversational consumer decision support](https://doi.org/10.1016/j.ipm.2026.104919) | IP&M · 2026 | C | — |
| 85 | TSR-IDCA | [Designing for persuasion: A theory-driven intent-aware explainable social recommendation system](https://doi.org/10.1016/j.dss.2026.114737) | DSS · 2026 | B | — |

## Representation

**§3.3 · Opinion-driven representation learning for recommendation**

The model builds persistent user or item representations that a collaborative or sequential recommender can use.

### CF–semantic alignment (8)

| Ref. | Method | Paper | Venue · Year | Level | Resources |
| ---: | --- | --- | --- | --- | --- |
| 86 | RLMRec | [Representation Learning with Large Language Models for Recommendation](https://doi.org/10.1145/3589334.3645458) | WWW · 2024 | C | [Code](https://github.com/HKUDS/RLMRec) |
| 91 | PGCS | [Enhancing Recommendation with Reliable Multi-profile Alignment and Collaborative-aware Contrastive Learning](https://doi.org/10.1145/3746252.3761267) | CIKM · 2025 | C | — |
| 92 | MCLR | [Multi-Graph Contrastive Learning With LLM-Empowered Semantic Augmentation for E-Commerce Recommendation](https://doi.org/10.1109/TCE.2025.3606550) | IEEE TCE · 2026 | C | — |
| 90 | TriFuse-LightGCN | [Multi-LLM semantic fusion with uncertainty-aware GCNs for personalized recommendation](https://doi.org/10.1016/j.ins.2026.123778) | Info. Sci. · 2026 | C | — |
| 94 | IRLLRec | [Intent Representation Learning with Large Language Model for Recommendation](https://doi.org/10.1145/3726302.3730011) | SIGIR · 2025 | A | [Code](https://github.com/wangyu0627/IRLLRec) |
| 96 | LAMP | [LAMP: LLM-Assisted Attribute Disentanglement With Mixture-of-Experts for Recommendation](https://doi.org/10.1109/tcss.2026.3746296) | IEEE TCSS · 2026 | A | — |
| 98 | SIP-Rec | [Semantic Integrity Preserving Recommendation Framework with Large Language Models](https://doi.org/10.1109/CW68232.2025.00062) | IEEE CW · 2025 | C | — |
| 99 | SemAlignRec | [SemAlignRec: A Large Language Model-Driven Cross-Modal Collaborative–Semantic Recommendation Framework](https://doi.org/10.1109/TCSS.2025.3640149) | IEEE TCSS · 2026 | C | — |

### Distilled and cross-domain backbones (4)

| Ref. | Method | Paper | Venue · Year | Level | Resources |
| ---: | --- | --- | --- | --- | --- |
| 63 | RDRec | [RDRec: Rationale Distillation for LLM-based Recommendation](https://doi.org/10.18653/v1/2024.acl-short.6) | ACL · 2024 | C | [Code](https://github.com/WangXFng/RDRec) |
| 87 | ReLRec | [Enhancing Large Language Model Based Sequential Recommender Systems with Pseudo Labels Reconstruction](https://doi.org/10.18653/v1/2024.findings-emnlp.423) | EMNLP Find. · 2024 | C | — |
| 95 | LIPA | [From reviews to preference profiles: LLM-based transfer for cross-domain recommendation](https://doi.org/10.1016/j.eij.2026.100981) | Egypt. Inform. J. · 2026 | C | — |
| 97 | IGSRec | [Interaction-Grounded Semantic Graph Refinement for LLM-Based Recommendation](https://doi.org/10.1109/access.2025.3631801) | IEEE Access · 2025 | C | [Code](https://github.com/oseoko/IGSRec) |

### Editable and dynamic profiles (4)

| Ref. | Method | Paper | Venue · Year | Level | Resources |
| ---: | --- | --- | --- | --- | --- |
| 64 | UPR | [Transparent and Scrutable Recommendations Using Natural Language User Profiles](https://doi.org/10.18653/v1/2024.acl-long.753) | ACL · 2024 | B | [Code](https://github.com/jeromeramos70/user-profile-recommendation) |
| 88 | DIGER | [Deciphering user preferences: A large language model-based disentangled graph model for explainable review-based recommendation](https://doi.org/10.1016/j.im.2026.104431) | Inf. & Manag. · 2026 | B | — |
| 93 | PrePPER | [PrePPER: A Preference Pattern-based Profiling Framework for Explainable Recommendation](https://doi.org/10.63317/45ibtz44yq3h) | LREC · 2026 | A | — |
| 89 | PURE | [LLM-based User Profile Management for Recommender System](https://arxiv.org/abs/2502.14541) | arXiv · 2026 | A | — |

## Inference

**§3.4 · Sentiment-guided inference for recommendation**

The language model participates in scoring, reranking or selecting the next dialogue turn.

### Chain-of-thought and social reasoning (5)

| Ref. | Method | Paper | Venue · Year | Level | Resources |
| ---: | --- | --- | --- | --- | --- |
| 101 | Reason4Rec | [Reason4Rec: Deliberative User Preference Alignment of Large Language Models for Recommendation](https://doi.org/10.1109/TKDE.2026.3699701) | IEEE TKDE · 2026 | A | [Code](https://github.com/Peter-Fy/Reason4Rec) |
| 102 | ReasoningRec | [ReasoningRec: Bridging Personalized Recommendations and Human-Interpretable Explanations through LLM Reasoning](https://doi.org/10.18653/v1/2025.findings-naacl.454) | NAACL Find. · 2025 | A | [Code](https://github.com/millenniumbismay/reasoningrec) |
| 103 | EXP3RT | [Review-driven Personalized Preference Reasoning with Large Language Models for Recommendation](https://doi.org/10.1145/3726302.3730055) | SIGIR · 2025 | A | [Code](https://github.com/jieyong99/EXP3RT) |
| 104 | ScotRec | [ScotRec: Social Chain-of-Thought LLM Reasoning for Recommendation](https://doi.org/10.1145/3774904.3792313) | WWW · 2026 | A | — |
| 106 | Rec-SAVER | [Leveraging LLM Reasoning Enhances Personalized Recommender Systems](https://doi.org/10.18653/v1/2024.findings-acl.780) | ACL Find. · 2024 | C | — |

### Prediction from summarized memory (6)

| Ref. | Method | Paper | Venue · Year | Level | Resources |
| ---: | --- | --- | --- | --- | --- |
| 24 | REVLoRA | [Do Reviews Matter for Recommendations in the Era of Large Language Models?](https://arxiv.org/abs/2512.12978) | arXiv · 2025 | C | [Preprocessing](https://github.com/zhytk/RAREval-data-processing) |
| 110 | RevBrowse | [Learning to Shop Like Humans: A Review-driven Retrieval-Augmented Recommendation Framework with LLMs](https://arxiv.org/abs/2509.00698) | arXiv · 2025 | A | — |
| 111 | VIP | [User Profiling for Specification-Sensitive Recommendations with Large Language Model Prompting](https://doi.org/10.63317/5csm2qecy6jh) | LREC · 2026 | A | — |
| 112 | PULSE | [From What to Why: Thought-Space Recommendation with Small Language Models](https://doi.org/10.1007/978-3-032-21289-4_26) | ECIR · 2026 | C | [Anonymous](https://anonymous.4open.science/r/Thinking_PULSE-0FC5/README.md) |
| 113 | GA-LLM | [LLM-Enhanced User–Item Interactions: Leveraging Edge Information for Optimized Recommendations](https://doi.org/10.1145/3757925) | ACM TIST · 2025 | C | [Code](https://github.com/anord-wang/LLM4REC) |
| 100 | SEALR | [SEALR: Sequential Emotion-Aware LLM-Based Personalized Recommendation System](https://doi.org/10.1145/3726302.3730249) | SIGIR · 2025 | A | — |

### Affective dialogue agents (4)

| Ref. | Method | Paper | Venue · Year | Level | Resources |
| ---: | --- | --- | --- | --- | --- |
| 105 | ECR | [Towards Empathetic Conversational Recommender Systems](https://doi.org/10.1145/3640457.3688133) | RecSys · 2024 | A | [Code](https://github.com/zxd-octopus/ECR) |
| 107 | ECPO | [Expectation Confirmation Preference Optimization for Multi-Turn Conversational Recommendation Agent](https://doi.org/10.18653/v1/2025.findings-acl.307) | ACL Find. · 2025 | A | — |
| 108 | CORAL | [Empowering Retrieval-based Conversational Recommendation with Contrasting User Preferences](https://doi.org/10.18653/v1/2025.naacl-long.392) | NAACL · 2025 | A | [Code](https://github.com/kookeej/CORAL) |
| 109 | EmotionAware-MultiAgent | [Emotion-Aware Conversational Music Recommendation With Multiagent System](https://doi.org/10.1109/TCSS.2025.3599008) | IEEE TCSS · 2026 | A | — |

## Explanation

**§3.5 · Grounded explanation generation in recommendation**

The primary objective is to explain a recommendation using evidence from the user or item.

### Adapter and retrieval-augmented generators (5)

| Ref. | Method | Paper | Venue · Year | Level | Resources |
| ---: | --- | --- | --- | --- | --- |
| 124 | XRec | [XRec: Large Language Models for Explainable Recommendation](https://doi.org/10.18653/v1/2024.findings-emnlp.22) | EMNLP Find. · 2024 | C | [Code](https://github.com/HKUDS/XRec) |
| 129 | G-Refer | [G-Refer: Graph Retrieval-Augmented Large Language Model for Explainable Recommendation](https://doi.org/10.1145/3696410.3714727) | WWW · 2025 | C | [Code](https://github.com/Yuhan1i/G-Refer) |
| 127 | PGHIS-CPEG | [Hierarchical Interaction Summarization and Contrastive Prompting for Explainable Recommendations](https://doi.org/10.1007/978-3-032-06096-9_28) | ECML PKDD · 2025 | C | — |
| 128 | REXHA | [Retrieval-Augmented Recommendation Explanation Generation with Hierarchical Aggregation](https://doi.org/10.1109/ijcnn69854.2026.11729395) | IJCNN · 2026 | C | — |
| 122 | LLM-SRR | [LLM-powered explanations: Unraveling recommendations through subgraph reasoning](https://doi.org/10.1016/j.knosys.2025.114307) | KBS · 2025 | A | — |

### Tuple- and graph-constrained explainers (3)

| Ref. | Method | Paper | Venue · Year | Level | Resources |
| ---: | --- | --- | --- | --- | --- |
| 123 | MAPLE | [MAPLE: Enhancing Review Generation with Multi-Aspect Prompt LEarning in Explainable Recommendation](https://doi.org/10.18653/v1/2025.acl-long.1535) | ACL · 2025 | A | [Code](https://github.com/Nana2929/MAPLE) |
| 121 | LLM2ER-EQR | [Fine-Tuning Large Language Model Based Explainable Recommendation with Explainable Quality Reward](https://doi.org/10.1609/aaai.v38i8.28777) | AAAI · 2024 | B | — |
| 130 | ExpLMGCN | [An explainable multi-modal recommender system integrating graph neural networks and language models](https://doi.org/10.1016/j.eswa.2026.133128) | ESWA · 2026 | B | — |

### Stance and risk disclosure planning (4)

| Ref. | Method | Paper | Venue · Year | Level | Resources |
| ---: | --- | --- | --- | --- | --- |
| 119 | RefineX | [Enhancing Recommendation Explanations through User-Centric Refinement](https://doi.org/10.18653/v1/2025.findings-emnlp.434) | EMNLP Find. · 2025 | A | — |
| 120 | Shimizu et al. | [Disentangling Likes and Dislikes in Personalized Generative Explainable Recommendation](https://doi.org/10.1145/3696410.3714583) | WWW · 2025 | A | [Code](https://github.com/jchanxtarov/sent-xrec) |
| 125 | GRamER | [Dual-Purpose Editable Prompts: Correcting Rating-Review Inconsistency for LLM-Based Explainable Recommendation](https://doi.org/10.1109/ICWS72778.2026.00064) | IEEE ICWS · 2026 | A | — |
| 126 | STRATA | [Mitigating selective disclosure in recommender explanations via risk-aware memory and hierarchical planning](https://doi.org/10.1007/s44443-026-00826-z) | JKSUCIS · 2026 | A | [Anonymous](https://anonymous.4open.science/r/STRATA-C040) |

## Boundary studies

**§3.6 · Adjacent studies**

These studies clarify the inclusion criteria. All eight are excluded from the 60-study statistics.

### No review text as input (3)

| Ref. | Method | Paper | Venue · Year | Scope limit | Resources |
| ---: | --- | --- | --- | --- | --- |
| 133 | Negative Preference Recommendation | [Utilizing Users’ Negative Preferences in LLM-Based Recommendation System](https://doi.org/10.1016/j.procs.2025.09.305) | Procedia CS · 2025 | Ratings only, no review text | — |
| 134 | CIER | [Coherency Improved Explainable Recommendation via Large Language Model](https://ojs.aaai.org/index.php/AAAI/article/view/33329) | AAAI · 2025 | Rating vectors only | [Code](https://github.com/karrich/CIER) |
| 135 | Peng et al. | [Uncertainty-Aware Explainable Recommendation with Large Language Models](https://doi.org/10.1109/IJCNN60899.2024.10651104) | IJCNN · 2024 | User and item IDs only | — |

### Non-generative encoders as the primary model (3)

| Ref. | Method | Paper | Venue · Year | Scope limit | Resources |
| ---: | --- | --- | --- | --- | --- |
| 57 | LoID | [Enhancing Content-based Recommendation via Large Language Model](https://doi.org/10.1145/3627673.3679913) | CIKM · 2024 | BERT encoder backbone | [Code](https://github.com/cjx96/LoID) |
| 58 | ReCAFR | [A Contrastive Framework with User, Item and Review Alignment for Recommendation](https://doi.org/10.1145/3701551.3703530) | WSDM · 2025 | MiniLM backbone, LLM pilot only | [Code](https://github.com/smufang/ReCAFR) |
| 59 | CUP | [CUP: A Framework for Resource-Efficient Review-Based Recommenders](https://doi.org/10.1007/978-3-031-88711-6_23) | ECIR · 2025 | Encoder default, optional LLM variants | [Code](https://github.com/ghazalehnt/CUP) |

### Offline auxiliary uses of LLMs (2)

| Ref. | Method | Paper | Venue · Year | Scope limit | Resources |
| ---: | --- | --- | --- | --- | --- |
| 136 | MINT | [Large Language Model Augmented Narrative Driven Recommendations](https://doi.org/10.1145/3604915.3608829) | RecSys · 2023 | Synthetic query generation for retriever training | [Partial](https://github.com/iesl/narrative-driven-rec-mint) |
| 137 | HF4Rec | [Explainable Recommendation with Simulated Human Feedback](https://doi.org/10.1145/3758091) | ACM TOIS · 2025 | Offline reward judge for training | No verified URL |

## Using this collection

Match `BibKey` across the [catalog](catalog.csv), [bibliography](references.bib) and `Core60_Plus_Boundary` worksheet in [S1](S1.zip?raw=true). Cite the original studies when discussing their methods or results. Linked works and implementations remain subject to their respective terms.

For corrections, open an issue with the method name, publication link and relevant page, section or table.
