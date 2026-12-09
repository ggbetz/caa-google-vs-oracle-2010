---
title: Dynamic Project Plan
owner: project-manager
profile: systematic
---

# How To Use This Plan

This plan defines current and near-term work. It grows iteratively — start with a few tasks, add more as work unfolds.

**Status markers**: `[ ]` planned, `[~]` delegated / in progress, `[x]` completed

**Task format**: One task per line, short verb phrase. Optional tags in parentheses:
- `agent:` project-manager | research-assistant | annotator | mapper | reconstructor | governance-steward | review-lead
- `milestone:` M0–M8, M<n>, R<n>

**As you work**: Mark progress, adapt dynamically, delete obsolete tasks (keep `[x]` tasks in place until their milestone is reached), reopen completed ones when later work warrants it, add new tasks or milestones, make generic tasks concrete with specific targets (file names, section IDs, page ranges).

# Current Project Phase

*Label:* complete (M0–M8 reached; stable baseline CAA of the whole corpus)

*Legend:* nascent (initialization) → growing (building toward first viable prototype) → mature (iterating with fallback) → complete (stable)

# Order and Slicing

**Order** (fixed): synopsis → sections → map → annotations → reconstructions → formalization. The map leads: annotations mark the mapped arguments and claims and follow its relations. Change the order only by RFC.

**Slicing** (your choice, unless the charter sets it): run this order on one slice at a time, or each step on the whole corpus before the next, or one pilot slice first and then the whole corpus. Prefer slices for a long corpus of loosely connected texts, the whole corpus for a short or tightly interlocked one.

*Slicing:* whole corpus, step by step — the corpus is one short, tightly interlocked motion (299 lines; charter Round 3).

# Project Milestones

Each milestone covers a part of the corpus (a slice or the whole corpus); name it in the milestone line. A milestone counts as reached only when the named validators show no errors for that part (definition of done — attach validator output when marking complete). Validators check all of `work/`; errors outside the milestone's part don't block it.

**Adapting milestones.** Revise milestones freely — reword, split, merge, add, re-sequence, redefine what counts as reaching one. They're your tool for tracking progress toward the spec. Three limits: never edit `work/spec.md` (if it needs to change, propose an RFC via the governance-steward — `invariants.md §4`); keep the artifact order above; and keep milestones honest — reaching one must mean real progress on actual spec requirements, so that finishing them all means the spec is met. Milestones measure coverage, not freeze points: reaching the reconstruction or formalization milestones may reopen the synopsis, annotations or map, and such revision tasks belong in the plan like any other.

**Restructuring milestones.** An accepted major revision opens one: `R<n> <what changes>`, with the current `just all-stats` and the numbers you expect to drop. While it is open, validate checks may be red; lint stays green. It closes when `just all-validate` is green again and the review-lead confirms the finding is resolved; a consolidation pass follows.

- [x] **M0** Project initialized — `just corpus-lint` green; charter exists (follow-ups applied: M5 redefined, whole-corpus slicing recorded); synopsis stub created
- [x] **M1** Corpus surveyed and sectioned: coarse synopsis + sections-only annotation file — `just synopsis-lint`, `just annotation-lint`, `just annotation-validate` green
- [x] **M2** Argument map of the whole corpus: key claims and central arguments, no `annotation_ids` yet — `just map-lint`, `just map-validate` green. Initial 13 nodes; interpretive decisions in RFC 0001 (C.2 Dalvik strategic theme, irony independent, 12(e) genuine alternative, two theories in one node).
- [x] **M3** Annotations aligned with the map: mapped spans marked, relations wired, `annotation_ids` added — M2 validators plus `just annotation-lint`, `just annotation-validate`, `just alignment-validate` green
- [x] **M4** Reconstructions of the main arguments, no formalization yet — M3 validators plus `just reconstruction-lint`, `just reconstruction-validate` green. All map arguments reconstructed except mapping-device bridges; edges grounded via bridge/specialization arguments.
- [x] **M5** Formalization of all root-adjacent arguments plus select key arguments (charter scope/scale deviations) — `just formalization-lint`, `just formalization-validate` green. 9 of 11 formalized with shared vocabulary; No Discovery Excuse and Irony skipped (peripheral, conclusions enter the bridge by statement identity).
- [x] **M6** Baseline CAA coverage for entire corpus — `just all-validate` green (2026-12-09: 0 errors, 0 warnings). 14 sections, 8 arguments + 6 claims spanned, 11 map arguments, 1 connected component. Consolidation pass done (review: 0 major, 11 minor; all fixed).
- [x] **M7** Consolidated CAA with baseline quality — `just all-validate` green; review-lead confirmed all 32 `all-evaluate` judgment questions answered with evidence; no Accumulation, Near-duplicates or Comment-bulk flaw (watch item: ~35% comment ratio, contentful decision documentation).
- [x] **M8** CAA fully meeting the RRS in spec.md — as M7, against the full RRS; review found no spec inconsistencies; the one spec-adjacent wrinkle (five annotation relations mediated by spanless mapping-device arguments) is documented and accepted in the RFC 0001 addendum.

---

# Current Sprint

<!-- Active work: 2-4 tasks you're working on right now -->

*(none — all milestones reached)*

# Next Up

<!-- Queued for near future: 5-10 tasks for the upcoming cycles -->

*(none — see Backlog for watch items)*

# Backlog

<!-- Longer-term ideas and milestone-related work -->

- Watch items from the M7 review (non-findings): ~35% comment ratio in Argdown files (move settled decision narratives to RFCs if the corpus grows); the three spanless mapping-device arguments (<Count VIII Fails to State a Claim>, <Inexcusable Pleading Failure>, <Direct-Theory Specialization of the How-Pleading Requirement>) if annotation-coverage rules ever change.
- Any future revision of synopsis, annotations, map or reconstructions: schedule as a task here and route major changes through an RFC; re-run the consolidation pass after any R-milestone.

# Completed history (summary)

- M1: survey (work/tmp/survey-m1.md), synopsis, 14-section partition.
- M2: map v1 (13 nodes); RFC 0001 (central claims + four interpretive decisions).
- M3: 13 spans with verbatim map labels, 16 relations; 8 arrows flipped to `<+`; annotation_ids on all nodes; alignment 100%.
- M4: pilot (Twombly/Iqbal, How-Pleading, Direct) + second batch (Vicarious, Bridge, No Discovery Excuse, Irony, Rule 12(e), Vagueness Charge); ungroundable edges resolved via <Inexcusable Pleading Failure>; Dalvik claim-to-claim edge removed (Z3), content kept as <Vagueness Charge> premise (4).
- M5: <Inexcusable Pleading Failure> reconstructed; 9 arguments formalized (SMT-LIB, shared vocabulary); how-pleading restructured for deductive usability.
- M6 consolidation: R1 theory-relative deficiency conclusions (removed count-level equivocation); <Direct-Theory Specialization of the How-Pleading Requirement> added and reconstructed (Z3-verified entailment via two implicit bridge premises); R2 gist fix; R3 five mediated annotated supports dropped with yml comments (accepted deviation, RFC 0001 addendum); R4 stale-state cleanup; R5–R10 wording/tag fixes; RFC 0001 addendum; all-validate 0/0.
- M7/M8: follow-up review confirmed all fixes, answered all judgment questions, no flaw findings.
