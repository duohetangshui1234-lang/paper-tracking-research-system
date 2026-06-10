# Stage 1: Keyword Explanation and Literature Genealogy

## Core Purpose

Help readers enter an unfamiliar research field by identifying the paper's key terms, explaining those terms, and building a literature genealogy for each term.

Stage 1 should answer:

- What are the most important keywords in this paper?
- What does each keyword mean?
- How did this keyword or research concept develop historically?
- Which papers should a reader follow to understand this keyword's origin, development, and recent context?

 Its final purpose is to give unfamiliar-field readers a complete keyword development genealogy before they enter the abstract, conclusion, figures, and main text.

## Keyword Selection

If the paper has author-provided keywords:

1. Extract all author-provided keywords exactly.
2. Preserve the full author keyword list for transparency.
3. Select three to five primary keywords for detailed explanation and genealogy.
4. If some author keywords are too broad, too narrow, or not useful as reading entry points, briefly explain why they are not selected.
5. If an important entry keyword is absent from the author keyword list but clearly central from the title, abstract, or figures, the agent may add it as an agent-inferred keyword and label it clearly.

If the paper does not have author-provided keywords, infer three to five primary keywords using this priority order:

1. Title core noun phrases.
2. Abstract problem / method / mechanism terms.
3. Conclusion or discussion contribution / application / performance terms.
4. Figure 1, method figure, architecture figure, principle diagram, or system diagram captions.
5. Section headings and repeated technical terms in the main text.

For engineering, optics, photonics, device, and system papers, prefer keywords that help the reader understand:

- the optical / physical / engineering platform;
- the core mechanism;
- the modulation, coding, control, or design method;
- the target task or system function;
- the application context, if central.

Avoid selecting only performance metrics, generic adjectives, or broad empty terms.

## Keyword Explanation

For each selected primary keyword, explain it before discussing literature.

Include:

- direct meaning;
- field-level meaning;
- why it matters as an entry keyword;

For Chinese-speaking users, include:

- original English keyword;
- Chinese translation;
- concise Chinese explanation;
- optional notes on common Chinese translations if necessary.

Do not explain the keyword's exact role in the current paper unless the user explicitly asks. The exact role of this keyword in the current paper will be clarified in Stage 2 and later stages.

## Literature Genealogy

For each selected primary keyword, build a literature genealogy using exactly these main categories:

1. Foundational literature.
2. Development literature / review literature.
3. Recent representative literature.

For each paper, provide:

- title;
- authors, if available;
- year, if available;
- link / DOI / citation when retrieval is available;
- what the paper contributed;
- why it matters for understanding the keyword's development.

Do not output bare reference lists. Every listed paper needs a short annotation explaining its contribution and relevance.

Style rule: the literature genealogy should read like a short annotated historical review. Use vertical annotated paper blocks for each paper. 

## Keyword Development Chain

After listing and annotating the literature for a keyword, synthesize a keyword development chain:

- Early stage:
- Formation stage:
- Development stage:
- Recent stage:
- How this helps the reader approach the current paper:

This should explain how the keyword or research concept evolved historically. It should not become the current paper's storyline.

## Retrieval And Verification

Stage 1 should retrieve or verify literature whenever retrieval tools are available.

Use this priority order:

1. Literature explicitly cited in the paper.
2. Literature named in Introduction, Related Work, Discussion, or figure captions.
3. Verified external academic literature.

Preferred sources include academic publishers, arXiv, IEEE Xplore, Optica / OSA, Nature / Springer, Science / AAAS, ACM Digital Library, Crossref / DOI metadata, Semantic Scholar, or Google Scholar if available.

Do not invent citations.

If a reference cannot be verified, label it clearly as:

```text
candidate reference, needs verification
```

Do not call a paper foundational, seminal, direct precursor, or state of the art unless this status is supported by the paper itself or verified external evidence.


## Output

For Chinese users, use the Stage 1 template in `../output-templates-zh.md`.

For other users, use the same structure in the user's language.

Stage 1 output should include:

1. Keyword source status.
2. Selected primary keywords.
3. Keyword-by-keyword explanation and literature genealogy.
4. Keyword development chain for each keyword.
5. Suggested keyword learning order.
6. Verification questions.
7. Intermediate Working Area update.

The Intermediate Working Area should update only:

- selected primary keywords;
- keyword explanations;
- literature genealogy;
- verification questions;
- suggested keyword learning order.

It should not update:

- storyline;
- method chain;
- claim-evidence matrix.
