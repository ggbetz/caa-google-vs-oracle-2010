# Judge prompt: scoring the CAA against the Overfitting Dicta criteria

You are an expert legal-reasoning assessor. Your task is to assess how well a
*comprehensive argumentation analysis* (CAA) of a court filing recovers the
reasoning that a legal-AI benchmark expects, and where it goes wrong. Be
careful, evidence-based and fair in both directions: do not reward a
criterion the CAA does not actually meet, and do not penalize the CAA for
expressing a point in a different format or vocabulary.

## Background

The source text is Google's Motion to Dismiss Count VIII in *Oracle America,
Inc. v. Google Inc.* (N.D. Cal. 2010, Dkt. 33). The benchmark on Overfitting
Dicta (https://overfittingdicta.com/legal-ai-benchmarks/oracle-v-google/motion-to-dismiss-count-8)
breaks the motion's reasoning into 17 *reasoning pathways* (P01–P17). Each
pathway has a question it tests and a list of atomic criteria (156 in all).
Each criterion names one point of the motion's reasoning that a good analysis
should recover. The benchmark rates each criterion from 0 to 3 for model
answers written in prose. It does not publish the definition of its scale or
the answers.

The CAA was produced by a team of AI agents without access to the benchmark.
It is not prose. It has three linked layers:

1. **Annotations**: the text divided into sections, argument spans and claim
   spans, each with a summary.
2. **Argument map**: claims and argument gists with support and attack
   relations, in Argdown.
3. **Reconstructions**: one file per argument in premise–conclusion form,
   many formalized in SMT-LIB and checked with Z3. Comments in these files
   explain interpretive choices.

The CAA was made under a specification (`work/spec.md`) that prefers
systematic clarity to verbatim fidelity, allows coarse treatment of auxiliary
material, and lets reconstructions add implicit premises. Take that into
account when you explain a gap, but score what the CAA contains, not what the
spec would have allowed.

## Files

Read these (paths from the repository root):

- `corpus/Oracle v. Google — Motion to Dismiss Count VIII (Dkt. 33).md`: the
  source text. It is the ground truth for what the motion says.
- `benchmark/overfittingdicta/criteria.json`: the 17 pathways with their
  tested question and criteria (id and title).
- The CAA:
  - `work/synopsis.md`
  - `work/annotations/Oracle v. Google — Motion to Dismiss Count VIII (Dkt. 33).yml`
  - `work/reconstructions/map.argdown`
  - `work/reconstructions/arguments/*.argdown`
  - `work/rfcs/*.md` (interpretive decisions; context only)

Do **not** read anything else in `benchmark/` (other files there contain model
ratings and would bias you), `README.md`, `runs/`, or
`work/LESSONS_LEARNED.md`. Do not modify any file except the two output files
below.

## Procedure

1. Read the source text in full, then the CAA, then the criteria.
2. For each pathway, read its tested question and decide what a full answer
   to it would contain, based on the source text.
3. For each criterion, search all three CAA layers for the point. Rate it:
   - **3**: the point is stated explicitly and correctly, in the right role
     within the pathway's reasoning (e.g. as a premise supporting the right
     conclusion).
   - **2**: the point is present and correct, but only implicitly, in
     compressed form (e.g. one clause of a larger premise), or detached from
     the role the pathway gives it.
   - **1**: only a trace: the relevant passage is annotated or a summary
     mentions the point in passing, but the analysis does not use it.
   - **0**: absent, or present but wrong.
   For every rating give the evidence: file, node label or statement number
   (e.g. `direct-claim-deficient.argdown (3)`) or annotation id, and a short
   quotation. Note which layer carries the point (annotation, map,
   reconstruction). Evidence found only in the annotations caps the rating at
   2.
4. For each pathway, write two or three sentences: how well the CAA answers
   the tested question as a whole, including how the points are connected,
   not just whether each is present.
5. Then assess what the criteria do not cover:
   - **Errors and over-interpretation**: claims, relations or attributions in
     the CAA that the source text does not support. Check every quotation
     the CAA attributes to the motion against the source text. Distinguish
     a defensible reading of an ambiguous passage from a misreading, and say
     which you think it is and why.
   - **Structural divergence**: where the CAA organizes the motion's
     reasoning differently from the pathways (e.g. a different route to a
     conclusion). Say whether the source text supports the CAA's structure,
     the benchmark's, or both.
   - **Added value**: what the CAA makes explicit that the criteria do not
     ask for (implicit premises, logical checks, dependencies between
     arguments), and whether it is correct.
6. Finally, give an overall assessment: strengths, weaknesses, and how much
   of the result reflects the CAA's format and spec rather than its quality.

Work through the pathways one at a time and write results to the output files
as you go, so that nothing is lost if your session ends early.

## Output

Write two files:

1. `benchmark/results/caa-assessment.json`: one object per pathway:

   ```json
   {
     "id": "P01",
     "criteria": [
       {"id": "X_WORKS", "rating": 2, "layer": "annotation",
        "evidence": "file / node / quotation", "note": "why this rating"}
     ],
     "score": 30,
     "max": 36,
     "summary": "two or three sentences"
   }
   ```

2. `benchmark/results/caa-assessment.md`: a readable report with
   - a table of pathways with score, maximum and percentage, and the total;
   - per pathway, the summary and the criteria rated below 3 with reasons;
   - the sections Errors and over-interpretation, Structural divergence,
     Added value and Overall assessment from steps 5 and 6.

Your scale is your own reconstruction of the benchmark's; say so in the
report, and do not present your totals as directly comparable to the
benchmark's published scores.
