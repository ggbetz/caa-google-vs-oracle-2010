<div align="center">

<img src="docs/assets/logo.png" alt="Argunauts logo" width="120"/>

# Argunauts: Oracle v. Google — Google's Motion to Dismiss Count VIII (2010) — Systematic CAA

[![ci](https://github.com/ggbetz/caa-google-vs-oracle-2010/actions/workflows/ci.yml/badge.svg)](https://github.com/ggbetz/caa-google-vs-oracle-2010/actions/workflows/ci.yml)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
[![Open in GitHub Codespaces](https://img.shields.io/badge/open%20in-Codespaces-24292f?logo=github)](https://codespaces.new/ggbetz/caa-google-vs-oracle-2010)
[![Built with argunauts-starter](https://img.shields.io/badge/built%20with-argunauts--starter-6f42c1)](https://github.com/debatelab/argunauts-starter)
<!-- TODO after the run: add the argunauts-atlas badge, e.g.
[![View in argunauts-atlas](https://img.shields.io/badge/view_in-argunauts--atlas-3e8eaf)](https://debatelab.github.io/argunauts-atlas/caa/<SHOWCASE_ID>/)
-->

</div>

## About this repository

A systematic comprehensive argumentation analysis of **Google Inc.'s Motion to Dismiss Count VIII of Oracle's Complaint or, in the Alternative, for a More Definite Statement** (*Oracle America, Inc. v. Google Inc.*, No. 3:10-cv-03561-WHA, N.D. Cal., Dkt. 33, filed 4 October 2010). This is the motion in which Google challenges the copyright count of Oracle's Java/Android complaint on the pleadings. Built with the [argunauts-starter template](https://github.com/debatelab/argunauts-starter).

> [!TIP]
> **Why this corpus.** The same motion is the subject of a legal-AI reasoning benchmark on *Overfitting Dicta*: [Oracle v. Google Dkt. 33 — Motion to Dismiss Count VIII](https://overfittingdicta.com/legal-ai-benchmarks/oracle-v-google/motion-to-dismiss-count-8). The benchmark tests how well frontier models analyse the motion's arguments, apply the authorities it cites, and connect the complaint's allegations to the relief requested. It breaks the argument into 17 "reasoning pathways" and scores model outputs with pairwise rankings and atomic criteria. A CAA of the same text gives an explicit, checkable reconstruction of the motion's argumentation, which can be set against those model outputs once the run is complete (see [Comparison with the benchmark](#comparison-with-the-overfitting-dicta-benchmark)).

**Source.** One text in [`corpus/`](corpus/):

- [`Oracle v. Google — Motion to Dismiss Count VIII (Dkt. 33).md`](<corpus/Oracle v. Google — Motion to Dismiss Count VIII (Dkt. 33).md>): Google Inc. (counsel: King & Spalding LLP), *Google Inc.'s Motion to Dismiss Count VIII of Plaintiff's Complaint or, in the Alternative, for a More Definite Statement*, 4 October 2010; about 5,400 words. This is a Markdown transcription of the filed PDF (from Dockets.Justia.com). The transcription drops the pleading-paper line numbers, running footers and page numbers, rejoins words split across lines, and keeps the 26 footnotes as Markdown footnotes. Errors in the filing itself are kept as filed.

**What's in the motion.** Google asks the court to dismiss Count VIII (copyright infringement) under Rule 12(b)(6), or else to order Oracle to give a more definite statement under Rule 12(e). After a factual background on the open-source Android platform, the Dalvik VM and Oracle's two asserted copyright registrations (Java 2 SE 1.4 and Java SE 5.0), the motion argues:

- *Pleading standard:* under *Twombly*, *Iqbal* and Form 19, as applied in *Miller v. Facebook* and *Cutler v. Enzymes*, a copyright complaint must identify the infringing work and say *how* it infringes.
- *Direct infringement:* Oracle's ¶ 39 only recites the § 106 rights. It names no accused work, no type of material and no manner of copying in an 11-million-line platform whose source is entirely public, so Oracle cannot plead a need for discovery.
- *Secondary liability:* "obtaining" and "using" are not exclusive rights under § 106, and Oracle pleads no third-party infringement and no inducing act by Google (*Perfect 10 v. Visa*).
- *Alternative relief:* on the model of *Sega v. Accolade*, Oracle should at least be ordered to specify the works, portions, derivative works and acts it accuses.

**Setup.** The *systematic* profile in [`work/spec.md`](work/spec.md), tailored in onboarding; decisions and the principal's answers are recorded in the [project charter](work/rfcs/0000-project-charter.md). Changes from the profile defaults:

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

In short, every argument that directly supports or attacks a central (root) claim is reconstructed at fine scale and formalized. Goals, rationality standard (deductive validity in classical logic), documentation and accuracy (systematic over exegetic accuracy) are the profile defaults. Formalization coverage is `selected`, so beyond the root-adjacent arguments, only select key arguments are formalized. Breaking spec changes need no approval during the run, and the run covers the whole corpus step by step, with no pilot slice.

**Results.** *Pending: the analysis has not been run yet.*

<!-- TODO after the run, following the caa-netzdebatte-bge README:
- Validation status: `just all-validate` (errors/warnings), milestones in work/plan.md closed, review-lead verdict on the spec.
- Central claims and how the analysis is organized around them (link the RFCs in work/rfcs/).
- Map statistics: arguments, claims, support/attack relations, connected components (`just all-stats`).
- Reconstructions: how many arguments are reconstructed, how many are formalized and checked with Z3.
- Annotations: number of spans.
- Run facts: sessions, agent sessions, duration, models and reasoning effort; logs in runs/.
-->

Known weaknesses, measured against the spec:

- *Pending.* <!-- TODO after the run: weaknesses measured against work/spec.md, each with *Why* and, where useful, *Reading*. -->

<!-- TODO after the run: render the map and add it here, e.g.
[![Argument map of Google's motion to dismiss Count VIII](docs/assets/argument-map.png)](docs/assets/argument-map.png)

*Argument map rendered from [`work/reconstructions/main.argdown`](work/reconstructions/main.argdown), the map with the reconstructions folded in. Dark nodes are arguments, white nodes claims; green arrows are supports, red arrows attacks.*
-->

### Comparison with the Overfitting Dicta benchmark

*Pending: to be done after the run.* The plan is to set the CAA's central claims, argument map and reconstructions against the benchmark's 17 reasoning pathways and the model outputs published there. This would show which of the motion's lines of reasoning the models found or missed, and where an explicit reconstruction differs from their reading.

<!-- TODO after the run: method of comparison, pathway-by-pathway correspondence to map nodes / reconstructed arguments, findings. -->

**Licence note.** The corpus is a public court filing written by Google's counsel and obtained from Dockets.Justia.com. It is not covered by this repository's AGPL-3.0 licence. <!-- TODO before release: licence for showcase bundles (work/ and runs/), e.g. CC BY 4.0 except for the reproduced corpus text. -->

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
