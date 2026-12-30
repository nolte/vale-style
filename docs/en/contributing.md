# Contributing

The maintenance rules for this package are codified in the [Vocabulary and Style Curation spec](https://github.com/nolte/vale-style/blob/main/spec/vocabulary-and-style-curation/en.md). This page is the task-level cookbook — read the spec for the reasoning behind these steps.

## Adding a term to a vocabulary

1. Pick the narrowest group that fits: project-agnostic terms go in `src/styles/config/vocabularies/technical/accept.txt`; ESPHome-specific hardware, GPIO pins, or YAML keys go in `src/styles/config/vocabularies/esphome/accept.txt`. Introduce a new group only when a clearly bounded domain warrants it — and in the same PR update `docs/en/vocabularies.md`, `docs/de/vocabularies.md`, and the `README.md` list.
2. Before adding a term, confirm a current English dictionary still flags it. Words Vale's base dictionary already knows don't belong in `accept.txt`.
3. Add the term on its own line. Prefer a **regex that collapses variants** (`CLIs?`, `[Hh]ostnames?`, `GPIO(0[0-9]|[1-3][0-9])`) over multiple literal entries.
4. Keep entries case-sensitive unless the term really should match any casing — the vocabulary doubles as a nudge toward the correct spelling.
5. `accept.txt` files hold regex entries only: no blank lines, no comment lines, because Vale treats every line as a pattern.
6. Run `task vocab:check`. Vale turns every entry into a `Vale.Terms` substitution, so an entry must not flag a form another entry accepts, nor force its casing onto an ordinary English word (`REST` used to flag "the rest of"). The check names the offending entry; the fixes are listed under [How entries are matched](vocabularies.md#how-entries-are-matched).

## Adding a Vale rule

The directory `src/styles/nolte-styles/` is the home for custom Vale rule YAMLs. The shipped `src/.vale.ini` already lists `nolte-styles` in `BasedOnStyles`, so:

- Drop a new rule file at `src/styles/nolte-styles/<RuleName>.yml` (following [Vale's rule format](https://vale.sh/docs/topics/styles/)).
- No edit to `src/.vale.ini` is required — new rules activate automatically in the next release.
- Today the directory contains only a `.keep` file; the first real rule earns its own spec under `spec/` before landing.

## Testing changes locally

Build the package zip the same way CI does (`task build` runs exactly these steps), then point a test project at the local zip:

```sh
rm -rf ./build/nolte-styles ./build/nolte-styles.zip
mkdir -p ./build/nolte-styles
cp -R src/* ./build/nolte-styles/
cp src/.vale.ini ./build/nolte-styles/.vale.ini
cp LICENSE ./build/nolte-styles/LICENSE
(cd ./build && zip -r nolte-styles.zip nolte-styles)
```

The explicit second `cp` is required: `cp -R src/*` does not include the leading-dot `.vale.ini`.

In a consumer project, temporarily replace the `Packages =` URL with the local path:

```ini
Packages = ./path/to/build/nolte-styles.zip
```

Then run `vale sync && vale .` against a sample doc that exercises your new term or rule.

This repo also dogfoods its own assets: the root `.vale.ini` points at `src/styles` and activates `technical, esphome`, so `vale .` at the repo root lints this package's own Markdown using its own vocabularies.

## Pre-commit

Install the hooks once:

```sh
pip install -r requirements-dev.txt
pre-commit install
```

They run `check-yaml`, `end-of-file-fixer`, and `trailing-whitespace`, plus three local hooks: `glossary-coverage`, `vocab-terms`, and `glossary-checker-tests` — the same hooks CI runs via the reusable `nolte/gh-plumbing` pre-commit workflow. Don't skip them.

## Release flow

Releases are cut through GitHub Releases:

1. Release-drafter maintains a draft release that targets `develop` as PRs merge.
2. Running `.github/workflows/release-publish.yml` builds `nolte-styles.zip` with `task build`, attests its build provenance, attaches it to the draft, and then publishes the draft. Check a downloaded archive with:

    ```sh
    gh attestation verify nolte-styles.zip --repo nolte/vale-style \
      --signer-workflow nolte/gh-plumbing/.github/workflows/reusable-release-archive.yml \
      --source-ref refs/heads/develop
    ```

    The reusable workflow in `nolte/gh-plumbing` signs the record, so the command fails without `--signer-workflow`.
3. `release-cd-deliver-docs.yml` publishes the updated MkDocs site.

There is no version file in the repo — the release tag *is* the version.
