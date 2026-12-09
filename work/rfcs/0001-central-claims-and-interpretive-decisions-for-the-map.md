---
title: "RFC 0001: Central claims and interpretive decisions for the map"
status: accepted
owner: governance-steward
---

# Context

Spec Documentation requirement: major interpretative decisions — the
identification of the central claims, and any choice among plausible
interpretations of central arguments — must be recorded in an RFC. The map
(`work/reconstructions/map.argdown`) and the synopsis
(`work/synopsis.md`) already embody such decisions, made by the synopsis
author and the mapper as working hypotheses and integrated into validated
artifacts (map-lint, map-validate, annotation-validate green). This RFC
records them ex post so the decision trail is explicit and revisable.

Affected: corpus `corpus/Oracle v. Google — Motion to Dismiss Count VIII
(Dkt. 33).md` (Google's Rule 12(b)(6)/12(e) motion, N.D. Cal. 3:10-cv-03561-WHA,
filed 2010-10-04); map `work/reconstructions/map.argdown`; synopsis
`work/synopsis.md`; annotations in
`work/annotations/Oracle v. Google — Motion to Dismiss Count VIII (Dkt. 33).yml`.

# Proposal

Documentation only — no artifact changes. Classify: **clarifying**
(records decisions already integrated; alters no goals, targets or standards).

## Central claims

