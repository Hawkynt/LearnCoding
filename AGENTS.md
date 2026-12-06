# Agent guide — LearnCoding

Working agreement for **all** coding agents (Claude Code, Codex, Copilot, …)
and human contributors working in this repository. These rules are not
optional. The full house spec lives in the `Hawkynt/project-template` repo
(`STANDARD.md`); this file is the per-repo distillation.

## What this is

A **creative-content repo**: the article ("how to learn any programming
language, level by level") lives in `README.md`. The "build" is rendering it
— `_build.yml` compiles HTML + PDF via pandoc/XeLaTeX, shared by CI, nightly
and release so what's validated is exactly what's published.

## Commits

- **Group changes semantically/logically** — one concern per commit (one
  phase reworked, one proofreading pass, one structural change).
- **Every subject line starts with a prefix**:
  - `+` added content (new phase, new section)
  - `-` removed content
  - `*` changed content/structure (rework, proofreading, reordering)
  - `#` mistake fixed (typos, wrong facts, broken links)
  - `!` critical todo / open issue worth recording
- Never start a subject with "fix"/"bugfix"/"changed"/"modified" — the prefix
  already says it.
- **No AI traces anywhere**: no `Co-Authored-By` AI lines, no "Generated with"
  footers, no agent mentions in messages, comments, or authorship.

## The loop (always, in this order)

1. **Before committing**: render locally if pandoc is available —
   `pandoc README.md -f gfm -s --toc -o /tmp/check.html` — and keep the
   `## History` section current when the article content changes
   (`yyyyMMdd - <what>` entries, newest first).
2. **Commit** (rules above), **push** to a working branch and open a pull request to `main`.
3. **Wait for CI** and fix until green.
   The pull request merges through the **merge train** once its gate run is green — the
   owner's pull requests automatically, anybody else's after the owner comments `/merge`.
   Never push to `main`, never merge by hand.
4. **Wait for the nightly**: on `main`, a successful CI run triggers
   `nightly.yml` (renders the validated SHA, publishes the `nightly-yyyyMMdd`
   prerelease with the PDF/HTML, GFS-prunes old nightlies). Watch it the same
   way; if it fails, fix, go to 1.
5. **Loop until everything is green.** A pushed change isn't done while any
   workflow it triggered is red.

Stable releases are **manual** (`gh workflow run release.yml`) — they refresh
`CHANGELOG.md` and publish the rendered PDF/HTML under a dated `vyyyyMMdd`
tag. Never cut one unless explicitly asked. `CHANGELOG.md` is generated from
commit subjects — never edit it by hand.

## Document conventions

- **Exactly one H1** (`# LearnCoding`); chapters are `##`, phases `###`,
  topics `####` and deeper. Never re-introduce additional H1s.
- Keep the standard frame: title → badges → one-line `>` blockquote; the
  standard sections use the fixed emoji mapping (`## ❤️ Support`,
  `## 📜 License`); article chapters keep plain headers.
- The badge block is web chrome — CI strips it for the rendered artifacts, so
  keep badge lines self-contained (one badge per line, shields.io URLs).
- License is **CC BY-NC-SA 4.0** (creative content, not code) — don't swap it
  for a software license; the `## ❤️ Support` section and
  `.github/FUNDING.yml` stay intact.
