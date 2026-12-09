# Argumentative Synopsis — Google's Motion to Dismiss Count VIII (Dkt. 33)

Corpus: `corpus/Oracle v. Google — Motion to Dismiss Count VIII (Dkt. 33).md`
(299 lines). Memorandum of Points and Authorities, King & Spalding for Google
Inc., N.D. Cal. No. 3:10-cv-03561-WHA, filed 2010-10-04. Author: Google
(defendant/movant). All line locators below refer to the corpus file.

**Status: completed baseline synopsis of the whole corpus.** The label
vocabulary coined below ([Dismiss Count VIII], [Vagueness of Count VIII],
[No Discovery Excuse], etc.) is in active reuse in the annotations and the
argument map. Major interpretive decisions flagged here as open questions have
been resolved in RFC 0001 (`work/rfcs/0001-central-claims-and-interpretive-
decisions-for-the-map.md`) and are summarized under "Resolved interpretive
questions" below; the map and reconstructions refine the structure further
(bridge arguments, rule specialization) beyond the coarse outline kept here.

## Central thesis / key issue

**[Dismiss Count VIII]**: Count VIII of Oracle's Complaint fails to state a
claim for copyright infringement under Fed. R. Civ. P. 8(a)(2) as construed by
*Twombly/Iqbal*, because its allegations are impermissibly vague and conclusory,
so the Court should dismiss Count VIII — *(central claim; resolved, see RFC
0001)*.

**[More Definite Statement Alternative]**: If the Court declines dismissal, it
should order a more definite statement under Rule 12(e) specifying the accused
works, infringing acts and dates (*Sega v. Accolade*) — *(central claim;
resolved as a genuine alternative, see RFC 0001, decision 3)*.

Central disputed questions:

- Does Count VIII plead sufficient factual matter under *Twombly/Iqbal* — i.e.,
  does it identify *which* Google works are accused and *how* they infringe — or
  is it a bare recitation of legal elements?
- Which portion of the heterogeneous Android platform (11M+ lines of code,
  thousands of components) is accused of infringing the two registered Java
  works (the "Asserted Copyrights")?
- Does Compl. ¶ 40's "obtain and use" language state any § 106 exclusive right
  at all, and are third-party infringement and Google's inducement pleaded with
  the specificity *Perfect 10 v. Visa* requires?
- Can Oracle excuse its vagueness by invoking discovery, given that all Android
  materials are publicly available?
- If dismissal is denied, what specification of works, acts and dates must a
  more definite statement supply?

## Argumentative outline

A. **Formal apparatus** — introductory remark (caption, TOC, table of
   authorities, notice of motion). The motion requests dismissal of Count VIII
   or, alternatively, a more definite statement. [l. 1–98]

B. **[Vagueness of Count VIII] Introduction** — main argument (framing):
   Android is a publicly available, open-source platform; Count VIII is "so
   vague and general" that Google cannot determine (a) which portion of the
   Android "platform" is accused, (b) how Google infringed the two registered
   Asserted Copyrights, (c) how any "users" infringed, (d) how Google
   "encouraged, induced, caused, [or] materially contributed to" third-party
   **[Irony Argument]**: Android's full publicity means
   Oracle had every relevant fact yet still pleaded in vague generalities.
   The irony argument is kept as an independent argument line, parallel to
   (not inside) the [No Discovery Excuse] point of D.3 (RFC 0001, decision 2).
   [l. 101–115]

C. **Factual background** — supporting evidence / expository background
   (Google concedes sufficiency must be judged on the pleading itself, l. 120).
   [l. 118–161]

   C.1. **[Android Open-Source Platform] The Android Platform** — historical
   evidence for Android's openness: OHA formed Nov 2007 (34, now 78 companies);
   releases under Apache Software License 2.0 (most code 2007, remainder Oct
   2008); v2.2 has 11M+ lines of code and thousands of components (SDK, kernel,
   libraries, application framework, applications, Android Runtime); all source
   and documentation publicly downloadable. Supports B's irony argument and the
   dismissal arguments below. [l. 122–135]

   C.2. **[Dalvik Not Specifically Accused] The Dalvik Virtual Machine** —
   expository background with a strategic undertone: virtual machines are a
   common technique (p-code, Python, Java); Dalvik is custom-built, optimized
   for mobile devices, independently developed by Google/OHA, relies on the
   Linux kernel, and its class libraries incorporate a subset of Apache Harmony
   (a clean-room open-source Java implementation). Dalvik is referenced in the
   Complaint but "not specifically accused" (l. 139). Resolved (RFC 0001, decision 1, as revised in consolidation):
