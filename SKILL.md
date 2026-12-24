---
name: cspell-hygiene
description: Audit and sanitize a repo's Code Spell Checker (cSpell) configuration and custom dictionaries — discover or bootstrap the config, validate it against the extension's requirements, verify dictionary file paths/contents, and prune words that no longer occur in the codebase while keeping every surviving word at the scope closest to its use. Use when asked to clean up cspell/spell-check config, audit custom dictionaries, or as a targeted follow-up to a config-hygiene pass.
---

# cspell-hygiene — keep the spell-checker's word lists true

A stray custom word costs nothing to add and nothing visibly wrong when it
rots: no diagnostic fires when a `dictionaryDefinitions[].path` points at a
deleted file, when the same word is declared at three scopes at once, or when
a word outlives the one call site it was added for by ten refactors. This
skill audits a repo's Code Spell Checker
(`streetsidesoftware.code-spell-checker`) configuration end to end — from "no
config exists yet" through "the dictionaries are internally consistent" —
and repairs the divergence.

## Doctrine

**Every declared word must trace to a live occurrence; every config/path
must trace to something the extension can actually load.**

- a word in `words:` / `ignoreWords:` / a custom dictionary file → a literal
  occurrence of that word in the codebase, outside cSpell config files
  themselves
- a `dictionaryDefinitions[].path` → an existing file, in the format the
  extension requires — **and** a well-founded reason it couldn't just be
  `words:` entries in a config file (default: it has no such reason)
- a config file → valid syntax for its format, and keys the extension's
  schema actually recognizes

A word or path that traces to nothing is rot. A word whose only occurrence
is confined to one subtree, sitting at the repo root, traces to a *placement*
problem even without being rot — see step 6.

**One storage mechanism, not two.** The extension supports both inline
`words:` in a config file and standalone dictionary files wired through
`dictionaryDefinitions`. Splitting words across both buys nothing but a
second container to keep in sync and a path that can silently rot — so the
default, absent a specific reason otherwise, is `words:` only. A standalone
dictionary is justified when the list is large or generated enough that
inlining it would make the config file unwieldy, or when the word list is
genuinely consumed by something outside cSpell (a shared build/lint tool).
"It's already there" and "keeps things organized" are not, by themselves,
well-founded reasons — see step 3.

## Scope discovery

cSpell's config/word sources are silently merged; audit every layer, since a
broken or duplicated entry in any of them produces no editor diagnostic:

- **Repo config**, at root and at any nested folder (cspell walks upward from
  each linted file to its nearest config and layers outward configs
  additively): any of the extension's recognized names — `cspell.json`,
  `cspell.jsonc`, `cspell.yaml`, `cspell.yml`, `cspell.config.json`,
  `cspell.config.jsonc`, `cspell.config.yaml`, `cspell.config.yml`,
  `cspell.config.js`, `cspell.config.cjs`, `cspell.config.mjs`, and the
  dotted equivalents (`.cspell.json`, `.cspellrc`, `.cspellrc.json`,
  `.cspellrc.yaml`, `.cspellrc.yml`, `.cspellrc.js`, `.cspellrc.cjs`), plus a
  `"cSpell"` key embedded directly in `package.json`.
- **Workspace settings** — `.vscode/settings.json` (`cSpell.words`,
  `cSpell.customDictionaries`, etc.).
- **User/profile settings**, outside the repo entirely (e.g.
  `%APPDATA%\Code\User\settings.json`, or
  `...\User\profiles\<id>\settings.json` for a named profile) — read for
  cross-checking only; never edit a machine-local profile from a repo audit.
  A profile-level dictionary is legitimate only if it's genuinely personal
  or cross-project; if it duplicates something that should be repo-level,
  surface it, don't wash it.

Treat each nested folder-local config as its own scope for the placement
policy in step 6 — the point of a local config is that it can be deleted
atomically with the folder it describes.

## Procedure

### 1. Locate or bootstrap the config

Search the discovery list above.

- Found a repo config → go to step 2.
- **None found anywhere in repo scope:**
  - Check whether the extension is actually installed (`code
    --list-extensions` includes `streetsidesoftware.code-spell-checker`;
    `.vscode/extensions.json` recommendations is a weaker secondary signal).
  - If not installed: installing it is an editor/workspace-affecting action,
    not a file edit — surface this explicitly and get consent before running
    `code --install-extension streetsidesoftware.code-spell-checker`. Never
    install silently.
  - Either way, propose creating a minimal root config, `cspell.config.json`
    (the house skeleton):
    ```json
    {
      "dictionaries": [],
      "dictionaryDefinitions": [],
      "ignorePaths": [],
      "ignoreWords": [],
      "import": [],
      "version": "0.2",
      "words": []
    }
    ```
    unless the project already centralizes config in `package.json`'s
    `"cSpell"` key — extend that instead of introducing a second source of
    truth.

### 2. Validate the config itself

- Confirm the file parses cleanly for its format (JSON/JSONC/YAML/JS) — a
  syntax error means the extension drops the whole file with no guaranteed
  editor diagnostic.
- Check top-level keys against the schema the extension actually reads
  (`version`, `language`, `words`, `ignoreWords`, `flagWords`,
  `suggestWords`, `dictionaries`, `dictionaryDefinitions`, `ignorePaths`,
  `overrides`, `import`, `useGitignore`, `allowCompoundWords`,
  `caseSensitive`, `patterns`, `ignoreRegExpList`, `includeRegExpList`,
  `minWordLength`, `enabledLanguageIds`, …) — an unrecognized key (e.g. the
  singular typo `dictionaryDefinition`) is silently ignored by the
  extension; flag it as a likely typo.
  <!-- https://raw.githubusercontent.com/streetsidesoftware/cspell/main/cspell.schema.json
       carries the authoritative key/type list if this roster drifts. -->
