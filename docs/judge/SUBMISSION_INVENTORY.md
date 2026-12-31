# Final submission inventory

**One current version:** the approved ten-slide Coordinate-RF deck, exported PDF, revised justification and Pixel Prophets logo all live in `FINAL_SUBMISSION/`. Locked macro-F1: **0.749299 ± 0.005716** (population SD, 200 labels/class).

| Deliverable | Authoritative path | Synchronization |
|---|---|---|
| Presentation | [presentation.pptx](../../FINAL_SUBMISSION/presentation.pptx) | PASS — byte-identical to approved `Coordinate_RF_Presentation_FINAL.pptx` |
| PDF | [presentation.pdf](../../FINAL_SUBMISSION/presentation.pdf) | PASS — PowerPoint export of that deck; no PDF supplied in intake |
| Justification | [written_justification.txt](../../FINAL_SUBMISSION/written_explanation/written_justification.txt) | PASS — byte-identical to approved revised text |
| Logo | [pixel_prophets_logo.png](../../FINAL_SUBMISSION/assets/pixel_prophets_logo.png) | PASS — approved bytes |
| Notebook | [solution_notebook.ipynb](../../FINAL_SUBMISSION/solution_notebook.ipynb) | Frozen; saved outputs, not executed |
| Model | [model/](../../FINAL_SUBMISSION/model/) | Frozen state, code, configuration and evidence |
| Results | [results_summary/](../../FINAL_SUBMISSION/results_summary/) | Frozen CSVs and report |
| README | [README.md](../../FINAL_SUBMISSION/README.md) | Current package navigation |
| Requirements | [requirements.txt](../../FINAL_SUBMISSION/requirements.txt) | Unchanged environment contract |
| Distribution integrity | [manifest.json](../../FINAL_SUBMISSION/manifest.json) · [checksums.sha256](../../FINAL_SUBMISSION/checksums.sha256) | Only presentation/documentation entries refreshed; scientific entries retained |
| Rehearsal | [PRESENTATION_GUIDE.md](../presentation/PRESENTATION_GUIDE.md) | Single active guide, actual final slide order |

## Version policy

Do not upload `presentation/Coordinate-RF_Judges.*`, `presentation/StatsGeeks_BuildingAge.*`, historical candidate packages or safety snapshots as the current deck. They remain historical to preserve reference paths and seals. Replaced package presentation files and the old distribution seal are in [presentation history](https://github.com/jaswin-codes/StatsGeeks/tree/hackathon-full/archive/presentation_history). All intake files were preserved before `new/` was removed; its OneNote index is archived, not submitted.

## Consistency warnings and human actions

- **WARNING:** approved slides 2/4/10 use “calibrated”, “minimal overfitting risk” and “Zero leakage” shorthand broader than the documented caveats. The guide provides qualified answers; approved bytes were not edited.
- **WARNING:** “best at every budget” is a numerical ranking, not meaningful five-shot superiority. Deck and text retain the same locked result.
- **WARNING:** no human-approved PDF was supplied. Inspect the exported PDF/PPTX on the presentation machine for fonts, figures and clipping.
- The approved justification is **347 whitespace-delimited words**: above the conservative 300-word interpretation, below 500. Confirm the official limit, first-slide abstract requirements, upload format and time limit. Approved text was not shortened.
- Confirm eligibility of full-pool target access, coordinates, extra 800 development labels and the cached source-prior export contract.
- Confirm speaker names/attendance; this guide assigns three speaking slots, not invented authorship.
- Verify ignored model binaries are in the actual upload; review Git staging and redistribution rights. Close/pause OneNote before packaging and check for unlisted `.onetoc2` files (background indexes were observed and archived). No commit, push or submission has been performed.

[Root README](../../README.md) → [Submission](../../FINAL_SUBMISSION/README.md) → [Presentation](../../FINAL_SUBMISSION/presentation.pdf) → [Results](../../FINAL_SUBMISSION/results_summary/README.md) → [Model](../../FINAL_SUBMISSION/model/) → [Documentation](../README.md).
