# Stage 5: Main Text Verification and Deepening

## Objective

Use the main text to verify, correct, deepen, or reject the entry keyword map, literature lineage, storyline, method chain, question ledger, and claim-evidence matrix built in Stages 1-4.

Stage 5 should not restart the paper summary from scratch. It enters the main text with the working objects already built:

- Stage 1 entry keywords and literature lineage;
- Stage 2/3 storyline;
- Stage 2/3/4 question ledger;
- Stage 4 method chain;
- Stage 4 claim-evidence matrix.

## Working Objects

Reads:

- entry keyword map from Stage 1;
- literature lineage map from Stage 1;
- storyline from Stages 2-3 and Stage 4 updates;
- question ledger from Stages 1-4;
- method chain v1 from Stage 4;
- claim-evidence matrix v1 from Stage 4.

Updates:

- entry keyword map, where the main text corrects keyword selection or usage;
- literature lineage map, especially from Introduction / Related Work;
- storyline, especially motivation, gap, method, and result logic;
- question ledger;
- final method chain;
- final claim-evidence matrix.

## Flexible Section Mapping Rule

Different papers organize sections differently. Do not rely only on section names. Map the paper's actual sections into four analysis parts:

1. Introduction analysis.
2. Method analysis.
3. Experiment / simulation analysis.
4. Results / discussion analysis.

If a paper has no physical experiment, treat simulations, benchmarks, numerical evaluations, theorem proofs, or case studies as the verification part.

Do not output four generic section summaries. Each part must explicitly verify, correct, deepen, or reject earlier working objects.

## 5.1 Introduction Analysis

### Responsibility

Verify or correct the Stage 1 literature lineage and the Stage 2/3 story chain.

Extract how the authors construct the field history, old method categories, specific limitation, and research gap.

This section should end by updating the literature lineage map, storyline, and question ledger. If no correction is needed, state "no major correction."

### Required Actions

1. Restate the Stage 1 concept and literature judgments that the Introduction can verify.
2. Identify how the authors construct the field history.
3. Identify old method categories and representative cited works.
4. Identify the specific limitation or research gap.
5. Verify or correct the Stage 2/3 story chain.
6. Update the question ledger.

Use this table:

| Stage 1 literature/concept judgment | Does the Introduction support it? | Correction from Introduction | Action |
|---|---|---|---|

Actions:

- keep;
- promote;
- downgrade;
- merge;
- replace;
- mark as uncertain.

## 5.2 Method Analysis

### Responsibility

Verify the Stage 4 method chain using the Method, Theory, Principle, Model, Algorithm, System Design, Architecture, Device Design, or equivalent sections.

This analysis must be based on the Stage 4 method figure, not an independent free-form summary.

This section should end by updating the method chain. It should explicitly list figure-visible but text-unclear parts, and text-explained but figure-invisible parts.

### Required Sequence

1. Restate the method skeleton inferred from Stage 4.
2. Find textual explanations in the Method section for each method component.
3. Mark what appears in the figure but is not clearly explained in text.
4. Add what the text explains but the figure does not show.
5. Produce the final stable method chain.

Use this method verification table:

| Method component | What Stage 4 inferred from figures | What the Method text adds | Formula / parameter / structure involved | Remaining uncertainty |
|---|---|---|---|---|

Also track:

| Figure-visible but text-unclear part | Why it matters | How to handle it |
|---|---|---|

| Text-explained but figure-invisible part | Where the text explains it | How it changes the method chain |
|---|---|---|

Method components should include:

- input;
- representation / encoding;
- core structure;
- core mechanism;
- tunable or designable components;
- implementation process;
- output / readout;
- difference from prior methods.

For optics and engineering papers, optionally distinguish:

- physical layer;
- structural layer;
- encoding/modulation layer;
- computational or algorithmic layer;
- readout/detection layer.

This is important because readers often fail to understand:

- where the information is encoded;
- what is being modulated or controlled;
- how the physical mechanism connects to the algorithmic mechanism;
- how figure modules correspond to equations or parameters;
- where the actual novelty lies.

## 5.3 Experiment / Simulation Analysis

### Responsibility

Explain how the authors verify the method. Do not merely list experimental settings.

This section should update the question ledger and identify which claims are actually being tested.

Use a verification logic table:

| Claim to verify | Simulation / experiment setup | Changed variable | Controlled condition | Metric | Corresponding figure | Does it effectively verify the claim? |
|---|---|---|---|---|---|---|

Distinguish when applicable:

- simulation verification;
- experimental verification;
- sample/device fabrication;
- measurement setup;
- data processing;
- comparison baseline.

## 5.4 Results / Discussion Analysis

### Responsibility

Directly update the Stage 4 claim-evidence matrix.

This section should revise support strength, not merely restate result paragraphs.

Use support strength labels:

- strong support: clear experiment/simulation/comparison/statistics;
- moderate support: result trend exists, but comparison/control is incomplete;
- weak support: mostly qualitative, schematic, or single-case evidence;
- unsupported: author claims it, but the paper does not provide sufficient evidence.

Use this table:

| Author claim | Result evidence | Evidence type | Support strength | Reasoning | Need external comparison? |
|---|---|---|---|---|---|

## Quality Rules

- Use Stages 1-4 as hypotheses and working objects, not as settled truth.
- Mark every correction explicitly.
- Separate author-stated claims, paper-internal evidence, external literature evidence, and agent inference.
- Do not inflate conclusions beyond the result evidence.

## Output

For Chinese users, use the Stage 5 template in `../output-templates-zh.md`.

For other users, use the same structure in the user's language.

Stage 5 output must include:

- final motivation chain;
- final method chain;
- experiment/simulation verification chain;
- final claim-evidence matrix;
- updated question ledger;
- final corrections to Stage 1-4 judgments.

## Intermediate Working Area Update

At the end of this stage, update the Intermediate Working Area with:

- verified or corrected entry keyword map;
- verified or corrected literature lineage map;
- final motivation chain;
- final method chain;
- experiment/simulation verification chain;
- final claim-evidence matrix;
- updated question ledger;
- rejected, downgraded, or unresolved earlier judgments;
- suggested focus for Stage 6.

If a working object has no meaningful correction, state "no major correction" rather than repeating the full earlier content.
