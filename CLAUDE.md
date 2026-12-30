# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo produces

A single release artifact, `nolte-styles.zip`, that downstream projects consume as a Vale `Packages` entry. There is no application code — the "build" just stages `src/` into `./build/nolte-styles/` (including `src/.vale.ini`) and zips it. Every change here ultimately flows out through a GitHub Release.

## Layout that matters

- `src/.vale.ini` — the `.vale.ini` that ships *inside* the zip. `StylesPath = styles` and `Vocab = technical` are resolved relative to the consumer's unpacked package, not this repo.
- `/.vale.ini` (repo root) — dogfoods the shipped assets: `StylesPath = src/styles`, `Vocab = technical, esphome`. `task test` (`vale .`) lints this repo's own Markdown through the same vocabularies consumers get from the zip. Scope blocks exempt `CLAUDE.md`, `spec/README.md`, `spec/**/de.md`, and `docs/de/**` from `Vale.Spelling` (the German docs aren't spell-checked against the English dictionary).
- `src/styles/config/vocabularies/<group>/accept.txt` — the actual vocabularies. One entry per line; Vale treats entries as regex, so patterns like `[Aa]llowlist` or `CLIs?` are intentional and expand both cases/forms. Existing groups: `technical`, `esphome`.
- `src/styles/nolte-styles/` — placeholder for a future custom Vale style (currently only `.keep`). `src/.vale.ini` already references `nolte-styles` in `BasedOnStyles`, so adding rule YAML here will light up automatically in the next release.
- `docs/{en,de}/glossary.md` — every term any `accept.txt` accepts is defined here, in both languages. `scripts/check_glossary_coverage.py` (`task glossary:check`, also a pre-commit hook) expands each regex entry to its accepted forms and fails on any term missing from either glossary, so a vocabulary term can't ship undefined. Hard cases — variants folded into a sibling's definition, or non-lemma patterns like the GPIO pin range — are recorded in `scripts/glossary_aliases.yml`. To add a term: edit `accept.txt`, run `task glossary:stubs`, fill the `TODO` in both files. See the [curation spec](spec/vocabulary-and-style-curation/en.md).
- `scripts/check_vocab_terms.py` (`task vocab:check`, also a pre-commit hook) — Vale turns every `accept.txt` entry into a `Vale.Terms` substitution, so this check lints every expanded form against the shipped vocabularies (each group alone and all together) and fails when an accepted form or the sentence-initial capital of a lowercase form gets flagged (so a plain lowercase entry is written `[Cc]ron`), or when an entry forces its casing onto an ordinary English word (v0.2.0's `REST` flagged "the rest of" in consumers, #40). Deliberate brand casing goes into `scripts/vocab_terms_allow.yml` with a reason. `task vocab:check` and `task glossary:test` run through their pre-commit hooks, which install the pinned PyPI `vale` wrapper, so local and CI runs use the same Vale.

## Task entry points

`Taskfile.yml` wraps the canonical local commands:

- `task lint` — pre-commit across the tree (includes the glossary-coverage gate)
- `task test` — `vale .` against this repo's own Markdown
- `task glossary:check` — fail if any `accept.txt` term lacks a glossary entry (EN and DE)
- `task glossary:stubs` — scaffold `TODO` glossary stubs for uncovered terms
- `task glossary:test` — the glossary and Vale.Terms checkers' regression tests (`unittest` under `scripts/tests/`, run through its pre-commit hook)
- `task vocab:check` — fail if an `accept.txt` entry makes `Vale.Terms` flag an accepted form or an ordinary English word
- `task docs` — `mkdocs build --strict`
- `task docs:serve` — live-reload MkDocs preview
- `task build` — stages `src/` into `./build/nolte-styles/` and zips it

Prefer the Taskfile targets over the raw commands; CI and local runs stay in sync that way.

## Build the archive locally

`task build` is the shorthand, and the release workflow (`.github/workflows/release-publish.yml`) runs it too. Raw form for reference (mirrors the `build` task in `Taskfile.yml`):

```sh
rm -rf ./build/nolte-styles ./build/nolte-styles.zip
mkdir -p ./build/nolte-styles
cp -R src/* ./build/nolte-styles/
cp src/.vale.ini ./build/nolte-styles/.vale.ini
cp LICENSE ./build/nolte-styles/LICENSE
(cd ./build && zip -r nolte-styles.zip nolte-styles)
```

The leading `rm -rf` matters: `zip -r` updates an existing archive in place, so a stale `nolte-styles.zip` would keep entries removed from `src/`. Note the explicit second `cp` for `.vale.ini` — `cp -R src/*` misses dotfiles. The subshell is deliberate so the working directory stays at the repo root afterwards.

## Specs live under `spec/`

Engineering specs — scope rules for vocabularies, curation process, acceptance criteria — live under `spec/<slug>/<lang>.md` with EN as canonical and DE as translation. Start at `spec/README.md` for the current index. When you change behaviour that a spec describes, update the canonical EN version and keep translations structurally in sync (same headings, same requirement bullets).

## Docs site

MkDocs Material, bilingual via `mkdocs-static-i18n` (`docs_structure: folder`). English is the default; pages live under `docs/en/` and the German translations under `docs/de/`, with `docs/css/` shared language-neutrally. Both `docs/en/index.md` and `docs/de/index.md` pull fragments from `README.md` via `include-markdown` (path `../../README.md`) between the `<!--intro-start-->`, `<!--archive-structure-start-->`, `<!--usage-start-->` marker pairs — those fragments stay English in both languages (they carry code), so keep the markers intact. Nav labels are translated in `mkdocs.yml` under the `i18n` plugin's `nav_translations`. When you add or rename a page, mirror it in both language trees.

```sh
pip install -r requirements-dev.txt
mkdocs serve
```

## CI and release flow

All heavy lifting is delegated to reusable workflows in `nolte/gh-plumbing` (pinned by commit SHA with the release tag as a comment; Renovate bumps them):

- `build-static-tests.yaml` — pre-commit, `mkdocs build --strict`, and Trivy on every pull request and on pushes to `develop`; chain-bench too, except on fork pull requests. The checks `develop` requires are declared in `.github/settings.yml`; renaming a job changes its check name there.
- `spelling.yaml` — runs Vale against the PR using this package's own vocab.
- `release-drafter.yml` + `release-publish.yml` — release-drafter maintains the draft; `release-publish.yml` first calls `reusable-release-archive.yml`, which builds via `task build`, attests the build provenance of `nolte-styles.zip` and attaches it to the draft, and only then publishes. The archive is never attached to an already published release, and the release notes are never rewritten. Version bumps happen by publishing a release, not by editing a file.
- `release-cd-deliver-docs.yml` — publishes the MkDocs site.
- `release-cd-refresh-master.yml` / `automerge.yaml` — branch hygiene; `develop` is the default working branch, `main` is the release target.

Renovate config extends the shared `nolte/gh-plumbing` common preset, so dependency PRs come in grouped (`group:all`).

## Pre-commit

`pre-commit install` once; the hooks are `check-yaml`, `end-of-file-fixer`, `trailing-whitespace`, and the local `glossary-coverage`, `vocab-terms`, and `glossary-checker-tests`. Don't skip them — CI re-runs the same hooks via the reusable pre-commit workflow.
