<div align="center">

<img src="docs/assets/logo.png" alt="Argunauts logo" width="120"/>

# Argunauts: Oracle v. Google — Google's Motion to Dismiss Count VIII (2010) — Systematic CAA

[![ci](https://github.com/ggbetz/caa-google-vs-oracle-2010/actions/workflows/ci.yml/badge.svg)](https://github.com/ggbetz/caa-google-vs-oracle-2010/actions/workflows/ci.yml)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
[![Open in GitHub Codespaces](https://img.shields.io/badge/open%20in-Codespaces-24292f?logo=github)](https://codespaces.new/ggbetz/caa-google-vs-oracle-2010)
[![Built with argunauts-starter](https://img.shields.io/badge/built%20with-argunauts--starter-6f42c1)](https://github.com/debatelab/argunauts-starter)
[![View in argunauts-atlas](https://img.shields.io/badge/view_in-argunauts--atlas-3e8eaf)](https://debatelab.github.io/argunauts-atlas/caa/ggbetz-caa-google-vs-oracle-2010-showcase-3/)

</div>

## About this repository

A systematic comprehensive argumentation analysis (CAA) of **Google's Motion to Dismiss Count VIII** in *Oracle America, Inc. v. Google Inc.* (N.D. Cal., Dkt. 33, 4 October 2010), the motion in which Google attacks the copyright count of Oracle's Java/Android complaint on the pleadings. Built with the [argunauts-starter template](https://github.com/debatelab/argunauts-starter).

> [!TIP]
> **Why this corpus.** The motion is the subject of a [legal-AI reasoning benchmark](https://overfittingdicta.com/legal-ai-benchmarks/oracle-v-google/motion-to-dismiss-count-8) on *Overfitting Dicta*, which scores frontier models on 17 "reasoning pathways". This CAA can be set against it ([comparison](#benchmark-comparison)).

<details>
<summary><b>The motion.</b> Google asks the court to dismiss Oracle's copyright count for failure to state a claim, or else to order a more definite statement. Its core objection: Oracle never says which part of Android infringes, or how. The corpus is one Markdown transcription of the filing (about 5,400 words).</summary>

- [`Oracle v. Google — Motion to Dismiss Count VIII (Dkt. 33).md`](<corpus/Oracle v. Google — Motion to Dismiss Count VIII (Dkt. 33).md>): Google Inc. (counsel: King & Spalding LLP), *Google Inc.'s Motion to Dismiss Count VIII of Plaintiff's Complaint or, in the Alternative, for a More Definite Statement*, 4 October 2010; about 5,400 words. This is a Markdown transcription of the filed PDF (from Dockets.Justia.com). The transcription drops the pleading-paper line numbers, running footers and page numbers, rejoins words split across lines, and keeps the 26 footnotes as Markdown footnotes. Errors in the filing itself are kept as filed.

After a factual background on the open-source Android platform, the Dalvik VM and Oracle's two asserted copyright registrations (Java 2 SE 1.4 and Java SE 5.0), the motion argues:

- *Pleading standard:* under *Twombly*, *Iqbal* and Form 19, as applied in *Miller v. Facebook* and *Cutler v. Enzymes*, a copyright complaint must identify the infringing work and say *how* it infringes.
- *Direct infringement:* Oracle's ¶ 39 only recites the § 106 rights. It names no accused work, no type of material and no manner of copying in an 11-million-line platform whose source is entirely public, so Oracle cannot plead a need for discovery.
- *Secondary liability:* "obtaining" and "using" are not exclusive rights under § 106, and Oracle pleads no third-party infringement and no inducing act by Google (*Perfect 10 v. Visa*).
- *Alternative relief:* on the model of *Sega v. Accolade*, Oracle should at least be ordered to specify the works, portions, derivative works and acts it accuses.

</details>

<details>
<summary><b>Setup.</b> The <i>systematic</i> profile, tailored in onboarding with one change: every argument that directly supports or attacks a central claim is reconstructed at fine scale and formalized. Everything else is the profile default.</summary>

The spec is [`work/spec.md`](work/spec.md); decisions and the principal's answers are recorded in the [project charter](work/rfcs/0000-project-charter.md). Changes from the profile defaults:

```diff
 *Scope of Logical Reconstructions*
-- Main arguments in argument map are logically reconstructed.
+- All arguments and claims that directly support or attack a main/central (root) claim shall be logically reconstructed and formalized.
+- Further main arguments in argument map are logically reconstructed.

 *Scale of Logical Reconstruction*
-- Fine-scale analysis is required for select key arguments, with intermediate conclusions where appropriate, and consistent formalizations.
+- Fine-scale analysis is required for all arguments directly supporting or attacking a main/central (root) claim, with intermediate conclusions where appropriate, and consistent formalizations.
+- Fine-scale analysis is required for select other key arguments.

 *Exactness of Logical Reconstructions*
-- High precision analyses for select key arguments are required, with careful formalizations and precisely worded gists, premises, and conclusions.
+- High precision analyses for all arguments directly supporting or attacking a main/central (root) claim, and for select other key arguments, are required, with careful formalizations and precisely worded gists, premises, and conclusions.
```

</details>

<details>
<summary><b>Results.</b> Complete run: all checks pass and all milestones are closed. The map has two central claims (dismiss Count VIII; else a Rule 12(e) order), 11 arguments and 23 claims; all 11 arguments are reconstructed, 9 formalized and checked with Z3. One unattended session with GLM-5.3-Flash, about 100 minutes.</summary>

`just all-validate` passes (0 errors, 0 warnings), all milestones in [`work/plan.md`](work/plan.md) are closed, and the review-lead judged the spec met.

- **Structure.** There are two central claims, *[Dismiss Count VIII]* and the Rule 12(e) alternative *[More Definite Statement Alternative]* ([RFC 0001](work/rfcs/0001-central-claims-and-interpretive-decisions-for-the-map.md)). Dismissal rests on separate deficiency arguments for the direct (¶ 39) and vicarious (¶ 40) theories, built on *Twombly*/*Iqbal* and the copyright "how" requirement; the 12(e) branch rests on the vagueness charge and *Sega*.
- **Size.** The [map](work/reconstructions/map.argdown) has 11 arguments and 23 claims, all supports (it is a one-sided brief), in one component. All 11 arguments are [reconstructed](work/reconstructions/arguments/), 9 formalized and checked with Z3.
- **Run.** One unattended session (34 agent sessions, about 100 minutes) with GLM-5.3-Flash at low effort; logs in [`runs/`](runs/).

Known weaknesses, measured against the spec (mostly found by the [benchmark judge](benchmark/results/caa-assessment.md)):

- **Main line coarser than the charter requires.** *Direct Claim Deficient* folds four omissions into one premise, and *Vicarious Claim Deficient* merges the stand-alone § 106 point with other premises.
- **Formalizations partly assume their result.** Google's deficiency findings are built into the premise stating the Complaint's content, and one premise (*How-Pleading Requirement* (7)) is ad hoc. The Z3 checks prove less than they appear to.
- **Footnotes and order terms** are left out or kept in comments, which the spec allows for auxiliary material.
- **Smaller misreadings:** a provisional Dalvik premise in the vagueness charge, and "dates" in the synopsis's version of the requested order.

</details>

<details>
<summary><a id="benchmark-comparison"></a><b>Comparison with the benchmark.</b> Scored against the benchmark's criteria by a blinded LLM judge, the CAA is <i>broad but less precise</i>: it finds 93 % of the criteria (GLM 5.3 FlashX: 81–86 %) but fully meets only 57 % (GLM: 58–68 %). It catches most of what GLM misses, and its gaps come largely from the systematic profile.</summary>

The benchmark's 17 pathways and 74 distinct criteria (with model ratings, no answer texts) were downloaded to [`benchmark/overfittingdicta/`](benchmark/overfittingdicta/). A blinded Claude judge scored the CAA against them, using its own 0–3 rubric ([prompt](benchmark/judge-prompt.md), [report](benchmark/results/caa-assessment.md)).

- Criteria found (rated 1 or higher): CAA 93 %, GLM 81–86 %, top model 99 %.
- Criteria fully met (rated 3): CAA 57 %, GLM 58–68 %, top model 91 %.
- Of the 12 criteria that at least two GLM configurations miss entirely, the CAA finds 11. They are the prefiling-access/Rule 11 answer (P09) and the Rule 12(e) standard and order terms (P12–P16).
- The CAA misses footnote 26 (P14), the "for this reason alone" § 106 disposition, and wording-level points; it is weaker than GLM on the main line (P01–P07, P17).

Relation to the *systematic* profile:

- **Breadth comes from the profile.** The deductive standard forces the implicit steps into the open (12(e) threshold, access as a rebuttal). Charter scope reconstructs every argument adjacent to a root claim, so the 12(e) branch is worked out fully. Annotations cover the whole text.
- **Imprecision is partly permitted.** Coarse scale outside the key arguments, systematic before exegetic accuracy, and auxiliary material may be omitted. Hence footnotes are dropped, order terms sit in comments, and wording criteria get a 2.
- **Partly a shortfall against our own spec.** The charter demands fine scale for root-adjacent arguments, yet Direct Claim Deficient packs four omissions into one premise.
- **Errors where deduction meets rhetoric.** "Striking and telling" became a premise that entails dismissal, backed by a phrase that is not in the motion. The non-redundancy rule should have kept "for this reason alone" a separate argument.
- **Caveats.** The judge differs from the benchmark's, the 2-or-3 boundary is rubric-dependent, it is a single run, and the GLM answers are unseen. The found/missed split is more robust than the totals.

</details>

[![Argument map of Google's Motion to Dismiss Count VIII](docs/assets/argument-map.png)](docs/assets/argument-map.png)

*Argument map rendered from [`work/reconstructions/main.argdown`](work/reconstructions/main.argdown). Filled nodes are arguments (orange: dismissal; purple: Rule 12(e) alternative), white nodes claims; all arrows are supports.*

**Licence note.** The corpus is a public court filing written by Google's counsel and obtained from Dockets.Justia.com. It is not covered by this repository's AGPL-3.0 licence. Showcase bundles attached to this repository's GitHub releases (the analysis in `work/` and the run logs in `runs/`) are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), except for the corpus text they quote, which remains under its original terms.

---

A team of AI agents that analyses the argumentation in your texts. You put source texts in `corpus/`; the agents produce, in `work/`:

1. **Annotations**: the texts divided into sections, arguments and claims, with the supports and attacks between them.
2. **An argument map** in [Argdown](https://argdown.org): which arguments there are and how they support or attack each other.
3. **Reconstructions**: each argument as premises and conclusion, formalized and checked for validity with Z3.

All three are cross-linked with each other and with the text. The method is *comprehensive argumentation analysis* (CAA). The [system overview](docs/overview.md) shows the parts in figures. Finished analyses are on the [Argunauts Atlas](https://debatelab.github.io/argunauts-atlas/).


## Quickstart

> [!TIP]
> **Setting up with an AI coding agent?** Point it to [docs/setup.md](https://raw.githubusercontent.com/debatelab/argunauts-starter/main/docs/setup.md).

### 1. Create your repository

*Use this template → Create a new repository* on GitHub, or:

```sh
gh repo create <name> --template debatelab/argunauts-starter --private --clone
cd <name>
```

### 2. Add your API key

```sh
cp .env.example .env
```

Write your key into `OPENROUTER_API_KEY` in `.env` ([OpenRouter](https://openrouter.ai), the default provider). Never commit `.env`.

Another provider: declare it in `models.yaml`, or in `models.local.yaml` (gitignored) to leave the committed file unchanged, and put its key in `.env` ([environment.md](docs/environment.md#models)).

### 3. Open the environment

Choose one. All three install the same tools ([environment.md](docs/environment.md)).

| Environment | You need | Open |
|---|---|---|
| GitHub Codespaces | a GitHub account | *Code → Codespaces → Create codespace*; do step 2 in its terminal |
| Devcontainer | Docker, VS Code | *Reopen in Container* |
| Devbox | [Devbox](https://www.jetify.com/devbox) | nothing extra |

Then, in a terminal at the repository root:

```sh
devbox shell
just env-doctor
```

The first `devbox shell` installs everything and takes a few minutes. `env-doctor` must report no errors; if it says `node_modules missing`, run `just env-setup` and check again.

`devbox shell` reads `.env` only when it starts. After changing `.env`, leave the shell (`exit`) and start it again.

### 4. Add your texts

1. Delete the sample texts: `rm corpus/varnholt-*.md`. Every `*.md` file in `corpus/` is analysed.
2. Add one Markdown file per document, `corpus/<name>.md`: the exact source text, one paragraph per line, a blank line between paragraphs, `#` headings for title and sections.
3. Normalize and check:

   ```sh
   just corpus-fix
   just corpus-lint
   just corpus-stats
   ```

Don't change the corpus after the analysis has started: annotations point into it.

### 5. Optional: tailor the spec

The shipped spec runs the *systematic* profile. To change it, see [Tailoring the spec](#tailoring-the-spec). Check with `just spec-validate`.

### 6. Run the analysis

In the devbox shell:

```sh
opencode run --agent project-manager "Run the comprehensive argumentation analysis of the corpus without asking the user."
```

A session can end before the analysis is complete. Run the same command again: the project-manager picks up from `work/plan.md`.

To keep going until the analysis is complete (at most 20 sessions in a [ralph loop](https://ghuntley.com/loop/)):

```sh
for i in $(seq 20); do
  opencode run --agent project-manager "Run the comprehensive argumentation analysis of the corpus without asking the user."
  just all-validate && ! grep -qE '^- \[[ ~]\] \*\*[MR][0-9]' work/plan.md && break
done
opencode service stop
```

The loop stops when `all-validate` passes and `work/plan.md` has no open milestone. `opencode service stop` ends opencode's background service.

### 7. Check the results

```sh
just all-validate
just all-stats
```

The analysis is complete when `all-validate` passes and `work/plan.md` has no open milestone (`- [ ]` or `- [~]`).

| Path | Contents |
|---|---|
| `work/plan.md` | Plan and milestones |
| `work/annotations/` | Annotated texts |
| `work/reconstructions/map.argdown` | Argument map |
| `work/reconstructions/arguments/` | Reconstructions and formalizations |
| `work/LESSONS_LEARNED.md` | Problems the agents ran into |

### 8. Optional: publish a showcase

Follow [Showcase release](docs/recipes.md#showcase-release). If the README links to the release's Atlas page (`…/caa/<owner>-<repo>-showcase-<n>/`), set that link to the new tag's name and commit it *before* tagging. The tagged README then points to its own page, which stays live while the gallery lists that release.

## The agents

| Agent | Does |
|---|---|
| project-manager | Plans the run and delegates; never edits artifacts |
| annotator | Synopsis and annotations |
| mapper | Argument map |
| reconstructor | Reconstructions and formalizations |
| review-lead | Runs the checks and reviews quality |
| governance-steward | Spec, project constraints, RFCs |
| research-assistant | Looks things up in the method, docs and on the web |
| onboarding | Tailors the spec with you (optional) |

Each agent may read and write only its own files and run only its own [recipes](docs/recipes.md). The rules all agents follow are in [invariants.md](method/guidelines/invariants.md).

## Tailoring the spec

`work/spec.md` describes the analysis to produce: scope, depth, rationality standard. It ships complete (the *systematic* profile), so you can skip this step. To change it, switch to the **onboarding** agent in opencode (Shift+Tab) before the analysis starts. It interviews you, writes the spec and records your answers in `work/rfcs/0000-project-charter.md`. Later changes go through the governance-steward as RFCs.

By default the governance-steward records breaking spec changes as RFCs in `work/rfcs/` and goes on without asking you. To approve them before they apply, set `approve_breaking_changes: true` in the front matter of `work/spec.md`; an unattended run then waits for you at each one.

## Repository

| Path | Contents |
|---|---|
| `corpus/` | Your source texts |
| `work/` | The analysis: spec, plan, annotations, reconstructions |
| `models.yaml` | LLM providers and models ([environment.md](docs/environment.md#models)) |
| `method/` | Guidelines, schemas, templates and a worked example ([index](method/index.md)) |
| `harness/` | The machinery: agent definitions (`agents/`) and skills (`skills/`), independent of the agent framework; the checks behind the recipes (`toolkit/`, [README](harness/toolkit/README.md)); the generator of the opencode config (`adapters/`, [adapters.md](docs/adapters.md)) |
| `justfile` | The [recipes](docs/recipes.md) |
| `docs/` | [System overview](docs/overview.md), environment, recipes, adapters, [contributing](docs/contributing.md), design RFCs |

## License

[GNU Affero General Public License v3.0](LICENSE)
