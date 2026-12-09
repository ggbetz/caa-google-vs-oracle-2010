---
title: "RFC 0000: Project Charter"
status: living
owner: governance-steward
---

# RFC 0000: Project Charter

This charter records the onboarding decisions behind `work/spec.md`. The
spec itself is authoritative for what the rules *are*; this charter records
*where they came from* and *what was considered*.

The principal's interview answers are recorded here verbatim — the
charter is the audit trail of onboarding; there is no other record of the
interview. The onboarding agent's close-out check requires a Section
Decision row per parameter section and a Compiled Sources entry per
source; a decision without a recorded answer fails it.

## Profile

- Chosen profile: systematic (2026-12-09)
- Corpus at onboarding time: one file, `corpus/Oracle v. Google — Motion to Dismiss Count VIII (Dkt. 33).md` (299 lines, ~5,400 words) — Google Inc.'s 2010 motion to dismiss Count VIII of Oracle's copyright complaint (N.D. Cal.), arguing failure to state a claim (direct infringement, vicarious liability; Rule 12(b)(6)) and entitlement to a more definite statement (Rule 12(e)).
- Map colours: none (mapper's choice, profile default)

## Section Decisions

One row per parameter section of the spec.

| Section | Decision | Principal's answer (verbatim) | Rationale |
|---|---|---|---|
| goals | profile default | keep | "Keep baseline (Recommended)" — plausibility-first CAA with annotations, one connected map, logical reconstructions. |
| rationality-standard | profile default | keep | "Keep baseline (Recommended)" — deductive validity in classical logic. |
| documentation | profile default | keep | "Keep baseline (Recommended)" — major decisions in RFCs only. |
| scope | deviation | "Baseline + formalization rule (Recommended)" | Principal's framing requirement: "all arguments directly supporting or attack a main/central (root) claim must be formalized." Spec: all root-adjacent arguments and claims reconstructed and formalized; only genuinely minor auxiliary arguments may skip standard-form reconstruction. |
| scale | deviation | "Baseline + fine-scale rule (Recommended)" | Mirrors the scope wish: fine-scale reconstruction (intermediate conclusions, consistent formalizations) required for all root-adjacent arguments; coarse-scale permitted only elsewhere. |
| exactness | deviation (clarifying) | "Adopt wording (Recommended)" | R6 consistency check: root-adjacent arguments added to the high-precision requirement, since Scope/Scale already require their formalization. |
| accuracy | profile default | keep | "Keep baseline (Recommended)" — systematic over exegetic accuracy; traceability with map-conforming annotations. |

## Compiled Sources

None. (Round 1: "No extra sources (Recommended)".)

## Follow-ups for the Plan

- Milestone M5 is redefined: formalization covers all arguments directly supporting or attacking a main/central (root) claim, plus select other key arguments (basis: Section Decisions scope and scale; spec Scope/Scale Requirements).
- Slicing: whole corpus step by step — the corpus is one short, tightly interlocked motion (299 lines); principal chose "Whole corpus (Recommended)" (basis: Round 3 answer).
