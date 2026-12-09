---
title: Lessons Learned Documentation
owner: project-manager
---

## Lessons

<!--
One short entry per lesson, newest first. Record only insights that
generalize beyond a single task: mistake patterns, convention gaps,
validator blind spots. Format: date, one-line lesson, one-line
consequence ("therefore, from now on ...").
-->

## Tooling and method feedback

- 2026-12-09 · governance-steward · blocking (transient?)
  - situation: `just file-grep` and `just file-glob` refused with "Permission denied: shell" despite being bare, permitted recipes in the role's list (second occurrence today; earlier with regex metacharacters).
  - workaround: read tool.
  - suggestion: investigate the permission guard; it appears to misfire on some inputs.
- 2026-12-09 · reconstructor · nice-to-have
  - situation: SMTLIB declaration-collision error does not state the file-scoped "declare once at first use" convention.
  - workaround: inferred from an existing file.
  - suggestion: add the hint to formalization-lint output.
- 2026-12-09 · reconstructor/mapper · costly
  - situation: rule-specialization support (general legal rule → theory-relative instance) is dialectically real but not entailment-groundable; no sanctioned representation, so the team had to invent a specialization bridge argument with two implicit bridge premises to force an entailment.
  - workaround: bridge-argument pattern (works, but adds nodes).
  - suggestion: consider a documented grounding category for rule-instance support, or document the bridge pattern in the alignment skill.
- 2026-12-09 · annotator · nice-to-have
  - situation: `just file-grep` refused when the path contains spaces/em-dash.
  - workaround: grep the parent directory instead.
  - suggestion: quote-safe path handling in file-grep.

- 2026-12-09 · annotator · nice-to-have
  - situation: `just annotation-stats` reported 15 supports where the file wires 16 (possibly a claim→claim counting quirk); validation unaffected.
  - workaround: none (counted manually).
  - suggestion: make annotation-stats count all wired relations.
- 2026-12-09 · mapper · nice-to-have
  - situation: no `read-annotation` skill in the mapper's skill set; had to read annotation YAML directly.
  - workaround: plain read tool.
  - suggestion: add `read-annotation` to mapper's skills (delegations naming it fail otherwise).
- 2026-12-09 · reconstructor · nice-to-have
  - situation: `just reconstruction-lint/validate` accept only one ARG per call; grounding-error hint suggested a one-line `[A] +> [B]` relation declaration, which fails argdown lint (block form required).
  - workaround: one call per argument; block-form relations.
  - suggestion: accept multi-ARG; fix the hint text in `[RECON-GROUNDING-RELATIONS]` to require block form.
- 2026-12-09 · reconstructor · nice-to-have
  - situation: `just file-grep` refused on `method/` roots with patterns containing `+>`/`->`.
  - workaround: narrower paths and simpler patterns.
  - suggestion: broaden file-grep paths or document pattern limits.
- 2026-12-09 · mapper · costly
  - situation: alignment-validate's annotated-relation path check traverses only claim nodes; a linked-support bridge implemented as an argument node makes faithful annotated relations surface as `edge-missing` warnings (4 in this project). Also, a bridge *claim* can never ground without a declared relation — cost one design iteration.
  - workaround: left warnings with a documented cause; modeled the bridge as an argument node.
  - suggestion: extend the path check to argument→argument support chains; document the claim-grounding requirement in the alignment skill.

<!--
Feature requests for the boilerplate (toolkit, recipes, skills, guidelines,
agent permissions), collected from the agents' "Tooling feedback" reports
(invariants §3) and harvested by the boilerplate maintainer after a run.
Not for this project's spec or constraints (those go to the
governance-steward). One entry per issue, newest first; merge duplicates.
Format:
- date · reporting role · impact (blocking | costly | nice-to-have)
  - situation: what blocked or was cumbersome (recipe/skill, case, error id)
  - workaround: what was done instead, or "none"
  - suggestion: the improvement that would have helped
-->
