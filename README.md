# cspell-hygiene

An Agent Skill for auditing and sanitizing a repo's Code Spell Checker
(`streetsidesoftware.code-spell-checker`) configuration and custom
dictionaries.

Doctrine: **every declared word must trace to a live occurrence in the
codebase; every config/path must trace to something the extension can
actually load.** What traces to nothing is rot and gets pruned; a word whose
only occurrence is confined to one subtree but lives at the repo root is a
placement problem, surfaced for the owner's call; a genuinely project-wide
word is respected in place. One storage mechanism, not two: inline `words:`
is the default, and a standalone dictionary file needs a well-founded reason
to exist — absent one, its words get folded back into `words:` (with
consent). Verification is deterministic (grep, path existence, an actual
`cspell lint` run) — consent precedes every non-obvious change, including
installing the editor extension itself.

Split out of [config-hygiene](../config-hygiene) on 2026-07-16: cSpell's
multi-source silent merge (repo config + workspace settings + user profile
settings) and its "may need to install a VS Code extension" step diverge
enough from that skill's plain file-edit rhythm to warrant a dedicated,
multi-step procedure.

The skill is a **living document**: runs that discover new config-format
quirks, rot classes, or verification tricks feed amendments back into this
repo (with consent). Its git history is its changelog.

## Install

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\cspell-hygiene" -Target "<path-to-this-repo>"
```

## Use

In any project, ask the agent: *"audit the cspell config"*, *"clean up our
custom dictionary"*, *"check for stale spell-check words"*. Pairs naturally
with a `config-hygiene` pass, or runs standalone.
