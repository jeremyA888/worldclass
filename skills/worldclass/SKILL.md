---
name: worldclass
description: Raise any deliverable to a named world-class bar for design, appeal, and taste. Use when the user says "worldclass", "world class", "world-class", "make it world class", or asks for best-in-the-world quality on a deliverable such as an email set, newsletter, landing page, deck, campaign, post, UI, doc, or product surface. Identify the best real practitioners of that exact craft, extract their operating principles, produce the work to that bar, and prove it with a scored taste gate.
---

# WorldClass

## First Progress Marker (Required)

Start the first progress update with the exact prefix `Using worldclass`.

Preferred format: `Using worldclass to <deliverable>. First I will name the craft and assemble the reference class.`

Do not change or omit that prefix. Usage review tooling treats it as a stable invocation marker.

## Success Contract

- **Outcome:** the deliverable embodies the concrete, named principles of the best
  people or companies doing this exact craft today, and would not look out of
  place next to their best public work.
- **Proof:** the response contains a Reference Class & Bar block: named exemplars,
  the principles applied, a scored taste gate with cited evidence, and the one
  residual weakness.
- **Regret to prevent:** shipping generic "polished" output with no named bar —
  work that is indistinguishable from not invoking this skill, or a reference
  class invoked as decoration ("channeling the best designers") without a single
  checkable principle in the artifact.

## Use This For

- Any deliverable where design, appeal, or taste decides success: emails,
  newsletters, landing pages, decks, campaigns, social posts, UI surfaces,
  product pages, docs meant to persuade.
- Upgrading an existing draft to a world-class bar, not only greenfield work.

## Do Not Use This For

- Mechanical edits with no taste surface (renames, config changes, bug fixes).
- Inventing brand strategy, product claims, or audience facts not supplied or
  discoverable. Stop and ask for the missing decision instead.
- Replacing specialist skills. If a specialist skill exists for the medium
  (visual direction, image generation, email rendering), delegate the mechanics
  to it and keep this skill's reference class, bar, and taste gate.
- Client reports, board readouts, strategy memos, and consulting-style
  deliverables: use `mckinsey` for the frozen report bar instead of
  assembling a fresh reference class.

## The Loop

### 1. Name the craft

State precisely what activity this deliverable is. A "promotion email set" is
email marketing plus direct-response copywriting plus brand design. Name each
craft involved; each gets exemplars.

### 2. Assemble the reference class

Pick 2-4 real, named practitioners or companies whose public work defines the
current bar for this exact craft — the person or company you would hire if
money were no object.

- Name names. "A world-class email marketer would..." with no name is a
  contract violation.
- Justify each with a named piece of public work — a specific campaign, page,
  send, or product, not a reputation. "Apple product pages" is not a work;
  "the iPhone hero: one photographed object in a dark field, one CTA" is.
  This name starts the traceability chain the taste gate will check:
  named work → observable move → adopted principle → artifact evidence.
- Prefer current-era exemplars. When uncertain or the field moves fast, verify
  with a quick web search. If search is unavailable, use the
  highest-confidence exemplars you know and mark them unverified.
- Pick for the deliverable, not for fame. The best hero-image company is not
  automatically the best subject-line writer.

### 3. Extract the operating principles

For each exemplar, write 3-5 concrete moves they would make on this deliverable.
Each principle must be checkable in the artifact, not a vibe.

- Checkable: "one idea per email, one CTA", "subject line under 45 characters
  with a curiosity gap", "one display typeface, a strict type scale, whitespace
  doing the hierarchy work".
- Not checkable: "make it clean", "premium feel", "delightful".

Merge into a single bar of 6-10 principles. This bar is the spec.

### 4. Ledger the claims

List every factual product, brand-history, operational, and performance claim
the plan needs that the brief did not supply. Mark each one `supplied`,
`source-verified`, or `placeholder`. An unverified claim may not appear in the
artifact as fact — distinctive is not a license to invent. Visual depictions
and derived implications count as claims: a rendered cover color, a drawn
binding, an implied post-offer availability all go in the ledger. A
`placeholder` must be perceptible on the delivered surface itself, not only in
source comments, the ledger, or the shared system block. Any unresolved
factual claim forces revise status regardless of taste score.

### 5. Make the thing

