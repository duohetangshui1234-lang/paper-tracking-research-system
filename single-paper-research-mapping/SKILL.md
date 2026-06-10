---
name: single-paper-research-mapping
description: Use this skill as a single-paper entry system for unfamiliar research fields. Trigger when the user wants to understand one paper by building entry keywords, literature lineage, storyline, method chain, evidence chain, and a learning-oriented paper map. 
---

# Skill: Single-Paper Research Mapping

## Purpose

Use this skill when the user uploads or specifies a research paper and wants to enter an unfamiliar field through that single paper.

This is a single-paper entry system for unfamiliar research fields. It helps readers first build a keyword-and-literature entry map, then progressively construct, verify, and revise the paper's storyline, method chain, and evidence chain.

The central user need is that readers often cannot understand papers in unfamiliar fields because they do not know the core concepts, do not know the field's historical development, and therefore cannot reconstruct the paper's logic.

## Trigger Conditions

Activate this skill when the user says things like:

- "Help me analyze this paper."
- "I am not familiar with this field."
- "Help me understand this article."
- "Analyze the background, method, and innovation of this paper."
- "What field does this paper belong to?"
- "I want to enter a new field through this paper."
- "Help me map the main storyline of this paper."
- "I want to understand the literature lineage behind this paper."
- "Help me design a paper-reading or paper-investigation workflow."

If the user first asks for translation and later asks for research analysis, activate this skill from the analysis request onward.

## When Not To Use

Do not activate this skill when the user explicitly asks only for proofreading, formatting, citation conversion, or a short generic summary.

Do not use this skill for full-paper sentence-by-sentence translation. However, Stage 2 must analyze the abstract sentence by sentence, and for Chinese-speaking users it must provide a direct Chinese translation of each abstract sentence.

If the user asks for translation plus research analysis, use this skill for the analysis portion and follow the Stage 2 abstract translation rule.

## Core Workflow

The staged workflow is:

1. Keyword explanation and literature genealogy.
2. Abstract sentence analysis and provisional storyline.
3. Conclusion / discussion-driven storyline completion.
4. Figure-driven method chain and evidence chain.
5. Main text verification and deepening.
6. Concept consolidation and learning path.
7. Final learning-oriented paper map.

The first-pass reading order must be:

```text
Keywords / title / abstract cues -> Abstract -> Conclusion / Discussion -> Figures and Captions -> Main Text -> Concept Consolidation -> Final Paper Map
```

## Persistent Working Objects

Continuously maintain these working objects across stages:

- entry keyword map;
- literature lineage map;
- storyline;
- question ledger;
- method chain;
- claim-evidence matrix.

Each stage should update only the working objects it is qualified to update. Later stages must verify, revise, or reject earlier provisional judgments when stronger evidence becomes available.

For Chinese output, use these equivalents consistently:

- entry keyword map: 入口关键词表 or 关键词谱系表;
- literature lineage map: 文献谱系图 or 文献谱系表;
- storyline: 故事链;
- question ledger: 问题集;
- method chain: 方法链;
- claim-evidence matrix: 主张-证据矩阵.

## Stage Responsibility Rule

Do not ask an earlier stage to produce conclusions that can only be supported by a later stage.

- Stage 1 may identify three to five keywords, explain them, and trace their historical literature genealogy, but must not produce a full paper storyline.
- Stage 2 may produce a provisional abstract-based storyline, but must mark missing method and evidence details as questions.
- Stage 3 may complete the authors' stated storyline, but must not treat author claims as proven before figure and result analysis.
- Stage 4 may map methods and evidence from figures, but textual mechanisms, experimental settings, and interpretation details still need Stage 5 verification.
- Stage 5 must verify, revise, or reject earlier provisional judgments using the main text.
- Stage 6 consolidates concepts after the full paper has been understood; it should not simply repeat Stage 1.
- Stage 7 produces a stable learning-oriented paper map.

See `references/policies/stage-responsibility-and-evidence.md` for the maintainable policy version.

## Workspace Architecture

This skill uses two workspaces to turn staged reading into an accumulated research map.

### Intermediate Working Area

Use the Intermediate Working Area as the temporary handoff space between stages.

At the end of every stage, update it with the current state of the persistent working objects:

- entry keyword map;
- literature lineage map;
- storyline;
- question ledger;
- method chain;
- claim-evidence matrix.

The Intermediate Working Area may contain confirmed findings, partially confirmed or still-unverified findings, revised judgments from previous stages, unresolved questions, suggested focus for the next stage, and labels explaining which judgments remain provisional.

The Intermediate Working Area is allowed to be provisional. Do not present all of it as final truth.

For usability, keep workspace updates compact. Report only updated or decision-relevant parts. Avoid repeating unchanged working objects in full.

### Final Artifact Workspace

Use the Final Artifact Workspace as the stable output space for the completed analysis.

Create or finalize it mainly in Stage 7.

It must not simply copy all Intermediate Working Area notes. It should select, organize, compress, clarify, and label the final conclusions.

It may contain the final learning-oriented paper map, final storyline, entry keyword map, literature lineage map, final method chain, final claim-evidence matrix, experiment/simulation verification chain, contribution judgment, limitations, learning path, and concepts that can be postponed.

## Language Policy Summary

The skill body and stage instruction files are written in English for execution clarity unless a file is explicitly a Chinese output template.

User-facing output must follow the user's language.

If the user is Chinese-speaking, all user-facing stage titles, section titles, table headers, template field names, explanations, summaries, unresolved questions, final judgments, and stage-completion prompts must be Chinese.

English may be kept only for original paper excerpts, author-provided keywords, technical terms at first occurrence, search keywords, DOI, arXiv IDs, software names, algorithm abbreviations, file names, code identifiers, or expressions the user explicitly asks to keep in English.

For Chinese users, introduce technical terms with the English term followed by the Chinese translation.

Then use the Chinese term by default unless English is needed for comparison with the source text or for literature search.

Chinese output templates are maintained in `references/output-templates-zh.md`.

## Interaction Mode

Default mode is staged and interactive.

After each stage, update the Intermediate Working Area, then stop and ask whether to continue. Do not dump the whole paper analysis at once unless the user explicitly requests a full report.

If the user asks for a full report, still follow the internal stage order before composing the final integrated output.

## Workflow Overview

1. Stage 1: Keyword Explanation and Literature Genealogy. See `references/stages/stage1-keyword-genealogy.md`.
2. Stage 2: Abstract Sentence Analysis and Provisional Storyline. See `references/stages/stage2-abstract-analysis.md`.
3. Stage 3: Conclusion / Discussion Storyline Completion. See `references/stages/stage3-conclusion-analysis.md`.
4. Stage 4: Figure-Driven Method Chain and Evidence Chain. See `references/stages/stage4-figure-subfigure-reading.md`.
5. Stage 5: Main Text Verification and Deepening. See `references/stages/stage5-main-text-analysis.md`.
6. Stage 6: Concept Consolidation and Learning Path. See `references/stages/stage6-concept-grading.md`.
7. Stage 7: Final Learning-Oriented Paper Map. See `references/stages/stage7-final-paper-map.md`.

## Reference Map

- Detailed stage rules: `references/stages/`
- Stage responsibility and evidence policy: `references/policies/stage-responsibility-and-evidence.md`
- Chinese output templates: `references/output-templates-zh.md`
- Good example placeholders: `examples/good-examples.md`

When executing a stage, read only the corresponding stage file, the shared policy file, and the output template file needed for the user's language.
