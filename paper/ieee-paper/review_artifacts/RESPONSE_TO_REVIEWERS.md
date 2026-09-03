# Response to Reviewers

Manuscript: *From Hand-Drawn Schematics to Structural Circuit Netlists: A Deterministic Pipeline with Endpoint-Graph Wire Joining and a Human-Verified Connectivity Benchmark*

We thank the Associate Editor and reviewers for their detailed assessment. We have narrowed the manuscript's claims, added previously omitted ablations and cross-style evidence, and made the end-to-end limitations explicit. The corresponding manuscript locations and exact before/after changes are recorded in `REVIEW_CHANGES.md` and `manuscript_changes.diff`.

## Reviewer 1

### 1. Single dataset and small 31-image benchmark

**Response.** We agree that the 31-image, single-corpus benchmark cannot establish universal generalization. We now describe it as a convenience sample from CGHD-1152, state that its confidence intervals overlap for close methods, and remove broad generalization claims from the abstract and conclusion. We also add per-drafter results for the four groups with at least four images, while explicitly stating that these small cells are not evidence beyond the corpus. Annotation was completed by one human annotator, but no per-image timing log was retained; rather than estimate a cost post hoc, we state this limitation and give a concrete expansion protocol: independently annotated and adjudicated samples, recorded effort, and deliberate sampling across styles, capture conditions, component-size mixtures, dense buses, and multi-layer crossings.

**Action.** Revised Abstract; Section IV-D and new Section IV-E; Discussion; Conclusion; new Table `tab:per_drafter`.

### 2. Limited support for complex component types

**Response.** We agree. The revised paper now states that the detector may localize rare classes, but does not assign pin topology to transformers, thyristors, triacs, relays, optocouplers, and similar devices. These classes are excluded from netlist emission and evaluation. We no longer frame the result as a complete general-purpose netlist generator.

**Action.** Revised Section III-B and Discussion.

### 3. Fixed, manually configured scale-relative thresholds

**Response.** We now report the fixed multipliers and their pixel clamps, state that they are not learned, and explicitly identify a single-median-scale failure mode when component sizes vary strongly within an image. We add a fixed-pixel tolerance ablation and explain its narrow scope.

**Action.** Revised Section III-C; new Table `tab:edge_ablation`; Discussion.

### 4. No component-value recognition or complete simulatable SPICE output

**Response.** We agree and have corrected the title, abstract, introduction, method description, discussion, and conclusion. The paper now consistently calls the output a structural circuit netlist. It explicitly states that component values and device models are outside this work and that no real-scan netlist is validated in a simulator.

**Action.** Revised title and running header; Abstract; Sections I and III-A; Discussion; Conclusion.

### 5. No dedicated dense-bus or multi-layer-crossing verification

**Response.** We now report the benchmark’s observed size range (3--14 supported components, median 7) and distinguish it from dense buses and multi-layer crossings, which are not evaluated. We add a crossover audit that identifies one confirmed false merge in the eight benchmark images containing crossovers, and present a possible mitigation only as future work.

**Action.** Revised Section IV-D; Discussion; Conclusion.

### 6. Suggested memristive-circuit references

**Response.** We respectfully did not add the two suggested references. They concern simulation and application of memristive circuits rather than image-based schematic digitization, wire connectivity recovery, or the structural-netlist task evaluated here. Adding them would not strengthen the technical comparison in this manuscript.

**Action.** No citation added; rationale documented here.

## Reviewer 2

### 1. Statistical reliability, annotation cost, and expansion roadmap

**Response.** We agree. We make the 31-image limitation and overlap of confidence intervals explicit, state that no per-image annotation-time log was retained, and add a concrete data-expansion roadmap rather than an unsupported annotation-cost estimate. The conclusion is now correspondingly conservative.

**Action.** Revised Abstract, Section IV-D, Discussion, and Conclusion.

### 2. VLM comparison has an oracle advantage

**Response.** We agree. We remove the previous statements that described this as a fair comparison, as evidence of statistical equivalence, or as support for geometric superiority. The revised paper states that the VLM uses oracle component boxes and that the join experiment isolates joining with annotated component boxes; neither is a fully autonomous end-to-end comparison. We retain the VLM experiment only as an auxiliary diagnostic. We also disclose a preliminary single-run autonomous geometric result (active-component detection F1 0.632; end-to-end join micro-F1 0.247), explicitly without confidence intervals and not as a VLM comparison.

**Action.** Revised Abstract, Introduction, Section IV-D figure caption, Section IV-G, Discussion, and Conclusion.

### 3. SPICE-netlist title and abstract claim

**Response.** We agree. The title now says “Structural Circuit Netlists,” and the abstract states that the output records pin connectivity but does not read component values or form a complete simulatable SPICE deck.

**Action.** Revised title, running header, Abstract, Introduction, Section III-A, Discussion, and Conclusion.

### 4. Crossover recall and impact on netlist correctness

**Response.** We clarify that the 70.7% crossover recall is an end-to-end risk not measured by the join-isolation evaluation. We add a causal audit of geometric edges near annotated crossovers: eight images contain 13 crossover instances, and one image has a confirmed false merge caused by nearby stubs. This is described as limited evidence, not a prevalence estimate.

**Action.** Revised Section III-B and Discussion.

### 5. Insufficient ablation study

**Response.** We add the previously completed leave-one-out ablation for T-junctions, rail taps, directional preference, and the scale-relative tolerance rule. The table reports both base-graph and full-pipeline results and explicitly discusses the negative result: completion masks these differences on this benchmark, so the ablation does not establish that the mechanisms are generally unnecessary.

**Action.** New Table `tab:edge_ablation` and accompanying Section IV-D text.

### 6. Mixed component sizes within one schematic

**Response.** We agree. The revised method specifies the fixed scale multipliers and pixel clamps, then states clearly that one median scale cannot adapt to strongly heterogeneous component sizes. The fixed-pixel ablation is reported, and a dedicated mixed-scale evaluation is identified as future work.

**Action.** Revised Section III-C, Section IV-D, and Discussion.
