# Reading the evaluation audit

[Back to the papers](README.md) · [Filter the catalog](catalog.csv) · [Download S1](S1.zip?raw=true)

## Reconstruct the study set

The public archive includes a guide and an 11-sheet workbook. The review covers studies through 31 October 2026. The searches ran on 27 and 30 December 2026.

| Stage | Records | Where to look |
| --- | ---: | --- |
| Records retrieved from six databases | 2,486 | Search_Queries and PRISMA_Summary |
| Screened after 518 duplicates were removed | 1,968 | Screening_1968 |
| Full texts sought | 237 | FullText_237 |
| Full texts assessed after 16 could not be retrieved | 221 | FullText_237 |
| Included after 183 exclusions | 38 | FullText_237 |
| Added after reassessment of database records | 8 | W1_SecondPass_Reaudit and screening decisions |
| Added through supplementary searches | 14 | Supplementary_Search_Trace |
| Core studies | 60 | Core60_Plus_Boundary, Group = Core |

The 38 include **SIP-Rec** (BS-057, S404) and **SemAlignRec** (BS-115, S389), recovered in the 120-record blind screen. Count them once. The eight adjacent studies in §3.6 are a separate group. See `W2_Blind_Screening_120` for adjudications and `W1_Cohen_Kappa_Audit` for the 24-paper coding check. For final totals, use `PRISMA_Summary`. Historical search notes describe earlier passes.

## Match a paper to the survey

The catalog follows §§3.2–3.6 in reading order. `Reference` gives the citation number. `Family` follows the mechanism groups in the prose. `SecondaryRole`, `Datasets`, `Task` and `Evaluation` follow Tables 4–7. The remaining audit fields come from the workbook. `S1Method` preserves the original method label for lookup.

Three secondary labels differ between the published index and the coding log. The primary roles and all study counts agree.

| Ref. | Method | Primary role | Secondary role in Tables 6–7 | S1SecondaryRole |
| ---: | --- | --- | --- | --- |
| 109 | EmotionAware-MultiAgent | Inference | Explanation | None |
| 122 | LLM-SRR | Explanation | Extraction | None |
| 124 | XRec | Explanation | Representation | None |

## Cross-check Tables 8 and 10

Filter the catalog to `Group = Core` before counting. The two new representation studies are descriptive (C). PT-Aspect is structured (B) in the revised coding.

| Measure | Count | How to check |
| --- | ---: | --- |
| Affective depth | 30 A / 8 B / 22 C | Group by Level |
| Invocation mode | 24 offline / 29 hybrid / 7 online | Group by Mode |
| Joint target-review and preprocessing isolation | 13 of 59 applicable | TargetPreprocSafe = Yes, excluding item-only evidence |
| Direct extraction validation | 12 of 57 applicable | ExtractionValidation = Yes |
| Explanation grounding | 9 direct, 2 lexical, 10 proxy among 34 applicable | Group by Grounding, excluding NA |
| Cost reporting | 28 of 60 | CostReported = Yes |
| Code reporting | 25 of 60 | CodeReportedInS1 = Yes |

## Test a claim about sentiment

Only the 30 level A studies receive polarity evidence tiers. The tier describes how narrowly an intervention isolates the contribution of affect. It does not measure the magnitude of a gain.

| Tier | What changes in the experiment? | Studies | Ranking subset |
| --- | --- | ---: | ---: |
| E0 | No targeted intervention on affect | 11 | 5 |
| E1 | An entire review, profile or module | 10 | 7 |
| E2 | An affective representation, prompt strategy or joint objective | 8 | 5 |
| E3 | A specific affective variable while the main architecture stays fixed | 1 | 0 |

To reproduce the last column in [catalog.csv](catalog.csv), filter to `Group = Core`, `Level = A` and `RankingEvidenceTier` in E0–E3. The 17 qualifying studies contain no E3 ranking test. The single study-level E3 result concerns **rating prediction**. The evidence therefore leaves open how much explicit polarity contributes to ranking in isolation.

For the underlying experiment, match `BibKey` in S1 and read columns AG–AI for the evidence location, intervention and target. Column AF gives the highest tier across tasks. Columns AJ–AL separate rating, ranking and explanation. A paper can cover several tasks.

## Check the time split

Filter the core studies to `StrictChronoLeakSafe = Yes`. Six report a chronological holdout together with target-review exclusion and preprocessing isolation. Reason4Rec reports a global cutoff. EXP3RT reports a timestamp split whose scope is unclear. PURE, LIPA, Shimizu et al. and STRATA use per-user time order. A per-user split can still allow later interactions from other users. Read the original protocol before comparing scores.

## Code links

The catalog separates code reporting in the reviewed paper (`CodeReportedInS1`) from the resource linked here (`CodeURL`, `LinkStatus`). S1 records code for 25 core studies. This index links 24 core and five boundary resources. No implementation was run as part of assembling the index.

- **AEFARec** links to TEFARec, whose README identifies the same paper. **ReasoningRec** links to the authors' named repository.
- **LLM-enhanced HGNN** reported a repository that returned 404 during curation. For **HF4Rec**, no matching implementation URL could be confirmed. The S1 coding is preserved for both.
- **REVLoRA** links to preprocessing scripts. **MINT** provides partial research code. **PULSE** and **STRATA** use anonymous links cited by their authors, which may change.

`PR` indicates peer review and `AR` a preprint. `NR` means unreported, while `NA` indicates an inapplicable criterion. Dates, methods and classifications correspond to the reviewed versions. Use the publication links for updated bibliographic information.