Two central claims, both anchored at the Conclusion (corpus l. 210–228;
annotation spans `C-dismiss-count-viii` at "Accordingly, the Court should
dismiss Count VIII of the Complaint," and `C-more-definite-statement-alternative`
at "or, in the alternative, should require Oracle to provide a more definite
statement of its copyright claims."):

1. **[Dismiss Count VIII]** (corpus l. 212): Count VIII fails to state a claim
   for copyright infringement under Fed. R. Civ. P. 8(a)(2) as construed by
   *Twombly/Iqbal*, so the Court should dismiss it.
   - Why central: it is the motion's principal requested relief, restates the
     Conclusion verbatim, and is the root the entire dismissal branch
     (D.1–D.4) supports; it carves up the answer space to the main question
     ("what should the Court do with Count VIII?").
2. **[More Definite Statement Alternative]** (corpus l. 212): if dismissal is
   declined, the Court should order a more definite statement under
   Rule 12(e).
   - Why central: the Conclusion presents it as the explicit alternative
     relief ("or, in the alternative"); together the two claims exhaust the
     relief requested, giving a small, mutually exclusive partition of the
     logical space at the chosen (coarse) scale.

Method basis for this partition: central claims are the nodes that faithfully
restate the text's main propositions at their intended strength
(Section-IV_D_ACCURACY.md:48–49) and divide the space of answers to the main
question at the chosen granularity (Section-IV_B_SCALE.md:52, 59). Side
material (footnotes, factual background G/C) is not promoted to central
claims.

## Interpretive decisions (alternatives considered → choice made)

Each was flagged as a working hypothesis in the map header; the rejected
alternatives are the "open interpretive questions" of `work/synopsis.md`.

1. **C.2 Dalvik passage (l. 137–145)** — is it (a) purely expository
   background, or (b) a strategic defense theme (independent development /
   clean-room Harmony undertone that undercuts the infringement narrative)?
   **Chosen: (b)** — mapped as claim [Dalvik Not Specifically Accused]
   bearing generously on the vagueness charge (sketch edge into
   [Vagueness of Count VIII]). Rationale: the passage closes on "not
   specifically accused" (l. 139), which only does argumentative work under
   reading (b); a purely expository reading would leave the claim idle in the
   map. **Provisional**: the edge is a generous sketch edge and the first
   candidate for revision if reconstruction shows no argumentative work.
   *Superseded (M6 review, minor R11; see Addendum):* the provisional
   claim-to-claim edge `[Dalvik Not Specifically Accused] +>
   [Vagueness of Count VIII]` was removed — Z3 rejects the entailment, since
   the point bears only on the vagueness claim's first conjunct. The
   node-status choice ((b) strategic, claim retained as context) stands; the
   dialectical content is preserved at premise level as premise (4) of
   `<Vagueness Charge>` (formula `dalvik_not_accused`).
2. **Irony argument (B, l. 114)** — independent argument, or mere rhetoric in
   service of [No Discovery Excuse] (l. 194)? **Chosen: independent** — kept
   as a separate node `<Irony Argument>` supporting [Dismiss Count VIII],
   with its own premise [Android Open-Source Platform], parallel to (not
   inside) `<No Discovery Excuse>`. Rationale: the text states the publicity
   point twice with distinct propositional content (rhetorical flourish at
   l. 114; discovery justification at l. 194); merging them would overstate
   neither but lose the independence of the reductio.
   *Confirmed (M6 review, minor R11):* irony and [No Discovery Excuse] feed
   the shared bridge argument `<Inexcusable Pleading Failure>`, which
   supports [Dismiss Count VIII]; see Addendum.
3. **Relief structure** — is E (Rule 12(e)) a genuine alternative claim with
   its own supporting argument, or a consequential remedy demanded by the same
   vagueness premise that drives D? **Chosen: genuine alternative** —
   [More Definite Statement Alternative] is a second central claim supported
   by its own argument `<Rule 12(e) More Definite Statement>` (via *Sega v.
   Accolade*), which rests on the shared vagueness facts
   ([Vagueness of Count VIII], fed by [Count VIII's Operative Allegations],
   [Android Open-Source Platform], [Dalvik Not Specifically Accused]).
4. **Two theories or more (C.3, ¶¶ 39–40)** — does Count VIII plead a direct
   theory and a vicarious theory, or additionally distinct
   contributory-liability theories (inducement / material contribution)?
   **Chosen: two theories in one node** — [Count VIII's Operative Allegations]
   states both theories (¶ 39 direct, ¶ 40 vicarious) in a single claim node;
   the inducement-vs-contributory distinction is left open because the corpus
   itself uses "vicarious" and "contributory" interchangeably (l. 161, 200).
   Supporting arguments are kept separate: `<Direct Claim Deficient>` (D.3)
   and `<Vicarious Claim Deficient>` (D.4), each fed by the shared allegation
   node. If a later reconstruction needs finer granularity, splitting the
   node (or the deficiency points of D.3 — type of work, whole/part/
   derivative, specific Google work, how — per the map's governance note) is
   the revision path.
   *Confirmed (M6 review, minor R11):* linked support is modeled via the
   bridge argument `<Count VIII Fails to State a Claim>` (premises
   [Direct Claim Fails], [Vicarious Claim Fails], and an implicit
   only-two-theories premise) → [Dismiss Count VIII]; the intermediate claim
   was retitled [Count VIII Fails to State a Claim on Both Theories] to avoid
   a title collision. See Addendum.

## Provisional elements and revision candidates

> **Superseded (M6 review, minor R11).** The list below reflects the map as
> drafted at M3/M4, not its settled state. The Dalvik sketch edge was removed
> (Z3 rejects the entailment; content preserved as premise (4) of
> `<Vagueness Charge>`); the hypothesised edges into [Dismiss Count VIII]
> were replaced by mediated support through the bridge arguments
> `<Count VIII Fails to State a Claim>` and `<Inexcusable Pleading Failure>`
> (see Addendum). Kept for the decision trail; consult the map header for
> the current structure.

The map marks hypothesised support edges with `// hypothesised` comments and
one `// generous sketch edge`:

- [Count VIII's Operative Allegations] → [Dismiss Count VIII] (hypothesised:
  the bare recitation is itself the charged deficiency).
- [Android Open-Source Platform] → [Dismiss Count VIII] (hypothesised: size
  and heterogeneity mean the pleadings give no indication which part
  infringes) and → [Vagueness of Count VIII] (same rationale).
- [Dalvik Not Specifically Accused] → [Vagueness of Count VIII]
  (generous sketch edge; decision 1 above).

These edges are provisional pending reconstruction-level confirmation; the
Dalvik edge and the "two theories in one node" compression are the priority
revision candidates. Central-claim identification itself is firm: both
central claims are verbatim restatements of the Conclusion's twofold request.

# Method basis

- **Follows** `method/profiles/systematic.md:34`: initial identification of
  the central claims, and any choice among plausible interpretations of a
  central argument, is to be recorded in an RFC (this document).
- **Follows** `method/guidelines/framework_of_reference/Section-IV_B_SCALE.md:52,59`:
  at coarse scale the answer space is partitioned into few, mutually
  exclusive central claim nodes — here exactly two, matching the Conclusion's
  alternative relief requests.
- **Follows** `method/guidelines/framework_of_reference/Section-IV_D_ACCURACY.md:48,49,56,68–72`:
  central claims faithfully restate main propositions at intended strength
  without promoting side remarks; among plausible readings, prefer the one
  fitting the author's overall stance and structural presentation (charitable,
  no unneeded steps) — applied in decisions 1–3; underdetermined distinctions
  (contributory vs. vicarious) are not forced into extra nodes (decision 4).
- **Follows** `method/profiles/systematic.md:3`: this project's systematic
  profile prioritizes systematic strength over strict textual fidelity,
  which licenses the generous Dalvik reading (decision 1) as a flagged,
  revisable working hypothesis.

# Implications

- No changes to `work/spec.md`, `work/plan.md`, CUE constraints, or any
  artifact: the RFC documents decisions already integrated into validated
  artifacts (map-lint, map-validate, annotation-validate passed).
- If any provisional edge is later revised (notably decisions 1 and 4), the
  revision should be recorded as an update or successor of this RFC, per the
  spec's Documentation requirement.
- Project-manager may note in `work/plan.md` that reconstruction work should
  confirm or refute the hypothesised edges listed above.

# Decision

**Accepted** (governance-steward, 2026-12-09). These were content-level
decisions by the synopsis author and mapper, integrated into artifacts that
passed their validation checks; governance records them here without further
principal approval, per the spec's RFC lifecycle for clarifying
documentation of content decisions. No artifact changes were made.

# Addendum (M6 consolidation, 2026-12-09)

Recorded by governance-steward after the M6 review (minor R11) found that
this RFC no longer matched the settled state of the map. Original text above
is kept intact, with superseded parts marked in place. Classification:
**clarifying** (documentation of decisions already integrated into validated
artifacts; alters no goals, targets or standards).

## Status of the original decisions

- **Decision 1 (C.2 Dalvik) — node-status choice stands, edge superseded.**
  The provisional claim-to-claim edge `[Dalvik Not Specifically Accused] +>
  [Vagueness of Count VIII]` was removed: Z3 rejects the entailment, since
  the Dalvik point bears only on the vagueness claim's first conjunct. The
  content is preserved at premise level as premise (4) of
  `<Vagueness Charge>` (formula `dalvik_not_accused`); the claim node is
  retained as context. The "first candidate for revision" provision was
  exercised exactly as foreseen.
- **Decision 2 (irony independent) — confirmed.** The irony argument and
  [No Discovery Excuse] feed the shared bridge argument
  `<Inexcusable Pleading Failure>`, which supports [Dismiss Count VIII]
  (mapping device, no annotation_ids; its normative bridge premise is
  flagged in inexcusable-pleading-failure.argdown, premise (5)).
- **Decision 4 (two theories in one node) — confirmed.** Linked support is
  modeled via the bridge argument `<Count VIII Fails to State a Claim>`
  (premises [Direct Claim Fails], [Vicarious Claim Fails], and an implicit
  premise that these are the only two theories pleaded) →
  [Dismiss Count VIII]. The intermediate claim was retitled
  [Count VIII Fails to State a Claim on Both Theories] to avoid a title
  collision.

## New structural decisions recorded

- **How-pleading rule chain is mediated.** The support from
  `<How-Pleading Requirement>` to `<Direct Claim Deficient>` runs through
  `<Direct-Theory Specialization of the How-Pleading Requirement>` — a
  reconstructed argument whose two implicit bridge premises make the
  inference a Z3-verified entailment (premise: the general requirement
  [Copyright How-Pleading Requirement]; conclusion: the direct-theory rule
  instance [How-Pleading Rule, Direct Theory]). The vicarious side is
  unaffected (its element-omission rule comes from *Perfect 10*, not the
  how-pleading chain).
- **Bridge arguments as mapping devices.** `<Count VIII Fails to State a
  Claim>` and `<Inexcusable Pleading Failure>` are mapping devices not
  derived from annotated spans, so they carry no annotation_ids. They model
  jointly mediated support that no single claim-to-claim or direct edge
  expresses.

## Accepted annotation-deviation decision

Five annotated supports that the map mediates through unreconstructed or
spanless mapping-device arguments were dropped from the annotation file
(`work/annotations/Oracle v. Google — Motion to Dismiss Count VIII (Dkt.
33).yml`) and replaced by yml comments naming the mediating arguments:

- [Irony Argument] → [Dismiss Count VIII] (via `<Count VIII Fails to State
  a Claim>` / `<Inexcusable Pleading Failure>`)
- [How-Pleading Requirement] → [Direct Claim Deficient] (via
  `<Direct-Theory Specialization of the How-Pleading Requirement>`)
- [Direct Claim Deficient] → [Dismiss Count VIII] (via the bridge arguments)
- [No Discovery Excuse] → [Dismiss Count VIII] (via
  `<Inexcusable Pleading Failure>`)
- [Vicarious Claim Deficient] → [Dismiss Count VIII] (via `<Count VIII
  Fails to State a Claim>`)

Rationale: the annotation schema cannot express argument-mediated support
(no span to attach the relation to), and the spec's *Accuracy of
Annotations* provides that annotated relations follow the map where it
departs from the text. Consistency check (check-spec-consistency, R3):
consistent — the annotated relations were revised together with the map and
the decision is documented here, which is exactly the pattern R3 requires;
no parameter section changes, so no breaking change.

## Implications (addendum)

- No spec, plan, CUE or other artifact changes accompany this addendum; the
  map header comments, annotation yml comments, and reconstructions already
  embody the decisions recorded above.
- The "hypothesised edges" list in the original proposal is superseded; see
  the marking above it. Future edge revisions should still be recorded here
  or in a successor RFC.
