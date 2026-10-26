---
name: simplify-prose
description: Use when the user asks to review, tighten, clean up, or simplify existing prose in docs, README files, runbooks, comments, docstrings, commit bodies, PR/MR or ticket text, or to port old documentation to house style. Explicit invocation.
disable-model-invocation: true
---

# Simplify prose

Owns **language quality** of text that already exists. Report first. Rewrite only
on approval.

Does **not** own commit title grammar, ticket sections, or whether a comment should
exist (`commit`, `issue-delivery` / `issue-program`, `atomic-functions`).

Chat replies follow the agent's own communication rules (full sentences, **no** word
cap). Do not apply the sentence caps below to chat.

## Modes

Classify each block before scoring. Misclassification invalidates the pass.

| | Instruction | Explanation |
|---|-------------|-------------|
| Surfaces | runbooks, procedures, AC steps | docs, ADRs, doc comments, PR/MR bodies |
| Verb | imperative | not imperative |
| Sentence | one action, max 20 words | one topic, max 25 words |

**Commit body** is mixed: declarative current state, then imperative prescription
(`commit`). Structure wins if it collides with a language cap — cite the owner and
move on.

## Workflow

1. Classify blocks (instruction vs explanation) and surface.
2. Deterministic pass (objective findings first).
3. Judgement pass: nominalizations, unattributed comparatives, vague quantifiers,
   hedging, stacked `which` clauses, noun piles over three words.
4. Report in the table below. Do not edit yet.
5. Rewrite on approval, block by block. Preserve every technical claim. Ask when
   a claim is ambiguous.
6. Re-run the deterministic pass on your own rewrite.

## Deterministic pass

Sentence cap (paragraphs and commit bodies; ignore merged markdown lists):

```bash
tr '\n' ' ' < FILE | sed 's/\([.!?]\) /\1\n/g' | awk 'NF > 25 { print NF": "$0 }'
```

Banned padding:

```bash
grep -nEi '\b(utiliz|in order to|prior to|subsequent to|due to the fact|in the event that|is able to|has the ability to|a number of|commence|simultaneous|note that|it is worth noting|very|quite|really|basically|essentially|obviously|properly|appropriately)\b|e\.g\.|i\.e\.|etc\.' FILE
```

Passive candidates (`is|are|was|were|be|been|being` + `ed`). In source files,
restrict to comments and docstrings. Review `perform` / `just` matches; they
false-positive on identifiers.

## Report

```markdown
## Prose review — <file or range>

**Blocks:** N explanation, M instruction

| Location | Finding | Category | Fix |
|---|---|---|---|
| line 12 | 31 words | over cap | split after "…" |

**Owned elsewhere:** title length (`commit`).

**Questions before rewriting:** …
```

## Scope guard

- Do not paraphrase domain terms (`verify`, `idempotent`, `p99`, `ACID`, …).
- Do not change a technical claim to shorten a sentence. Flag and ask.
- Do not reflow code, only comments and prose.
- Do not commit from this skill.

## Example

Before (log-file commit body): chained `which`, missing articles, "seizes all
memory" probably meaning disk.

After: state the unbounded log and disk fill, then prescribe stopping the extra
file. Keep current-state-first, prescription-last.
