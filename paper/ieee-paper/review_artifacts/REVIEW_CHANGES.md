# Review Change Log

This log is the reviewer-to-manuscript index. `manuscript_changes.diff` is the authoritative line-level record: it is a unified diff from `origin/main` commit `9bbe9e9` to this revision, so every deleted line is prefixed `-` and its exact replacement is prefixed `+`.

| Reviewer concern | Manuscript change | Revised location |
|---|---|---|
| R1.1, R2.1: small one-corpus benchmark | Replaced generalization language with a 31-image, one-corpus limitation; disclosed missing annotation-time logs; added an expansion protocol and per-drafter descriptive table. | Abstract; IV-D; IV-E; Discussion; Conclusion; `tab:per_drafter` |
| R1.2: unsupported complex devices | Defined structural-only output and excluded rare devices without pin templates from emission/evaluation. | III-B; Discussion |
| R1.3, R2.6: threshold tuning and within-image scale variation | Named fixed multipliers and clamps; stated the one-median-scale limitation; added fixed-pixel ablation. | III-C; IV-D; `tab:edge_ablation`; Discussion |
| R1.4, R2.3: no component-value reading | Changed title from “SPICE Netlists” to “Structural Circuit Netlists”; stated that values/models are not read and real scans are not simulation-validated. | Title; Abstract; I; III-A; Discussion; Conclusion |
| R1.5: dense buses and crossings | Added observed size range; explicitly excluded dense-bus/multi-layer claims; added crossover audit and mitigation boundary. | IV-D; Discussion; Conclusion |
| R1.6: unrelated suggested references | No manuscript citation added because the proposed papers concern circuit simulation applications, not schematic digitization or connectivity recovery. | `RESPONSE_TO_REVIEWERS.md` |
| R2.2: VLM oracle advantage | Removed “fair,” “statistically indistinguishable,” and superiority framing; identified VLM experiment as an oracle-box diagnostic; disclosed provisional autonomous result without treating it as a comparison. | Abstract; I; IV-D caption; IV-G; Discussion; Conclusion |
| R2.4: crossover recall | Distinguished join-isolation score from end-to-end crossover detection; added causal audit. | III-B; Discussion |
| R2.5: missing ablations | Added leave-one-out endpoint-graph ablation with base-graph and full-pipeline results plus interpretation of tied full-pipeline outcomes. | IV-D; `tab:edge_ablation` |

## Submission Files

- `paper-access.tex`: clean IEEE Access manuscript source.
- `RESPONSE_TO_REVIEWERS.md`: response draft to transfer into the journal template.
- `REVIEW_CHANGES.md`: this index.
- `manuscript_changes.diff`: exact original-to-revised text changes.

## Important Evidence Boundaries

- The 0.632 detector F1 and 0.247 end-to-end join micro-F1 are carried forward as a provisional single-run result from the August manuscript artifact. They are explicitly labelled as lacking bootstrap confidence intervals.
- The edge ablation and per-drafter values are carried forward from the August manuscript artifact and are presented as benchmark-specific evidence.
- No new experiments, citations, author-list changes, or claimed annotation-time measurements were invented in this revision.
