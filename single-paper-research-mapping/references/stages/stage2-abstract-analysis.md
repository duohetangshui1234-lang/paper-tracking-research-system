# Stage 2: Abstract Sentence Analysis and Provisional Storyline

## Objective

Begin the actual storyline construction by analyzing the abstract sentence by sentence.

Use Stage 1 entry keywords as terminology anchors when they appear in the abstract. 

## Stage Boundary

Stage 2 may produce a provisional abstract-based storyline. It must mark missing method details, missing evidence details, unclear mechanisms, and unsupported claims as questions for later stages.


## Working Objects

Reads:

- entry keyword map from Stage 1;
- literature lineage map from Stage 1 as context only;
- question ledger from Stage 1.

Updates:

- storyline as a provisional story chain;
- question ledger;
- entry keyword map only when abstract sentences clarify keyword usage.

Does not update:

- method chain;
- claim-evidence matrix.

## Required Actions

1. Split the abstract into individual sentences.
2. For each sentence, provide:
   - the original sentence, if available and appropriate;
   - for Chinese-speaking users, a direct Chinese translation of the full sentence;
   - the sentence role;
   - what the sentence means in the paper's context;
   - how the sentence advances the provisional storyline;
   - questions raised by the sentence.
3. Use concise sentence roles:
   - background;
   - problem;
   - gap;
   - method;
   - mechanism;
   - result;
   - contribution;
   - implication.
4. Extract questions that the abstract leaves unresolved.
5. Produce a provisional story chain.
6. Update the question ledger.

Do not replace the direct Chinese translation with a paraphrase, summary, or sentence gist.

## Provisional Story Chain

The provisional story chain should normally follow:

```text
background / problem family -> specific gap or limitation -> proposed method -> mechanism or platform -> claimed result -> significance or application
```

Mark uncertainty clearly. If the abstract skips one part of the chain, leave it as an unresolved question rather than filling it with speculation.

## Quality Rules

- Keep the analysis anchored in abstract sentences.
- Use Stage 1 concepts as reading anchors, not as conclusions.
- Do not import details from the Introduction unless the user explicitly asks for it.
- Do not treat claimed results as verified evidence.
- Separate paper-internal evidence, external literature evidence, and agent inference.

## Output

For Chinese users, use the Stage 2 template in `../output-templates-zh.md`.

For other users, use the same structure in the user's language.

Stage 2 output must include:

- abstract sentence map;
- provisional story chain;
- updated question ledger.

## Intermediate Working Area Update

At the end of this stage, update the Intermediate Working Area with:

- abstract sentence map;
- provisional story chain;
- abstract-level claims;
- missing method and evidence details;
- updated question ledger;
- suggested focus for Stage 3.


