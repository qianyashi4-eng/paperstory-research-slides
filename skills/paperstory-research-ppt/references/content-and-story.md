# Content and story specification

## Reconstruct the research argument

Represent the paper as a chain of claims and evidence:

| Stage | Questions to answer |
|---|---|
| Problem | What research problem is being addressed, and why is it consequential within the field? |
| Existing approaches | What are the conventional methods, what assumptions do they make, and where do they fall short? |
| Gap | What specific unresolved limitation motivates this paper? |
| Design | What method or algorithm is proposed, and which design choices address the identified limitation? |
| Verification | What datasets, baselines, metrics, ablations, and protocols test the method? |
| Evidence | Which results support the claims, under what conditions, and with what caveats? |
| Conclusion | What is established, what remains limited, and what follows for future work? |

Track claim-to-evidence links. Do not state a stronger conclusion than the paper's experiments support. Separate authors' claims, reported observations, and analysis added for presentation clarity.

## Required coverage

The complete content outline and slide plan must cover, where the paper provides evidence:

- Research context, concrete question, and research gap.
- Conventional methods compared with the paper's algorithm, including operational differences, assumptions, strengths, and limitations.
- Motivation for the method's design choices and how each component relates to the research gap.
- The overall framework and key modules, with important equations when they clarify the method.
- Experiments: datasets/tasks, baselines, evaluation metrics, protocol, comparisons, ablations, and qualitative analysis.
- Main quantitative and qualitative results, including the scope and conditions under which they hold.
- Contributions, limitations, and evidence-based outlook.
- High-value paper figures, diagrams, tables, and formulas placed beside the claims they support.

If an item is not present in the paper, say it is not reported; never infer a numeric value or fabricate an experiment.

## Story and slide transitions

Use the arc:

**Research background and problem → core method → experiments and results → conclusion and outlook.**

Within that arc, make the causal chain explicit: the gap motivates the design; the design yields testable claims; the experimental protocol tests those claims; the results determine the strength and limits of the conclusion.

For each planned slide, specify:

- A single claim in the title.
- The supporting content and evidence.
- The visual form best suited to the evidence.
- Its link to the prior slide and the question it sets up for the next slide.

Use varied page compositions when the evidence differs. Do not repeat an identical layout merely to make pages symmetrical.

## Default 13-slide allocation

This is a starting narrative, not a rigid template. Adapt when a paper's evidence calls for it while preserving coverage and the four-part arc.

| Slide | Narrative role | Typical evidence |
|---|---|---|
| 1 | Identify the paper and its central research claim | Title, authors/venue when relevant, concise thesis |
| 2 | Establish the research problem and its significance | Domain framing, task or motivating evidence |
| 3 | Show why conventional approaches leave a gap | Comparison table or limitation-to-gap mapping |
| 4 | State the paper's contribution and design objective | Contribution map tied to the gap |
| 5 | Explain the proposed method at system level | Original framework figure |
| 6 | Explain the key mechanism or algorithm | Method figure, pseudocode, or key equation |
| 7 | Justify design choices against alternatives | Comparison table and design rationale |
| 8 | Establish how the claims are tested | Dataset, baseline, metric, and protocol table |
| 9 | Present the primary result | Main table or multi-panel result figure |
| 10 | Test which components drive performance | Ablation table/plot |
| 11 | Assess robustness, generalization, or qualitative behavior | Relevant robustness/generalization/qualitative evidence |
| 12 | Bound the claims and identify limitations | Failure cases, limitations, threats, or scope table |
| 13 | State supported conclusions and next research questions | Concise contribution synthesis and outlook |

If the paper has no evidence for one of the typical slide roles, reallocate that space to stronger evidence elsewhere rather than inventing a result.

## Tables and figures

- Prefer tables for baseline/method comparisons, experimental protocols, ablations, and compact evidence mapping.
- Use charts for measured quantities and trends when the underlying values support the encoding.
- Use framework diagrams for architecture and flow; use equations when they reveal the algorithm's actual distinction.
- Place explanatory text adjacent to the corresponding figure or table. Do not repeat a table row-by-row in prose.
- Preserve the meaning, labels, units, and aspect ratio of reused research figures. Recreate a graphic only when values and semantics can be faithfully recovered.
- Never add decorative graphics that imply data or a causal relationship absent from the paper.