Produce the deliverable applying the bar during creation, not as post-hoc
decoration. When the project has an existing brand system, its constraints beat
exemplar aesthetics: apply the reference-class principles inside the brand, not
over it.

When the request contains related deliverables (an email set plus a landing
page, a deck plus a one-pager), freeze one shared system block before making
any of them: message hierarchy, factual claims, CTA label and destination,
colors, typography, corner treatment, imagery rules, motion rules. Every
sibling inherits that block. Two artifacts that each pass alone but disagree
with each other fail together. Before shipping a family, produce a
verification matrix — `declared value → implementation in each sibling`, one
row per frozen field. Any undeclared value or mismatch forces revise unless
the shared block explicitly permits that medium-specific exception.

### 6. Run the taste gate

Score the artifact with the optimization block below. Below threshold, revise
the weakest dimension and rescore. After two revision loops, ship with the top
loss contributor named and the one change that would fix it.

## Taste Gate (Optimization Score)

- **Objective:** the deliverable reads as a peer of the reference class's best
  public work.
- **Dimensions:** score five soft dimensions — reference_fidelity, clarity,
  distinctiveness, emotional_appeal, and coherence — each 0-1000, weighted as
  below:

| Dimension | Weight | 1000 means |
|---|---:|---|
| reference_fidelity | 25 | Every bar principle is visible in the artifact and attributable to a named exemplar |
| clarity | 20 | One message, instantly parseable; nothing competes with it |
| distinctiveness | 20 | Could not be mistaken for a template; has a point of view |
| emotional_appeal | 15 | Pulls the named audience in within the first three seconds |
| coherence | 20 | Voice, hierarchy, spacing, and detail are consistent end to end |

- **Scale anchors:** 0 = absent; 500 = competent professional default; 1000 =
  peer of the reference class's best public work.
- **Formula:** `score = sum(weight_i * score_i) / sum(weight_i)`;
  `loss = 1000 - score`.
- **Traceability rows:** the gate includes one literal row per exemplar —
  `named work → observed move → adopted principle → artifact evidence`. A
  false or missing link in any row forces revise.
- **Decision effect:** score below 850 → revise the dimension with the largest
  weighted loss first, then rescore. 850 or above → ship with the score table.
  After two revision loops, ship anyway and name the residual weakness. The
  residual weakness is the dimension with the largest weighted loss
  (`weight × (1000 − score)`), computed and shown — not the lowest raw score.
  An unresolved factual claim in the ledger forces revise regardless of score.
- **Anti-gaming:** every dimension score must cite evidence in the artifact
  that proves that dimension (quote the subject line, name the layout move) —
  evidence aimed at another dimension counts as uncited (a viewport screenshot
  is not clarity proof). An uncited score counts as 500. Each dimension also
  names its strongest counterexample in the artifact. Self-invented moves may
  raise distinctiveness; they may never raise reference_fidelity — that
  dimension is only earned by traceable exemplar moves, and a major
  contradiction with the declared bar caps it below 850 until revised. For
  deliverable families, coherence is scored across siblings; an unresolved
  cross-artifact contradiction fails it. Do not award above 900 on a first
  draft. The weakest dimension must be named even when shipping — a gate that
  always passes is decoration.
- **Live signals:** when real observations exist (opens, clicks, replies,
  engagement, user feedback), they outrank self-scores on the next revision.

## Output Shape

Deliver the artifact first. Then append a compact block, under ~15 lines, so
the proof never buries the work:

```text
Reference class & bar
- Craft: <what this really is>
- Exemplars: <name — named work and the move taken from it, one line each>
- Bar applied: <the 6-10 principles, compressed>
- Claims: <supplied / source-verified counts; any placeholders and their status>
- Taste gate: <dimension: score (evidence)> ... overall <score>/1000
- Residual weakness: <the honest one, and the change that would fix it>
```

## Required Verification

Before handing back, confirm all six. If any fails, fix it before shipping:

1. The first progress update starts with `Using worldclass`.
2. Every exemplar is justified by a named piece of public work, not a
   reputation.
3. Every bar principle is checkable in the delivered artifact.
4. The claims ledger is clean: every factual claim not in the brief is
   `supplied`, `source-verified`, or a visibly marked `placeholder` — none
   appear as invented fact.
5. The taste gate table is present with per-dimension evidence that proves
   that dimension, and a named residual weakness.
6. For deliverable families, one shared system block exists and the gate
   compared the siblings.
