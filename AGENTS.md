# AGENTS.md

## Cursor Cloud specific instructions

This repository (`awesome-deepseek-agent`) is **documentation-only**: a curated,
bilingual (EN + Simplified Chinese) collection of Markdown integration guides in
`docs/`, with screenshots in `docs/assets/`. There is **no application, service,
build system, package manager, lockfile, or database** — nothing needs to run to
"use" the product, and the update script is a no-op.

### What "development" means here

- Content lives in `docs/*.md` (English) + `docs/*.zh-CN.md` (Simplified Chinese),
  plus the tool tables in `README.md` and `README.zh-CN.md`.
- Review criteria for new/edited guides are in `CONTRIBUTING.md` (bilingual pairs,
  alphabetical README table ordering, current model names `deepseek-v4-pro` /
  `deepseek-v4-flash`, 1M context, images in `docs/assets/`). Use it as the source
  of truth rather than duplicating it here.

### Previewing docs (GitHub-accurate)

- There is no committed preview tooling. The canonical way to preview is
  [`grip`](https://github.com/joeyespo/grip) (renders Markdown via the GitHub API),
  which requires network access. Install ad hoc with
  `pip3 install --user --break-system-packages grip`, then serve the repo with
  `python3 -m grip . 0.0.0.0:6419 --wide` and open `http://localhost:6419/`
  (guides render at e.g. `http://localhost:6419/docs/cherry_studio.md`).
- `grip` is a preview convenience only; it is not a repository dependency and is
  intentionally left out of the update script.

### "Lint"/"test" equivalents

There is no formal linter or test suite. The meaningful integrity checks are:
bilingual EN/ZH pairs exist, README/guide/image links resolve, and no deprecated
model names (`deepseek-chat` / `deepseek-reasoner` / `deepseek-coder`) appear
outside `CONTRIBUTING.md` (which lists them intentionally as bad examples).

- Note: `docs/deepseek-droid-guide.md` uses the alternate `-zh.md` translation
  naming (`deepseek-droid-guide-zh.md`) rather than the `.zh-CN.md` convention and
  is not listed in the README tables. This is pre-existing; leave it unless a task
  asks otherwise.
