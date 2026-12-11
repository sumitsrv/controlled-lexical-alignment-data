# Human Evaluation Dialogues

**12 dialogues** (6 pairs) used in the human preference study comparing baseline (w=0) vs. optimized weights.

## Study Design

Pairwise comparison: 50 participants (recruited via Prolific) evaluated baseline vs. alignment-weighted dialogues, ranking each pair from best (1) to worst (2).

### Participant Instructions

> Rank the following dialogues from the best (1) to the worst (2) based on the relevance and coherence of the responses by S2.
>
> **Relevance:** The appropriateness of responses to immediate conversational context, i.e., the previous utterance of Speaker 1 (S1).
>
> **Coherence:** The maintenance of thematic consistency and logical progression with respect to the full dialogue.

### Inter-Rater Agreement

| Statistic | Value |
|-----------|-------|
| Participants | 50 |
| Dialogue pairs | 6 |
| Average percentage agreement | **58.3%** |
| Average normalized entropy | 0.849 |

> **Note:** Traditional IRR metrics such as Fleiss' κ are not well-suited for this single-item pairwise design. Percentage agreement and normalized entropy are reported as more appropriate measures.

## Dialogue Pairs

| Model | Topic | Baseline | Optimized |
|-------|-------|----------|-----------|
| BlenderBot-3B | culture | 0 | 25 |
| BlenderBot-3B | culture2 | 0 | 75 |
| Llama-2-7b-chat | environment | 0 | 1000 |
| Llama-2-7b-chat | health | 0 | 750 |
| Phi-3.5-mini-instruct | culture | 0 | 3500 |
| Phi-3.5-mini-instruct | education | 0 | 3250 |

## Structure

```
{Model}/{Topic}/
├── 0w.csv       # Baseline
└── {weight}w.csv # Optimized
```

## Generation Setup

- **Speaker 1**: LLM acting as human (GPT-4o-mini or Claude)
- **Speaker 2**: Generator model with controlled alignment weight

## File Format

Tab-separated CSV:
```
speaker_model:  utterance text
speaker_model:  response text
```

## Generated pool (`generated_pool/`)

The 12 dialogues above were selected from a larger pool, which we generated on 30 October 2025 with `src/human_eval_generation/` of the code repository. The folder `generated_pool/` contains this pool, i.e., 535 dialogues. We restored it from commit `0ef5d09520` of the code repository and from the dialign outputs of that run.

Each dialogue has its own folder, `{S1 model}_{S2 model}_w{weight}_{theme}_{id}`, with the dialogue (`dialogue.csv`, same format as above) and the dialign outputs (`metrics-speaker-dependent.tsv`, `metrics-speaker-independent.tsv`, lexicons). 19 dialogues have no dialign outputs. The file `index.csv` lists each dialogue with its S1 and S2 models, its weight, its theme, the expression repetition of the dialogue (`ER`) and of the generator model (`ER_generator`), and, for the 12 selected dialogues, the file it became (`selected_as`).

The pool covers three S1 models, three S2 generator models, five themes (culture and society, education, environment, health and wellness, technology), and weights from 0 to 3500. The S1 label `claude/claude-4-sonnet` refers to the API model `claude-sonnet-4-5-20250929`, and `mistral/mistral-medium` to the API model `mistral-medium` (column `s1_api_model`). Dialign does not always assign the labels S1 and S2 in the order of the dialogue, so `ER_generator` takes the value of the speaker that is the generator model.
