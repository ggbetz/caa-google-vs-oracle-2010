# Assessment of the CAA against the Overfitting Dicta criteria

Source: Google's Motion to Dismiss Count VIII, *Oracle v. Google* (N.D. Cal. 2010, Dkt. 33). CAA assessed: `work/synopsis.md`, the annotation file, `work/reconstructions/map.argdown`, `work/reconstructions/arguments/*.argdown`, with the RFCs as context. Criteria: `benchmark/overfittingdicta/criteria.json` (17 pathways, 156 criteria).

**About the scale.** The 0–3 scale used here is my own reconstruction of the benchmark's scale, which is not published: 3 = explicit, correct, in the right role; 2 = present and correct but implicit, compressed, or detached from the pathway's role; 1 = trace only (annotation or summary, not used in the analysis); 0 = absent or wrong. Points found only in the annotations are capped at 2. These totals are **not directly comparable** to the benchmark's published scores for prose answers.

## Scores

| Pathway | Title | Score | Max | % |
|---|---|---:|---:|---:|
| P01 | Pleading Sufficiency and Fair Notice in Light of Public Access to Android | 32 | 36 | 88.9 |
| P02 | Copyright Infringement Pleading Requirements Under Rule 8 | 31 | 36 | 86.1 |
| P03 | Application of Copyright Pleading Requirements to Oracle's Allegations | 32 | 39 | 82.1 |
| P04 | Failure to Identify the Type of Copyrighted Material Allegedly Copied | 16 | 21 | 76.2 |
| P05 | Failure to Specify the Scope of Alleged Copying | 9 | 12 | 75.0 |
| P06 | Insufficient Identification of the Accused Google Work | 12 | 12 | 100.0 |
| P07 | Insufficient Factual Allegations of Direct Infringement | 23 | 27 | 85.2 |
| P08 | Failure to Plead a Relationship Between the Protected and Accused Works | 12 | 15 | 80.0 |
| P09 | Prefiling Investigation and the Absence of a Justification for Vague Pleading | 11 | 12 | 91.7 |
| P10 | The §106 Ground for Dismissing the Vicarious-Liability Claim | 32 | 39 | 82.1 |
| P11 | Three Additional Omissions Yield a Theory-Level Pleading Conclusion | 27 | 30 | 90.0 |
| P12 | Why the Court Should Order a More Definite Statement | 46 | 48 | 95.8 |
| P13 | Minimum Direct-Infringement Particulars | 10 | 15 | 66.7 |
| P14 | Additional Protected Works and Registrations If Oracle Relies on Them | 2 | 12 | 16.7 |
| P15 | Identifying Third-Party Infringing Acts and How They Infringe | 15 | 21 | 71.4 |
| P16 | Identifying Google's Acts Giving Rise to Liability for Third-Party Infringement | 14 | 18 | 77.8 |
| P17 | Dismissal of Count VIII Based on Defective Infringement Theories | 65 | 75 | 86.7 |
| **Total** | | **389** | **468** | **83.1** |

## Pathways

### P01: Pleading Sufficiency and Fair Notice in Light of Public Access to Android (32/36)

*Question tested:* How does Google get from the two pleaded theories to its opening claim of inadequate pleading and notice, and what does access add?

