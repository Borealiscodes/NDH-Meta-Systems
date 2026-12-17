# State Machines, Fenced Models, and Frontier Drift: Why a Corkboard That Hums Matters

**Author:** Borealis Serenity Hedling with assistance from Zero Prior Google Gemini session that coined the term the "Corkboard that hums" versus overselling it
**Date:** December 16, 2026  
**Format:** Technical Note / Preprint Draft  

## Abstract

Software tools built for thinking, filing, and checking records rarely need open-ended improvisation. When a tool invents a date, smooths over a missing line, or eats gigabytes of tablet storage just to sort notes, fluency becomes a bug. This note compares three execution styles across the four-repo setup discussed earlier: strict integer state machines, tightly fenced local models, and unconstrained large models. It ends with why a tiny offline scratchpad that plays soft low tones earns its spot as the front door.

## 1. Three Ways to Generate Text

Most local tools sit on a ladder shaped by two limits: how much disk space is free and how costly a made-up fact is.

- **Tier 1 — Deterministic state machines:** A rule table paired with a seeded integer generator and recursive text templates fits under 150 KB, with the core board under 50 KB and compiled rule modules under 15 KB. Output repeats bit for bit from the same seed. Missing fields stay blank instead of getting filled in by guesswork.
- **Tier 2 — Controlled local models:** Compact ternary models (roughly 35 MB to 120 MB using three-value weights) can phrase prose more flexibly than fixed templates. Left alone they still wander, so they sit behind prefix-trie token masks and recall checks that stop output whenever an unverified claim slips in.
- **Tier 3 — Frontier and standard quantized models:** Larger 4-bit builds (400 MB to 5 GB) and cloud models excel at rough brainstorming and messy synthesis. On a tight phone or tablet partition they crowd out working space, and their habit of sounding helpful pushes them to paper over gaps in source records.

## 2. Where Each Tier Wins

### Record Custody and Shifting Rules

When rules change from one turn or day to the next, a state machine treats every transition as an explicit edge. If two documents disagree, the tool flags the mismatch and stops. You can inspect the exact rule that fired instead of guessing why a sampler picked one word over another.

### Constrained Phrasing

Fenced local models work best as a narrow middle layer. Let deterministic code hold the schema, dates, and citations, then let a masked model stitch connective prose only along allowed token paths. That split keeps tone natural without handing factual authority to next-token prediction.

### Open Exploration

Unconstrained models earn their keep early in a project, when you want rough analogies, counterarguments, or quick reframings. The trouble starts when those drafts quietly graduate into reference archives without being stripped back down to verified claims.

## 3. Handoff Pattern

A clean boundary between layers takes only a few lines of glue logic:

```js
function runStep(seed, record, rules) {
  const missing = rules.required.filter((k) => !(k in record));
  if (missing.length) return { status: "MISSING", fields: missing };
  const next = (seed * 48271) % 2147483647;
  return { status: "OK", seed: next, note: rules.pick(next, record) };
}
```

Any gap halts before prose generation starts. Only verified slots pass downstream, whether the next stage is a template slot or a masked local sampler.

## 4. Why a Corkboard That Hums Matters

A strict audit pipeline feels grim if entering it feels like filling out tax forms. Starting on a tiny spatial board—cards arranged across three visual layers, muted until asked, capped below 680 Hz so tones stay warm and unobtrusive—lowers the friction to sit down and sort half-formed thoughts.

Keeping the footprint tiny and deleting the temporary working copy after exporting a snapshot also teaches good habits. You do not need a cloud cluster or a noisy dashboard to think clearly. Sometimes the right entry point to rigorous software is just a corkboard that hums.