- Confirm `version` is present and is a version the installed `cspell`
  understands (currently `'0.2'`); a missing/unknown version falls back to
  defaults without warning.
- Strongest real-world signal: if `cspell` is available (`npx cspell
  --version`, or already a devDependency), actually lint one real tracked
  file with it (the repo's own lint script if one already wraps cspell,
  otherwise `npx cspell lint --no-progress <file>`) and read stderr for a
  config-load error — there is no separate "validate config" subcommand, a
  real run is the check.

### 3. Challenge any `dictionaryDefinitions` before trusting them

Per the one-mechanism doctrine above, a non-empty `dictionaryDefinitions`
is itself a finding, not a given:

- For each entry, ask whether a well-founded reason exists for it to be a
  standalone file rather than `words:` in the nearest config (list is
  large/generated, or genuinely consumed by something outside cSpell).
- No such reason found → surface as suspected intent (category 2, **not**
  automatic rot — this is a structural change, not a prune): propose folding
  the file's words into the nearest config's `words:` (deduped against what's
  already there) and deleting both the `dictionaryDefinitions` entry and the
  now-unused file. Get consent before merging; don't do it silently.
- A reason survives scrutiny → keep the definition and validate it (below).
- Never introduce a *new* dictionary file when bootstrapping (step 1) or
  relocating words (step 6) — write straight into the target config's
  `words:` unless that specific word list has its own well-founded reason.

For any `dictionaryDefinitions` entry that survives the challenge, validate
it:

- Resolve its `path` relative to the *defining* config file (not
  necessarily the repo root) and confirm the target exists on disk — a
  broken path is dropped silently, never surfaced by the extension.
- Read the resolved file and confirm its format: plain text, one word (or a
  space-separated group of words, each treated as its own entry) per line,
  blank lines allowed, lines starting with `#` are comments. Flag anything
  that looks like a different format pasted in by mistake (JSON array, CSV,
  etc.).
- Cross-check `dictionaries: [...]` against `dictionaryDefinitions[].name`:
  a definition never enabled is dead weight; an enabled name with no
  matching definition is broken.

### 4. Prune stale entries

For every word found anywhere in scope — a config's `words:`/`ignoreWords:`
list, or a line in a custom dictionary file:

- Grep the codebase (case-insensitive, whole-word) for the literal word
  outside of cSpell config/dictionary files.
- No hit anywhere → provable rot: remove it, itemize with the (absence of)
  grep result in the report. Low-stakes and git-reversible, so a cheap
  sample search is enough; don't over-invest in exhaustiveness here.
- A hit only inside another config/dictionary file, not real code/docs,
  isn't justification — that's the duplicate case, handled next.

### 5. Cross-file dedup, kept at the nearest scope

Build the set of every word declared across every discovered scope (root
`words:`, any nested folder config's `words:`, every dictionary file). For
any word declared in more than one place:

- Find its actual occurrence(s) in the codebase.
- Keep the declaration at the scope closest to those occurrences (the
  deepest config/dictionary that still covers all of them); remove it from
  every broader/higher scope.
- This is provable rot — wash without asking. The broader copy left in
  place would otherwise silently outlive the folder it was really about.

### 6. Placement policy — not only a dedup concern

Applies even to a word with **no** duplicate today: a single word sitting in
the root config/dictionary is a placement question on its own.

- If a word's only occurrence(s) are confined to one subtree (a package, a
  module folder, a fixtures directory), it belongs in a config's `words:`
  scoped to that subtree — root scope is for words that are genuinely
  project-wide (span multiple unrelated subtrees, or are structural: author
  name, org name, tool names referenced from root-level config).
- Surface any root-scoped word whose occurrences are all confined to one
  subtree as suspected intent (never wash automatically): propose relocating
  it into (or creating) a local config's `words:` next to that subtree —
  never a new dictionary file, per the one-mechanism doctrine. The user may
  have deliberately centralized it — get the call before moving it.
- This step is the retroactive check for words that already drifted to the
  root; a brand-new word added during unrelated work should default to
  local scope from the start.

## Verification invariants

- The word set before and after must differ only by the pruned / relocated /
  deduped entries itemized in the report — nothing still-in-use goes
  missing.
- After any dictionary or config edit, re-run the real spell-check surface
  (existing lint script, or `npx cspell lint` on representative files,
  including any file that uses a relocated or pruned word) and confirm no
  new "unknown word" diagnostic appears for anything touched.
- Re-run the step-3 path resolution after any edit that moves a dictionary
  file or changes a `path` field.

## Report

Same shape as `config-hygiene`: washed (itemized, with the grep/path proof),
asked-and-decided (dictionary-to-`words:` folding from step 3, placement
proposals from step 6, extension-install consent from step 1), respected
exceptions, new findings beyond this procedure. Consent precedes every
non-obvious action, never follows it.

## Relationship to config-hygiene

Split out of `config-hygiene`'s audit roster (2026-07-16): cSpell handling
diverges from that skill's shared rhythm in two ways — it can require an
action outside plain file edits (installing a VS Code extension), and its
multi-source merge behavior (repo config + workspace settings + user profile
settings, all silent on conflict) needs its own discover/validate/prune
pipeline rather than a single roster bullet. `config-hygiene` still owns the
top-level decision to hand off here when its audit roster walk reaches
cSpell.

## Self-amendment — this skill stays alive

Same living-document policy as `config-hygiene`: a run that discovers a new
config-format quirk, a new rot/placement class, or a corrected recipe
proposes the amendment back into this SKILL.md with the user's consent.
Project-specific facts stay in that project's CLAUDE.md or agent memory, not
here. This repo's git history is its changelog.
