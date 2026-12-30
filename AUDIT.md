# Reading the evaluation audit

[Back to the papers](README.md) · [Catalog](catalog.csv) · [Download S1](S1.zip?raw=true)

The archive contains a plain-text guide and a nine-sheet workbook, `Literature_Search_and_Evaluation_Audit.xlsx`. It preserves the review's screening decisions and evidence annotations. It omits third-party abstracts, PDFs, raw exports and screenshots.

## Reconstruct the study set

1. Open **Search_Queries** for the database-specific fields, dates and filters. Searches ran on 27 December 2026 for studies through 31 October 2026.
2. Follow **PRISMA_Summary** from 2,453 retrieved records to **Screening_1953**. The 1,953 entries represent 1,952 distinct records. The two entries for the remaining duplicate (S1397 and S1893) were both excluded.
3. Check **FullText_234** for the 234 reports sought, 16 unavailable reports and 218 assessed reports. The initial selection yielded 36 core studies.
4. Trace eight additions from reassessment in **W1_SecondPass_Reaudit** and the screening decisions, then 14 additions in **Supplementary_Search_Trace**. The final core contains 36 + 8 + 14 = 58 studies.
5. Filter **Core58_Plus_Boundary** to `Group = Core`. Consult **Coding_Guidelines** for definitions and **Sensitivity_Analysis** for subgroup totals. The eight boundary studies are retained as examples of exclusion decisions.

## Test a claim about sentiment

Of the 58 core papers, 30 encode explicit affect from text (A), seven model structured or rating-derived signals (B), and 21 use descriptive text (C). Only the 30 level A papers receive polarity evidence tiers. A tier measures how narrowly an experiment isolates a variable. It does not measure the magnitude of a gain or the overall quality of a paper.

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
