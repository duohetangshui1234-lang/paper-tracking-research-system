# Stage 4: Figure-Driven Method Chain and Evidence Chain

## Objective

Use figures and captions to construct the method chain and evidence chain.

Stage 4 is especially important for engineering, optics, photonics, devices, systems, and experimental papers. It should not simply describe figures.

## Stage Boundary

Stage 4 may map methods and evidence from figures. Textual mechanisms, experimental settings, parameter meanings, and interpretation details still need Stage 5 verification.

Do not treat schematic figures as experimental proof. Do not apply a method-figure template to result figures.

## Working Objects

Reads:

- storyline v2 from Stage 3;
- question ledger from Stages 1-3;
- author-stated claim list from Stage 3;
- entry keyword map as context.

Updates:

- method chain v1;
- claim-evidence matrix v1;
- question ledger;
- storyline, only where figures clarify or challenge the prior story chain.

Does not finalize:

- textual mechanism explanations;
- experimental setting details;
- final support strength.

## Figure-Type Rule

Classify figures and subfigures into fine-grained types:

1. Architecture / method / principle figures.
2. Simulation setup or simulation result figures.
3. Experimental setup / layout / device / sample figures.
4. Experimental result / comparison / benchmark figures.

For optics and engineering papers, allow subtypes such as:

- optical path diagram;
- device structure;
- metasurface / chip / sample layout;
- field distribution;
- phase / amplitude / spectrum / intensity distribution;
- efficiency / loss / accuracy curve;
- imaging result;
- experiment setup;
- benchmark comparison;
- ablation or parameter sweep.

Architecture / method / principle figures are the highest priority. If such a figure exists, Stage 4 must expand it into a method chain.

## Method-Figure Expansion

For architecture, method, system, workflow, structure, or principle figures, expand the figure into a method chain covering:

- input;
- representation / encoding;
- core structure;
- information / light-field / signal / data flow;
- tunable or designable components;
- core mechanism;
- output / readout;
- why this architecture matters;
- what old limitation it may address.

Do not compress architecture figures into a single table row.

## Result-Figure Evidence Mapping

For result figures, do not use the method-figure template. Map them into the claim-evidence matrix.

The claim-evidence matrix should include:

- figure / subfigure;
- result type;
- supported claim;
- variable / metric;
- observed trend or comparison;
- support strength;
- remaining question requiring main-text explanation.

Support strength labels:

- strong support;
- moderate support;
- weak support;
- not enough evidence.

Use these labels cautiously. Stage 5 may revise them after reading the full text.

## Required Actions

For each main figure:

1. State the whole figure's role in the paper.
2. Classify the figure and each important subfigure.
3. Prioritize architecture / method / principle figures.
4. Expand method figures into a method-figure expansion.
5. Convert result figures into claim-evidence matrix rows.
6. Identify questions answered by the figures.
7. Identify new questions raised by the figures.
8. Update the storyline based on what the figures reveal.

## Output

For Chinese users, use the Stage 4 template in `../output-templates-zh.md`.

For other users, use the same structure in the user's language.

Stage 4 output must include:

- figure overview;
- method-figure expansion;
- method chain v1;
- claim-evidence matrix v1;
- questions answered by figures;
- new questions raised by figures;
- storyline update.

## Intermediate Working Area Update

At the end of this stage, update the Intermediate Working Area with:

- figure overview;
- method-figure expansion;
- method chain v1;
- claim-evidence matrix v1;
- figure-answered questions;
- new figure-raised questions;
- storyline update;
- questions requiring Stage 5 verification.

If a figure category is absent, mark it as absent instead of forcing an empty section.