the passage is a strategic defense theme, mapped as claim [Dalvik Not
Specifically Accused]; its bearing on the vagueness charge is carried at
premise level — as premise (4) of the mapped argument <Vagueness Charge> —
rather than as a claim-to-claim edge. [l. 137–145]

   C.3. **[Count VIII's Operative Allegations] Oracle's Copyright Claim** —
   evidence for the vagueness charge: Oracle bought Sun (Jan 2010) and owns
   Java copyrights; the two registered Asserted Copyrights (Ex. H: "Java 2
   Standard Edition 1.4", "Java Standard Edition, Version 5.0"), which appear
   to relate to Sun materials open-sourced in 2006–2007. Quotes the operative
   paragraphs and parses them into a **direct-infringement theory** (¶ 39:
   Google copied/prepared/published/distributed copyrighted work, portions, or
   derivative works; Android infringes; not licensed) and a
   **vicarious-liability theory** (¶ 40: users "must obtain and use"
   copyrightable Java portions; Google induced/caused/materially contributed).
   Google characterizes both as "mere conclusory statements"; no specific
   Google work or type of work is identified anywhere in Count VIII. Resolved
   (RFC 0001, decision 4): the two theories (¶ 39 direct, ¶ 40 vicarious) are
   mapped as two claims in one node [Count VIII's Operative Allegations];
   the inducement-vs-contributory distinction is left open.
   [l. 147–161]

D. **Oracle Fails To State A Claim For Copyright Infringement** — main
   argument (dismissal). [l. 163–200]

   D.1. **[Twombly/Iqbal Pleading Standard] The Applicable Pleading
   Requirements Are Well-Settled** — rule statement: Rule 8(a)(2) plus
   *Twombly/Iqbal* require plausible-on-its-face factual matter; labels,
   conclusions and formulaic element recitations are insufficient; this
   district (including this Court) applies this to copyright claims
   (*Miller v. Facebook*). [l. 165–167]

   D.2. **[How-Pleading Requirement] Proper Pleading of Copyright Infringement
   Requires Sufficient Factual Allegations Describing the Alleged
   Infringement** — rule instantiation for copyright: ownership + § 106
   violation (*A&M Records v. Napster*); *Miller* and *Cutler* dismissed
   complaints lacking allegations of *how* infringement occurred; Rule Form 19
   models pleading the copyrighted work, the infringing work, and how the
   infringement occurred. [l. 169–175]

   D.3. **[Direct Claim Deficient] Oracle's Claim For Copyright Infringement Is
   Deficient** — main argument, application branch 1: Oracle's three direct
   allegations do not identify (i) the type of copyrighted work copied,
   (ii) whether whole works, portions, or derivatives are copied, (iii) any
   specific Google work or even the type of material, or (iv) how infringement
   occurred — a bare recitation of § 106 elements (*Iqbal*); no allegation that
   any Google work is a copy of or substantially similar to the Sun/Oracle
   works (Form 19 test); compounded by Android's size and heterogeneity (no
   indication which part infringes). Closes with the
   **[No Discovery Excuse]** point: all Android materials are public, so
   Oracle cannot justify vagueness by needing discovery; Rule 11(b)(3)
   required a pre-filing good-faith evaluation. [l. 177–194]

   D.4. **[Vicarious Claim Deficient] Oracle's Claim For Vicarious Copyright
   Liability Is Also Deficient** — main argument, application branch 2:
   vicarious liability requires pleading third-party infringement plus the
   defendant's knowledge/inducement (*Perfect 10 v. Visa*); Oracle alleges only
   that users "must obtain and use" Java portions, but "obtaining" and "using"
   are not § 106 exclusive rights; no third-party works, no specific third-party
   acts, and no alleged acts of Google inducing such acts are identified.
   [l. 196–200]

E. **[More Definite Statement Alternative] Google Is Entitled To A More
   Definite Statement** — alternative main argument (Rule 12(e)): resolved
   (RFC 0001, decision 3) as a genuine alternative claim with its own mapped
   argument <Rule 12(e) More Definite Statement> (via *Sega v. Accolade*),
   resting on the shared vagueness facts ([Vagueness of Count VIII]) rather
   than being a mere consequential remedy of D: the
   Complaint is so vague Google cannot reasonably respond; *Sega v. Accolade*
   ordered specification of the particular works, the acts constituting
   infringement, and the dates; Oracle should at minimum identify the copied
   works/portions/derivatives and the infringing acts, and — extending the
   relief to the vicarious theory — the third-party acts and Google's alleged
   inducing acts. [l. 202–208]

F. **Conclusion** — recapitulation: reiterates the vagueness of the
   allegations; renews the twofold request (dismiss, or more definite
   statement). [l. 210–228]

G. **Footnotes** — supporting record citations (OHA, Apache license,
   judicial-notice materials); evidentiary apparatus, no independent
   argumentative line. [l. 229–299]

## Presumed overall argumentative structure

- Two branches from the central thesis: the dismissal branch (D) rests on a
  two-step rule chain (D.1 general pleading standard → D.2 copyright-specific
  "how" requirement) applied to two theories (D.3 direct, D.4 vicarious);
  the alternative branch (E) is a fallback relief request, supported by the
  same vagueness facts (B, C.3) rather than by an independent legal theory.
- The factual background C.1 and C.3 do argumentative work: C.1 (openness,
  scale) supports B's irony argument and D.3's [No Discovery Excuse]; C.3
  supplies the quoted allegations that all deficiency arguments operate on.
- C.2 (Dalvik/Harmony) is expository in tenor but carries a strategic
  defense theme ([Dalvik Not Specifically Accused]); its bearing on the
  vagueness charge is mapped at premise level (see C.2 above).

Mapping refinements beyond this coarse outline (see the map header comment in
`work/reconstructions/map.argdown`): the two deficiency arguments D.3/D.4
jointly support a bridge argument <Count VIII Fails to State a Claim>, which
in turn supports [Dismiss Count VIII] — neither alone entails it; likewise
<Inexcusable Pleading Failure> carries the no-discovery and irony conclusions
into dismissal; and a rule-specialization bridge <Direct-Theory
Specialization of the How-Pleading Requirement> mediates between the general
how-pleading requirement and its direct-theory instance.

## Resolved interpretive questions (see RFC 0001)

All questions formerly listed here as open were decided in RFC 0001
(`work/rfcs/0001-central-claims-and-interpretive-decisions-for-the-map.md`,
accepted 2026-12-09) and in later consolidation:

- **Status of C.2 (Dalvik)**: resolved as a strategic defense theme, mapped
  as claim [Dalvik Not Specifically Accused]; after consolidation its bearing
  on the vagueness charge is carried at premise level (premise (4) of
  <Vagueness Charge>), not as a claim-to-claim edge.
- **Two theories or more?** Resolved as two theories in one node:
  [Count VIII's Operative Allegations] states both the direct (¶ 39) and the
  vicarious (¶ 40) theory; the inducement-vs-contributory distinction is left
  open, as the corpus uses the terms interchangeably.
- **Irony argument's role**: resolved as an independent argument, kept as a
  separate node parallel to (not inside) [No Discovery Excuse].
- **Relief structure**: resolved as a genuine alternative — [More Definite
  Statement Alternative] is a second central claim with its own argument
  (<Rule 12(e) More Definite Statement>, via *Sega v. Accolade*), resting on
  the shared vagueness facts.
- Added during M4–M6 (not anticipated in the original outline): the bridge
  arguments <Count VIII Fails to State a Claim> and <Inexcusable Pleading
  Failure>, and the rule-specialization bridge <Direct-Theory Specialization
  of the How-Pleading Requirement> (see the map header comment).
