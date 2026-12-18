---
name: paperstory-research-ppt
description: Turn research papers into logically structured academic presentation plans and slide decks. Use when a user asks for a paper presentation, journal-club deck, thesis or lab-meeting talk, with configurable slide count and evidence-led research visuals.
metadata:
  short-description: Logically structured research presentations
---

# PaperStory Research PPT

Build a research presentation by reconstructing the paper's argument before arranging slides. The output should let a domain-aware audience follow why the problem matters, what prior methods leave unresolved, why the paper chose its design, how the experiments test it, and what the evidence supports.

This skill preserves the project's full content, narrative, language, typography, visual, and QA requirements. Do not reduce it to a generic paper summary or let an upstream template override these requirements.

## Workflow

1. **Inspect the provided material.** Read the paper and user constraints. Identify the research question, motivation, prior approaches, gap, contributions, method, key formulas, datasets, baselines, metrics, experimental protocol, results, ablations, limitations, and relevant figures/tables. Distinguish reported facts from interpretation. Never invent missing facts or values.
2. **Reconstruct the argument.** Map the chain from problem to gap, design choices, verification, evidence, and conclusion. Record how each major claim is supported and where evidence is absent or qualified.
3. **Write the complete content outline.** Summarize the paper as a coherent research account before page layout. Include conventional approaches and the paper's algorithm, their differences, why the method is designed as it is, what experiments were run and how, key formulas/figures, results, limitations, and implications. Do not omit key content to meet a page target.
4. **Plan the slides.** Use the required arc: research background and problem → core method → experiments and results → conclusion and outlook. Give each slide one main claim and a conclusion-led title. Arrange pages so each one follows from the preceding claim and supplies a reason to move to the next. Do not mechanically map paper sections one by one.
5. **Choose a style profile.** Use the default research editorial profile unless the user selects another. Read only the selected profile reference. The selected profile may alter visual treatments within the hard requirements; it cannot change content completeness, narrative logic, typography minimums, or QA.
6. **Create the deck with the available presentation tool.** If the user asks for PPT-Master, use it as the presentation construction engine when installed and available. Do not assume its presence; state the limitation and use another available supported method if it is absent. Keep editable text and tables where practical. Use original paper figures faithfully and preserve their aspect ratio.
7. **Check and revise every page.** Apply `references/quality-check.md`; fix the detected issues, then inspect the revised pages again. Report any remaining factual or asset limitation accurately.

## Page count and completeness

- If the user specifies a slide count, use that count for the main deck.
- If no count is specified, default to **13 main-deck slides**.
- If the count is changed, reorganize and prioritize rather than silently dropping key research content. Put supporting detail in speaker notes or clearly labeled appendix slides when needed.
- State whether appendix slides count toward the requested total. Unless the user says otherwise, treat the requested count as the main deck and list appendix slides separately.
- Do not shrink text below the typography rules to fit more material. If density is too high, restructure the page, move supporting detail to notes/appendix, or disclose a genuine conflict.

## Required output stages

When the user requests planning and a deck, produce both:

1. A complete paper-level content outline, grouped around the argument rather than copied section headings.
2. A slide-by-slide plan for the requested count, including each slide's claim title, supporting text, evidence/visual, and its role in the narrative.

Then generate the presentation. Do not treat the slide plan as a substitute for the complete content outline.

## Reference routing

- Read [`references/content-and-story.md`](references/content-and-story.md) for argument mapping, outline coverage, comparisons, and slide-to-slide logic.
- Read [`references/visual-system.md`](references/visual-system.md) for hard typography and research-style layout requirements.
- Read [`references/quality-check.md`](references/quality-check.md) before completing a generated deck.
- Read exactly the selected style profile under `references/styles/`. The default is [`research-editorial.md`](references/styles/research-editorial.md). Use [`paper2podium-inspired.md`](references/styles/paper2podium-inspired.md) or [`ppt-master-adapter.md`](references/styles/ppt-master-adapter.md) only when requested or appropriate to the available toolchain.

## Hard rules

- Formal, objective academic writing; avoid conversational prompts, stock AI prose, and unnecessary quotation marks.
- Keep metaphors to at most one in an introductory explanation; use none in method, experiment, result, and analysis pages.
- Use one bullet marker consistently; avoid decorative symbol bullets, unnecessary italics, and arbitrary color highlighting.
- Preserve source evidence and rights information in speaker notes or supporting material when a user's page design excludes small source footnotes. Never fabricate citations or suppress a disclosure that is legally or materially required; surface the constraint and use an appropriately readable disclosure placement.
- This is a community skill format hosted on GitHub, not an official GitHub product or endorsement.