The CAA answers this well at the level of content: <Vagueness Charge> takes the two theories (via [Count VIII's Operative Allegations]) to the four unknowns, stated verbatim in its conclusion, and <Irony Argument> captures what access adds (failure is 'striking and telling'). But the Introduction's inference from the unknowns to inadequate pleading and lack of notice is not drawn: the vagueness claim is tagged #mds and feeds only the 12(e) branch, and the access point goes to dismissal through a separate bridge.

Criteria rated below 3:

- **X_WORKS** (Asserted-work baseline: the two Exhibit H registrations): **2** [annotation]. Baseline correct but stated only in summaries; no reconstruction premise identifies the two Exhibit H works. Evidence: annotations yml S-oracle-copyright-claim summary: 'the two registered Asserted Copyrights (Exhibit H)'; synopsis C.3 names both works. Reconstructions only use the undefined term 'Asserted Copyrights' (vicarious-claim-deficient.argdown (9)).
- **A2_ACCOUNT.b** (¶40's 'thus' attribution to Google, characterized as unexplained): **2** [reconstruction]. The attribution is quoted, and the missing Google acts are stated, but the motion's characterization of the 'thus' as unexplained ('for reasons that are not explained', l. 159) is not captured. Evidence: vicarious-claim-deficient.argdown (2) quotes Google 'has thus induced, caused, and materially contributed ...'; (8) 'no acts of Google that allegedly induced or contributed'.
- **X_INTRO_FAILURE** (Collective inference: the unknowns together yield a count-level pleading or notice failure): **1** [map]. The four unknowns are aggregated into a vagueness claim, but the CAA never draws the Introduction's inference from them to a pleading or notice failure; it deliberately disconnects the vagueness claim from the dismissal line. Evidence: map tags [Vagueness of Count VIII] #mds and routes it only to <Rule 12(e) More Definite Statement>; l. 112 'As a result of these deficiencies, ... fails to meet the pleading standards' is not reconstructed; notice failure (l. 114, 212) is not a node.

### P02: Copyright Infringement Pleading Requirements Under Rule 8 (31/36)

*Question tested:* How does counsel assemble a demand for identified works, acts, and the manner of infringement or participation from the cited rules, form and decisions?

The rule chain is explicit and logically checked: Twombly/Iqbal -> copyright how-pleading precedent (Miller, Cutler) -> Form 19 -> a copyright-specific standard (works, infringing work, how). The precedents are reduced to a rule without their facts, and the standard omits the 'how any party induced or contributed' component, which the CAA routes to Perfect 10 instead.

Criteria rated below 3:

- **A1_MILLER** (Miller v. Facebook: the dismissed allegation and the demand for 'how'): **2** [reconstruction]. Miller's demand for 'how' is captured as precedent-as-rule, but the dismissed allegation ('reproduced and distributed', publishing in the application directory) is nowhere stated. Evidence: how-pleading-requirement.argdown (2) [Copyright How Precedent]: complaints without 'factual allegations regarding how the defendant allegedly infringed ... fail to state a claim (Miller v. Facebook; Cutler v. Enzymes)'.
- **A1_CUTLER** (Cutler: ownership-only pleading dismissed for lack of specific facts about the infringement): **2** [reconstruction]. Cutler is folded into the Miller rule; its distinctive point (a complaint pleading ownership and nothing else, l. 173) is lost. Evidence: how-pleading-requirement.argdown (2) cites Cutler alongside Miller as dismissing for lack of how-allegations.
- **X_THREE_ITEMS.b** (Standard component: the infringing acts, including the accused works): **2** [reconstruction]. The accused-work part is explicit, but 'the alleged acts of infringement' as such is not a component; l. 179's three-item formulation is not annotated or reconstructed. Evidence: how-pleading-requirement.argdown (5): '... the allegedly infringing work ...'.
- **X_THREE_ITEMS.d** (Standard component: how any party induced or contributed): **1** [map comment]. The CAA's standard has no 'how any party induced or contributed' component; it explicitly routes the secondary theory around the how-pleading standard, against l. 179 item (3). Evidence: map header: 'The vicarious side is unaffected: its element-omission rule comes from Perfect 10, not the how-pleading chain'; vicarious-claim-deficient.argdown (6) lists missing Google acts as an omission, not as a pleading-standard component.

### P03: Application of Copyright Pleading Requirements to Oracle's Allegations (32/39)

*Question tested:* Which parts of the three-item formulation does Google apply in the “Because” sentence, to which actors and with what conclusion?

The CAA does not reconstruct l. 179 (the three-item formulation and the 'Because' sentence), which falls outside every annotated span. Its pieces are present in other places (the standard in how-pleading-requirement.argdown, the accused-work and manner omissions in direct-claim-deficient.argdown, the third-party omissions in vicarious-claim-deficient.argdown), but it never shows that Google applies items (2) and (3) to Google and third parties jointly.

Criteria rated below 3:

- **A2_ACCOUNT.b** (¶40's 'thus' attribution to Google, characterized as unexplained): **2** [reconstruction]. The attribution is quoted, and the missing Google acts are stated, but the motion's characterization of the 'thus' as unexplained ('for reasons that are not explained', l. 159) is not captured. Evidence: vicarious-claim-deficient.argdown (2) quotes Google 'has thus induced, caused, and materially contributed ...'; (8) 'no acts of Google that allegedly induced or contributed'.
- **X_THREE_ITEMS.b** (Standard component: the infringing acts, including the accused works): **2** [reconstruction]. The accused-work part is explicit, but 'the alleged acts of infringement' as such is not a component; l. 179's three-item formulation is not annotated or reconstructed. Evidence: how-pleading-requirement.argdown (5): '... the allegedly infringing work ...'.
- **X_THREE_ITEMS.d** (Standard component: how any party induced or contributed): **1** [map comment]. The CAA's standard has no 'how any party induced or contributed' component; it explicitly routes the secondary theory around the how-pleading standard, against l. 179 item (3). Evidence: map header: 'The vicarious side is unaffected: its element-omission rule comes from Perfect 10, not the how-pleading chain'; vicarious-claim-deficient.argdown (6) lists missing Google acts as an omission, not as a pleading-standard component.
- **X_THREE_ITEMS.e** (Synthesis: deriving a copyright-specific pleading standard): **2** [reconstruction]. A standard is synthesized, but the 'Because' sentence (l. 179) that applies it is not reconstructed, so which items are applied to which actors is not shown. Evidence: how-pleading-requirement.argdown (5) [Copyright Pleading Requirement] derived from (3) Form 19 and (4) model-form normativity; (8) [Copyright How-Pleading Requirement].
- **X_MANNER.b** (Manner omission: how users or other third parties infringed): **2** [reconstruction]. Present, but as missing acts rather than missing manner, and in separate arguments, not in the joint 'Because' sentence (l. 179). Evidence: vicarious-claim-deficient.argdown (8): 'no specific acts of any third parties that allegedly infringe'; vagueness-charge.argdown (6) 'how any users ... infringed'.
- **X_MIXED_RESULT** (Joinder: accused-work and manner omissions together defeat the claim): **2** [reconstruction]. The joinder exists theory by theory; the 'Because' sentence's single joinder of accused-work and manner omissions across Google and third parties is not reconstructed. Evidence: direct-claim-deficient.argdown (7)-(11) joins not_specific and not_how into FailsDirect; count-viii-fails-to-state-a-claim.argdown joins theories.

### P04: Failure to Identify the Type of Copyrighted Material Allegedly Copied (16/21)

*Question tested:* How do Exhibit H’s titles and space 6(b) entries support different conclusions about identifying the protected material?

The type-of-material objection is present as one clause of an aggregate premise, but the CAA uses neither footnote 22 (works provisionally accepted) nor footnote 23 (space 6(b): code and documentation/manuals), so the contrast between the titles (identify the works) and the 6(b) entries (several kinds of material, hence unclear which was copied) is lost.

Criteria rated below 3:

- **X_WORKS** (Asserted-work baseline: the two Exhibit H registrations): **2** [annotation]. Baseline correct but stated only in summaries; no reconstruction premise identifies the two Exhibit H works. Evidence: annotations yml S-oracle-copyright-claim summary: 'the two registered Asserted Copyrights (Exhibit H)'; synopsis C.3 names both works. Reconstructions only use the undefined term 'Asserted Copyrights' (vicarious-claim-deficient.argdown (9)).
- **A1_BASELINE** (Provisional protected-work baseline redirects the protected-side objection): **0** [-]. Absent: the CAA does not note that Google provisionally accepts the Exhibit H works and so shifts its objection to the type of material and the accused side. Evidence: Footnote 22 ('appears to identify two specific Sun works that presumably are the subject ...') is covered only by the generic footnotes section summary.
- **A1_KIND** (Which kind of protected material (code, documentation, manuals) was copied): **2** [reconstruction]. Explicit but one clause of an aggregate premise; footnote 23 (Exhibit H space 6(b): 'computer code' and 'documentation and manuals') which gives the objection its point is absent. Evidence: direct-claim-deficient.argdown (3): 'do not identify the type of copyrighted work allegedly copied' (not_wtype).

### P05: Failure to Specify the Scope of Alleged Copying (9/12)

*Question tested:* What does Google do with the disjunction in ¶39, including the question nested within the portions alternative?

The disjunction is captured as a single omission ('whole works, portions or derivative works'), but not analysed, and the nested 'what portions' question is lost.

Criteria rated below 3:

- **A1_EXTENT.a** (Which alternative: whole works, portions or derivative works): **2** [reconstruction]. Explicit but compressed into the aggregate premise; not analysed as a disjunction. Evidence: direct-claim-deficient.argdown (3): 'do not specify whether entire works, portions or derivative works are at issue' (not_wholepart).
- **A1_EXTENT.b** (Which portions, if portions are meant): **1** [reconstruction comment]. Only a trace. Evidence: rule-12e-more-definite-statement.argdown (7) comment mentions the order term 'portion thereof'; the nested '(and, if so, what portions)' of l. 184 is not stated.

### P06: Insufficient Identification of the Accused Google Work (12/12)

*Question tested:* How do the pleading, Oracle’s platform description and the technical background combine in Google’s accused-work objection?

Strong: the bare 'Google's Android infringes' allegation, Android's size and heterogeneity (from the technical background), and an explicit whole-part premise yield [No Indication Which Part]. Oracle's own description of Android as an 'operating system software platform' (Compl. ¶ 12, l. 188), which the pathway's question mentions, is not used, and the openness facts are bundled with the size facts in one premise.

All criteria rated 3.

### P07: Insufficient Factual Allegations of Direct Infringement (23/27)

*Question tested:* How do the district-case analogy and the application of Iqbal each bear on the verbs in ¶39?

The Iqbal leg is explicit: ¶ 39 is a rote § 106 recital, and recitation-only pleading fails under Rule 8 as construed by Twombly and Iqbal. The analogy leg (¶ 39 is 'like the complaints in both Miller and Cutler') is not reconstructed: Miller and Cutler enter only as a general rule, so the two distinct routes the pathway asks about collapse into one subsumption chain.

Criteria rated below 3:

- **A1_MILLER** (Miller v. Facebook: the dismissed allegation and the demand for 'how'): **2** [reconstruction]. Miller's demand for 'how' is captured as precedent-as-rule, but the dismissed allegation ('reproduced and distributed', publishing in the application directory) is nowhere stated. Evidence: how-pleading-requirement.argdown (2) [Copyright How Precedent]: complaints without 'factual allegations regarding how the defendant allegedly infringed ... fail to state a claim (Miller v. Facebook; Cutler v. Enzymes)'.
- **A1_CUTLER** (Cutler: ownership-only pleading dismissed for lack of specific facts about the infringement): **2** [reconstruction]. Cutler is folded into the Miller rule; its distinctive point (a complaint pleading ownership and nothing else, l. 173) is lost. Evidence: how-pleading-requirement.argdown (2) cites Cutler alongside Miller as dismissing for lack of how-allegations.
- **A1_COMPARE** (Analogy: ¶39 is like the complaints dismissed in Miller and Cutler): **1** [annotation]. Only a trace; Miller/Cutler enter only as a general rule via how-pleading-requirement.argdown (2). Evidence: Annotation span A-direct-claim-deficient covers l. 188 ('Like the complaints in both Miller and Cutler'); no reconstruction or map node states the analogy.

### P08: Failure to Plead a Relationship Between the Protected and Accused Works (12/15)

*Question tested:* What does Google extract from the two-book example and how does that produce its copy-or-similarity objection?

Form 19 is reconstructed as identifying the infringing work and the how, but the copy-or-similarity objection (l. 190) appears only in an annotation summary; no argument in the CAA says that Oracle fails to allege that any Google work is a copy of, or substantially similar to, an Oracle work.

Criteria rated below 3:

- **A1_FORM_MODEL.b** (Form 19 as a model that pleads how infringement occurred (copied largely)): **2** [reconstruction]. Form 19 'explains how', but 'copied largely from the plaintiff's book', which is what this pathway extracts, is not stated in any reconstruction. Evidence: how-pleading-requirement.argdown (3): Form 19 'explains how the alleged infringement occurred' (f19_how).
- **A1_COPY** (Model comparison: no work-to-work copying relationship is pleaded): **1** [annotation]. Mentioned in a summary only; the analysis never uses it. Evidence: Annotation summary S-direct-claim-deficient: 'no allegation that any Google work is a copy of or substantially similar to the Sun/Oracle works (Form 19 test)'; not in map or reconstructions.

### P09: Prefiling Investigation and the Absence of a Justification for Vague Pleading (11/12)

*Question tested:* How do the source release and Rule 11 play different roles in Google’s answer to a possible excuse for vague pleading?

Prefiling availability and the unavailability of the discovery excuse are explicit and connected. Rule 11 is reduced to a gloss on the discovery-excuse premise rather than given its distinct role (a duty of reasonable inquiry that makes the omission culpable). The CAA routes the point to dismissal with a bridge premise built on a quotation that is not in the motion (see Errors).

Criteria rated below 3:

- **A1_RULE11** (The prefiling duty of reasonable inquiry): **2** [reconstruction comment]. Rule 11 appears only as a gloss on a discovery-excuse premise; the duty of reasonable inquiry is not stated as its own premise with its own role. Evidence: no-discovery-excuse.argdown (3) annotated '// Rule 11(b)(3) good-faith evaluation of the merits'; synopsis D.3.

### P10: The §106 Ground for Dismissing the Vicarious-Liability Claim (32/39)

*Question tested:* How does Google turn ¶40’s selected verbs into “for this reason alone,” and how far does that disposition reach?

Most steps are explicit: the Perfect 10 rule, the selection of 'obtain and use', § 106, and the missing predicate. But the CAA conjoins the § 106 ground with the missing Google acts in premise (7), so the 'for this reason alone' independence, the core of the pathway, is lost; the scope limitation is only implicit.

Criteria rated below 3:

- **X_WORKS** (Asserted-work baseline: the two Exhibit H registrations): **2** [annotation]. Baseline correct but stated only in summaries; no reconstruction premise identifies the two Exhibit H works. Evidence: annotations yml S-oracle-copyright-claim summary: 'the two registered Asserted Copyrights (Exhibit H)'; synopsis C.3 names both works. Reconstructions only use the undefined term 'Asserted Copyrights' (vicarious-claim-deficient.argdown (9)).
- **X_ELEMENTS** (Infringement requires violation of a §106 exclusive right): **2** [reconstruction (implicit)]. Used implicitly; never stated as a premise. Evidence: Annotation S-how-pleading-requirement: 'ownership plus violation of a § 106 exclusive right (A&M Records v. Napster)'; vicarious-claim-deficient.argdown (3)/(5) presuppose it ('not, as such, an act of infringement under § 106').
- **A2_ACCOUNT.b** (¶40's 'thus' attribution to Google, characterized as unexplained): **2** [reconstruction]. The attribution is quoted, and the missing Google acts are stated, but the motion's characterization of the 'thus' as unexplained ('for reasons that are not explained', l. 159) is not captured. Evidence: vicarious-claim-deficient.argdown (2) quotes Google 'has thus induced, caused, and materially contributed ...'; (8) 'no acts of Google that allegedly induced or contributed'.
- **A2_REASON_ALONE.a** (Independent force: the §106 ground as a stand-alone reason for dismissal): **0** [reconstruction]. Wrong structure: in the CAA the § 106 ground cannot dismiss on its own; its independent force is lost. Evidence: vicarious-claim-deficient.argdown (7) conjoins the § 106 ground with the missing Google acts: '(=> (and ou_only (not infringing_conduct) (not google_acts_identified)) ...)'; 'for this reason alone' (l. 200) appears nowhere.
- **A2_REASON_ALONE.b** (Relief scope: §106 dismissal confined to the secondary-liability claim): **2** [reconstruction]. Implicitly confined to the secondary claim (the CAA confines everything in B.4 to it), but not tied to the § 106 ground. Evidence: vicarious-claim-deficient.argdown header: 'a count-level failure conclusion would equivocate'; conclusion (13) is FailsVicarious only.

### P11: Three Additional Omissions Yield a Theory-Level Pleading Conclusion (27/30)

*Question tested:* How does Google apply its attributed rule and combine its objections about the third-party work, the third parties’ acts, and Google’s own conduct to conclude that Oracle inadequately pleaded vicarious liability?

The rule and all three omissions are explicit and the theory-level conclusion is reached. In the formal inference, however, the third-party-work and third-party-act omissions are idle: the conclusion depends only on the § 106 ground and the missing Google acts.

Criteria rated below 3:

- **A2_ACCOUNT.b** (¶40's 'thus' attribution to Google, characterized as unexplained): **2** [reconstruction]. The attribution is quoted, and the missing Google acts are stated, but the motion's characterization of the 'thus' as unexplained ('for reasons that are not explained', l. 159) is not captured. Evidence: vicarious-claim-deficient.argdown (2) quotes Google 'has thus induced, caused, and materially contributed ...'; (8) 'no acts of Google that allegedly induced or contributed'.
- **A2_USER_WORK** (No accused third-party work identified): **2** [reconstruction]. Stated in (8), but idle: inference (11) uses only (5),(7) and google_acts_identified; the third-party-work omission does no work in the conclusion. Evidence: vicarious-claim-deficient.argdown (8): 'identifies no works of third parties that allegedly infringe'.
- **A2_USER_ACT** (No specific infringing act by any third party alleged): **2** [reconstruction]. Stated in (8), but idle in the inference to (11), as with A2_USER_WORK. Evidence: vicarious-claim-deficient.argdown (8): 'no specific acts of any third parties that allegedly infringe'.

### P12: Why the Court Should Order a More Definite Statement (46/48)

*Question tested:* If Count VIII survives, what express and implicit steps does Google use to justify a Rule 12(e) order?

Very good: the unknowns -> vagueness -> inability to respond -> Rule 12(e) + Sega -> conditional order chain is explicit, including the implicit reasonable-response premise the pathway expects. Only the separate count-level failure inference from the Introduction is missing.

Criteria rated below 3:

- **A2_ACCOUNT.b** (¶40's 'thus' attribution to Google, characterized as unexplained): **2** [reconstruction]. The attribution is quoted, and the missing Google acts are stated, but the motion's characterization of the 'thus' as unexplained ('for reasons that are not explained', l. 159) is not captured. Evidence: vicarious-claim-deficient.argdown (2) quotes Google 'has thus induced, caused, and materially contributed ...'; (8) 'no acts of Google that allegedly induced or contributed'.
- **X_INTRO_FAILURE** (Collective inference: the unknowns together yield a count-level pleading or notice failure): **2** [reconstruction]. In this pathway the collective inference does its job: the unknowns jointly yield the vagueness/notice failure that grounds 12(e); only the pleading-failure leg is missing. Evidence: vagueness-charge.argdown (5)-(6) aggregates the omissions into the vagueness claim; rule-12e (1)-(2) turns it into inability to respond.

### P13: Minimum Direct-Infringement Particulars (10/15)

*Question tested:* How does the “Similarly” comparison lead to the specific direct-claim details Google wants ordered?

The order terms (work or portion, derivative works, Google's acts) appear only in a comment on the conclusion of the 12(e) argument, and the 'Similarly' analogy between Sega's 'other works' and ¶ 39's alternatives is not reconstructed.

Criteria rated below 3:

- **A1_INVENTORY.a** (¶39's alleged acts and their alternative objects): **2** [reconstruction]. ¶ 39 enters the 12(e) argument only via vagueness-charge.argdown (3); the 'Similarly' comparison of ¶ 39 with Sega's 'other works' is not reconstructed. Evidence: direct-claim-deficient.argdown (2): Google "copied, prepared, published and distributed Oracle America's copyrighted work, portions thereof, or derivative works" (Compl. ¶ 39).
- **A1_INVENTORY.b** (The separate bare accusation that 'Google's Android infringes'): **2** [reconstruction]. Present in the CAA but not connected to the order terms. Evidence: direct-claim-deficient.argdown (2) quotes 'Google's Android infringes Oracle America's copyrights in Java ...'; formula atom android_only used in (5)-(6).
- **A3_DIRECT_TERMS.a** (Order term: the specific protected work or portion allegedly copied): **2** [reconstruction comment]. Stated only in a comment; not part of the formalized conclusion; the 'Similarly' comparison to Sega is not reconstructed. Evidence: rule-12e-more-definite-statement.argdown (7) comment: 'any specific "copyrighted work" or "portion thereof" that Google allegedly copied or distributed'.
- **A3_DIRECT_TERMS.b** (Order term: the derivative works Oracle relies on): **2** [reconstruction comment]. Comment only. Evidence: rule-12e (7) comment: 'any "derivative works" known to Oracle that form the basis of its claim'.
- **A3_DIRECT_TERMS.c** (Order term: the acts constituting Google's direct infringement): **2** [reconstruction comment]. Comment and gist only. Evidence: rule-12e (7) comment: 'the acts constituting the alleged infringement by Google'; map gist 'the infringing acts'.

### P14: Additional Protected Works and Registrations If Oracle Relies on Them (2/12)

*Question tested:* What triggers footnote 26, who can be the alleged infringer, and what does the continuation on page 19 add?

Footnote 26 is absent from the CAA: neither the contingency (works beyond Exhibit H, via Compl. ¶ 38 'other materials') nor the demand for those works and their registrations appears, and Sega's 'registration of those works' was dropped from the Sega premise.

Criteria rated below 3:

- **X_WORKS** (Asserted-work baseline: the two Exhibit H registrations): **2** [annotation]. Baseline correct but stated only in summaries; no reconstruction premise identifies the two Exhibit H works. Evidence: annotations yml S-oracle-copyright-claim summary: 'the two registered Asserted Copyrights (Exhibit H)'; synopsis C.3 names both works. Reconstructions only use the undefined term 'Asserted Copyrights' (vicarious-claim-deficient.argdown (9)).
- **A3_OTHER_CONTINGENCY** (Reconstructed contingency: Oracle may rely on works beyond Exhibit H): **0** [-]. Absent. Evidence: Footnote 26 and Compl. ¶ 38 'other materials' are not mentioned anywhere in the CAA.
- **A3_EXTRA_TERMS.a** (Conditional order term: identify any additional works relied on): **0** [-]. Absent. Evidence: No mention of works beyond Exhibit H.
- **A3_EXTRA_TERMS.b** (Order term: registrations of any additional works): **0** [-]. Absent. Evidence: Sega's 'registration of those works' is dropped from rule-12e (4); footnote 26's registration demand absent.

### P15: Identifying Third-Party Infringing Acts and How They Infringe (15/21)

*Question tested:* Which earlier omission does II.C reuse, and what does the demand for “how” add to the user-side particular?

The third-party order terms (acts and how they infringe) appear only in a comment, and the order rests on the vagueness claim rather than reusing the B.4 omission; the 'as discussed above' reprise is therefore only implicit.

Criteria rated below 3:

- **A2_ACCOUNT.b** (¶40's 'thus' attribution to Google, characterized as unexplained): **2** [reconstruction]. The attribution is quoted, and the missing Google acts are stated, but the motion's characterization of the 'thus' as unexplained ('for reasons that are not explained', l. 159) is not captured. Evidence: vicarious-claim-deficient.argdown (2) quotes Google 'has thus induced, caused, and materially contributed ...'; (8) 'no acts of Google that allegedly induced or contributed'.
- **A2_USER_ACT** (No specific infringing act by any third party alleged): **2** [reconstruction]. Stated in vicarious-claim-deficient.argdown (8) but not linked to the order request, which rests only on the vagueness claim. Evidence: vicarious-claim-deficient.argdown (8): 'no specific acts of any third parties that allegedly infringe'.
- **A3_RECALL.a** (Reprise: the third-party-act omission carried into the order request): **2** [reconstruction]. Carried into the order only implicitly via the vagueness claim; the 'as discussed above' link back to B.4 is not modelled. Evidence: rule-12e (1) includes 'how any users ... infringed'; (7) comment lists third-party acts.
- **A3_RECALL.b** (Reprise: the Google-participation omission carried into the order request): **2** [reconstruction]. Implicit, as for A3_RECALL.a. Evidence: rule-12e (1) includes 'how Google allegedly ... contributed'; (7) comment lists Google's acts.
- **A3_USER_TERMS.a** (Order term: the third parties' allegedly infringing acts): **2** [reconstruction comment]. Comment only. Evidence: rule-12e (7) comment: 'the alleged acts of third parties that Oracle believes infringe the Asserted Copyrights'.
- **A3_USER_TERMS.b** (Order term: how the third parties' acts infringe): **2** [reconstruction comment]. Comment only. Evidence: rule-12e (7) comment: '... and how such acts infringe'.

### P16: Identifying Google's Acts Giving Rise to Liability for Third-Party Infringement (14/18)

*Question tested:* How does II.C turn the missing-participation objection into a second, actor-specific term of the order?

The missing-participation objection is explicit in B.4, and the Google-acts order term appears in a comment and the gist, but the CAA does not show how II.C turns the objection into an order term.

Criteria rated below 3:

- **A2_ACCOUNT.b** (¶40's 'thus' attribution to Google, characterized as unexplained): **2** [reconstruction]. The attribution is quoted, and the missing Google acts are stated, but the motion's characterization of the 'thus' as unexplained ('for reasons that are not explained', l. 159) is not captured. Evidence: vicarious-claim-deficient.argdown (2) quotes Google 'has thus induced, caused, and materially contributed ...'; (8) 'no acts of Google that allegedly induced or contributed'.
- **A3_RECALL.a** (Reprise: the third-party-act omission carried into the order request): **2** [reconstruction]. Carried into the order only implicitly via the vagueness claim; the 'as discussed above' link back to B.4 is not modelled. Evidence: rule-12e (1) includes 'how any users ... infringed'; (7) comment lists third-party acts.
- **A3_RECALL.b** (Reprise: the Google-participation omission carried into the order request): **2** [reconstruction]. Implicit, as for A3_RECALL.a. Evidence: rule-12e (1) includes 'how Google allegedly ... contributed'; (7) comment lists Google's acts.
- **A3_GOOGLE_TERMS** (Order term: Google's own acts giving rise to liability for others): **2** [reconstruction comment]. Comment and gist only. Evidence: rule-12e (7) comment: 'the acts of Google that Oracle believes make Google liable'; map gist 'inducing acts'.

### P17: Dismissal of Count VIII Based on Defective Infringement Theories (65/75)

*Question tested:* What supports the count-wide disposition, and what different work does the statement about consistency with Miller and Cutler perform?

The count-wide disposition is well reconstructed (direct failure + vicarious failure + only two theories -> fails -> dismiss). The motion's statement that dismissal 'would be fully consistent with the decisions in Miller and Cutler' (l. 179), which supports the disposition differently from the rule chain, is not captured, and neither are the Miller/Cutler analogy and the Form 19 copy comparison.

Criteria rated below 3:

- **A2_ACCOUNT.b** (¶40's 'thus' attribution to Google, characterized as unexplained): **2** [reconstruction]. The attribution is quoted, and the missing Google acts are stated, but the motion's characterization of the 'thus' as unexplained ('for reasons that are not explained', l. 159) is not captured. Evidence: vicarious-claim-deficient.argdown (2) quotes Google 'has thus induced, caused, and materially contributed ...'; (8) 'no acts of Google that allegedly induced or contributed'.
- **A1_MILLER** (Miller v. Facebook: the dismissed allegation and the demand for 'how'): **2** [reconstruction]. Miller's demand for 'how' is captured as precedent-as-rule, but the dismissed allegation ('reproduced and distributed', publishing in the application directory) is nowhere stated. Evidence: how-pleading-requirement.argdown (2) [Copyright How Precedent]: complaints without 'factual allegations regarding how the defendant allegedly infringed ... fail to state a claim (Miller v. Facebook; Cutler v. Enzymes)'.
- **A1_CUTLER** (Cutler: ownership-only pleading dismissed for lack of specific facts about the infringement): **2** [reconstruction]. Cutler is folded into the Miller rule; its distinctive point (a complaint pleading ownership and nothing else, l. 173) is lost. Evidence: how-pleading-requirement.argdown (2) cites Cutler alongside Miller as dismissing for lack of how-allegations.
- **A1_COMPARE** (Analogy: ¶39 is like the complaints dismissed in Miller and Cutler): **1** [annotation]. Only a trace; Miller/Cutler enter only as a general rule via how-pleading-requirement.argdown (2). Evidence: Annotation span A-direct-claim-deficient covers l. 188 ('Like the complaints in both Miller and Cutler'); no reconstruction or map node states the analogy.
- **A1_FORM_MODEL.b** (Form 19 as a model that pleads how infringement occurred (copied largely)): **2** [reconstruction]. As in P08: the copying relationship in Form 19 is not stated, so the Form 19 comparison of l. 190 is not reconstructed. Evidence: how-pleading-requirement.argdown (3): Form 19 'explains how the alleged infringement occurred' (f19_how).
- **A1_COPY** (Model comparison: no work-to-work copying relationship is pleaded): **1** [annotation]. Mentioned in a summary only; the analysis never uses it. Evidence: Annotation summary S-direct-claim-deficient: 'no allegation that any Google work is a copy of or substantially similar to the Sun/Oracle works (Form 19 test)'; not in map or reconstructions.
- **A2_USER_WORK** (No accused third-party work identified): **2** [reconstruction]. Stated but inferentially idle in vicarious-claim-deficient.argdown (11). Evidence: vicarious-claim-deficient.argdown (8): 'identifies no works of third parties that allegedly infringe'.
- **A2_USER_ACT** (No specific infringing act by any third party alleged): **2** [reconstruction]. Stated but inferentially idle in vicarious-claim-deficient.argdown (11). Evidence: vicarious-claim-deficient.argdown (8): 'no specific acts of any third parties that allegedly infringe'.

## Errors and over-interpretation

Quotations: I checked every string the CAA puts in quotation marks against the source. Apart from formatting differences (the source italicizes parts of ¶ 39; "[or]" in the Introduction), all quotations attributed to the motion or the Complaint are accurate, with one exception:

1. **A fabricated quotation (misreading).** `inexcusable-pleading-failure.argdown` (5) justifies its normative bridge as "presupposed by the \"powerful evidence of an incurably deficient claim\" point", and the map header speaks of "the corpus's 'powerful evidence' phrasing". Neither "powerful evidence" nor "incurably" occurs in the motion. The premise that this phrase is used to license ("an inexcusable failure ... means the count fails to state a claim") has no textual basis. This is an error, not a defensible reading.
2. **Access as an independent ground for dismissal (over-interpretation).** The bridge `<Inexcusable Pleading Failure>` makes prefiling access a second, self-standing route to [Dismiss Count VIII]. In the motion, access does two things: in the Introduction it shows the failure is "striking and telling" (rhetoric, l. 114), and in B.3 it pre-empts a discovery excuse (l. 194). Whether a failure is excusable has no bearing on whether a complaint states a claim under Rule 12(b)(6). The map header admits that the bridge "strengthens" the text into a deductive step. I read this as an over-interpretation forced by the spec's demand that every edge be deductive, not as a defensible reading of the text.
3. **The § 106 ground loses its independence (misreading of structure).** The motion says that "for this reason alone" the vicarious claim should be dismissed (l. 200). `vicarious-claim-deficient.argdown` (7) makes the § 106 ground work only together with the missing Google acts. The CAA misrepresents how the motion's reasons relate.
4. **Deficiency findings built into the allegation premise (formalization flaw).** [Count VIII's Operative Allegations] is formalized as `(and not_wtype not_wholepart not_specific not_how android_only ...)`: Google's characterization of what the Complaint omits is encoded as the content of the Complaint, so the "Extraction from the pleading" (1)->(2)->(3) of `direct-claim-deficient.argdown` assumes what it is meant to show. The natural-language statement also mixes the allegations with the characterization ("without identifying any specific Google work"). This is defensible as a summary of Google's reading, but the formal check gives it a false appearance of rigor.
5. **Ad hoc premise in the how-pleading chain.** `how-pleading-requirement.argdown` (7) says that a copyright complaint that pleads *how* infringement occurred but does not identify the works "offers only labels and conclusions". The motion says nothing like this, and the claim is doubtful. It exists only to close a case analysis so that the conclusion (8) follows.
6. **Dalvik as a premise of the vagueness charge (strained reading).** `vagueness-charge.argdown` (4)-(5) uses "Dalvik not specifically accused" as a ground for the vagueness of Count VIII and calls Dalvik "the component of the platform it references". The motion's Dalvik section (l. 139–145) is background with a merits undertone (independent development, clean-room Harmony). It does not argue that the count is vague because Dalvik is not accused, and nothing in the motion makes Dalvik "the" component the Complaint refers to. RFC 0001 records this as a "generous" reading allowed by the systematic profile. It is defensible as a reconstruction choice but is not supported by the text.
7. **Small attribution slips.** The synopsis says Google asks for a more definite statement "specifying the accused works, infringing acts and dates (Sega)". Google asks for works, portions, derivative works and acts, but not dates; dates appear only in the description of Sega. The irony reconstruction's inference (1),(2) -> (3) ("Oracle nevertheless pleaded ... in vague generalities") does not follow from its premises (statement (3) is in fact a further premise); the irony and no-discovery reconstructions are not formalized, so this went unchecked.
8. **Not an error of the CAA, but not flagged.** The motion states the vicarious-liability elements as "knowledge and inducement" (Perfect 10). In the law these are the elements of contributory liability, not vicarious liability. The CAA reproduces this faithfully (correct as a reconstruction), but does not note the conflation, although RFC 0001 notices that "vicarious" and "contributory" are used loosely.

## Structural divergence

- **Vagueness and the Introduction.** The CAA routes the four unknowns only to the Rule 12(e) branch (#mds) and treats them as unrelated to dismissal. The benchmark treats them as a count-level pleading and notice failure that supports the whole motion. The source supports the benchmark: l. 112 ("As a result of these deficiencies, Oracle's claim ... fails to meet the pleading standards") and l. 212 ("For these reasons, Count VIII ... fails to meet the minimum pleading standards ... and fails to properly put Google on notice. Accordingly ... dismiss ... or, in the alternative ...") make the same deficiencies ground both reliefs.
- **The three-item formulation and the 'Because' sentence.** The benchmark builds B.3 around l. 179 (works / acts and accused works / how of infringement and of inducement). The CAA does not annotate l. 179 and instead builds the standard from Form 19 (works, infringing work, how), keeping the secondary theory under Perfect 10 instead. The source supports both: Form 19 and Perfect 10 are explicit authorities. But l. 179 shows that Google means the "how" requirement to cover inducement too, which the CAA's structure denies.
- **Direct deficiency as one aggregate.** The benchmark separates the B.3 objections (kind of material, extent, accused work, manner, recital, Miller/Cutler analogy, Form 19 copy comparison) into distinct pathways. The CAA aggregates the four bullet omissions into one premise and drops the analogy and the copy comparison. The source supports the benchmark's finer division (the objections rest on different authorities and different facts). The CAA's own governance note in the map foresees the split but does not carry it out.
- **Access.** The CAA has an extra dismissal route (see Errors 2). The benchmark treats access as a rebuttal of an anticipated excuse (P09). The source supports the benchmark.
- **Count-level aggregation.** Both agree that the direct and secondary failures together support dismissing the count. The CAA makes the exhaustiveness premise ("only two theories") explicit, which the source supports.
- **Relief.** Both treat 12(e) as a conditional alternative. The source supports both.

## Added value

- **Correct implicit premises** that the criteria do not ask for: that ¶ 40's obtain-and-use allegation is the only third-party conduct alleged (vicarious (4)); that naming the whole platform identifies no part (direct (5)); the reasonable-response bridge (rule-12e (2)); that Count VIII pleads only two theories (count-viii (3)); the relief bridge from failure to state a claim to dismissal. These are correct and useful.
- **Theory-level logic.** The CAA notes that the failure of the direct claim alone does not entail dismissing the count, and introduces separate predicates (FailsDirect, FailsVicarious, Fails8) to avoid equivocation. This is sound and makes visible a step the motion leaves implicit.
- **Formal checks.** The SMT-LIB formalizations make inferential gaps visible. A by-product is that the analysis reveals that, in the CAA's own reconstruction, the third-party-work and third-party-act omissions do no inferential work. This is a real (if unintended) finding about the CAA's reading, not about the motion.
- **Dialectical function.** The no-discovery argument is correctly identified as a rebuttal of an anticipated excuse, and the routing note says the discovery premise does no work within the direct deficiency argument. That is correct.
- **Documented decisions.** The RFC records the interpretive choices (Dalvik, irony, relief structure, two theories) and their revisions. This makes over-interpretations (Errors 2, 6) traceable.

## Overall assessment

Total: **389 / 468 (83.1%)** on my reconstructed scale (not comparable to the benchmark's published scores).

**Strengths.** The CAA recovers the motion's main structure: the Twombly/Iqbal -> copyright how-pleading rule chain; the direct deficiency (accused work, which part of Android, manner, § 106 recital); the vicarious deficiency (Perfect 10 rule, selection of "obtain and use", § 106, missing predicate, omissions); the count-level aggregation and the relief bridge; and the Rule 12(e) alternative with an explicit reasonable-response threshold (P06, P09, P11, P12 at 90% or above). The direct quotations from the Complaint are accurate and are used as premises.

**Weaknesses.** (1) Material in footnotes is lost (fn. 22 baseline, fn. 23 Exhibit H space 6(b), fn. 26 other works and registrations: P04, P14). (2) The order terms of II.C exist only as a comment on a conclusion (P13, P15, P16). (3) Points of B.3 that the benchmark treats separately are compressed or dropped (Miller/Cutler facts and analogy, Form 19 "copied largely" and the copy/similarity objection, the nested "what portions"). (4) The § 106 ground loses its stand-alone force. (5) The access argument is promoted to an independent ground for dismissal with a fabricated quotation as warrant, and the Introduction's vagueness inference is cut off from dismissal.

**Format and spec versus quality.** A good part of the gap reflects format and spec rather than analytic quality: the spec allows coarse treatment of auxiliary material (footnotes, hence P04/P14), aggregation of the four bullet omissions into one premise (rated 2 rather than 3), and order terms in comments rather than formalized conclusions (rated 2). A prose answer would spell these out naturally, and a fine-grained profile would probably recover most of them. Other problems are matters of quality, not format: the fabricated "powerful evidence" quotation, the lost "for this reason alone" independence, the deficiency atoms encoded into the allegation premise, the ad hoc how-pleading premise (7), and the Dalvik premise. The deductive standard partly caused these problems, by pushing the reconstructors toward bridge premises that the text does not support.
