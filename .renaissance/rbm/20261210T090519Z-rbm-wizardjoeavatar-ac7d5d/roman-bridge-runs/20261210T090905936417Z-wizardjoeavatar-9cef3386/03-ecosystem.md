# Ecosystem — jedisherpa/wizardjoeavatar

## 1. Identity

Local checkout of https://github.com/jedisherpa/wizardjoeavatar at commit `65b5988e96801cc21e9ca2ae814f7b28f7947d2e`, default branch `main`, clean at 2026-12-10T09:08:32Z. GitHub `license` is null. No root `LICENSE` file appeared in the inventory top-level file list.

source: GitHub repository object; `01-source.md`; inventory top-level names
confidence: observed

## 2. Declared purpose

`CODEX_GOAL.md` opens: "Build the complete procedural ASCILINE wizard avatar described by the numbered specifications in `docs/INDEX.md`." It requires "a carefully constructed, editable, server-authoritative procedural ASCII character—not a prerecorded video, flattened sprite, or moving PNG."

`README.md` says: "The production target is the ASCILINE Python service on port `8765`." The same page says "Rust experiments in this checkout are historical and are not production dependencies."

`AGENTS.md` says the numbered documents are "the product and acceptance contract" and "Do not declare completion until `docs/37-completion-gate.md` is satisfied."

source: `CODEX_GOAL.md`; `README.md`; `AGENTS.md`
confidence: observed

## 3. Domain and problem space

The tree is a character-performance system: square-cell avatars, fixed white stage, locomotion, speech mouth shapes, and a live frame stream intended to be compatible with ASCILINE. The original contract is one wizard. Later papers and assets add a pose library, a Character Director, a macOS companion, JoeVille cast candidates, and a Kingfisher beak-pair review. The newest commit only locks Kingfisher review assets.

source: `docs/INDEX.md`; `docs/37-completion-gate.md`; `git show --name-only HEAD`
confidence: observed

## 4. Who it is for

Mixed. An operator runs a local Python server and a browser page. A companion app is specified for a person using Prism GT on macOS. Other software is in scope: Prism/CDISS signals are described as sanitized visual advice. Codex-style agents are addressed by `AGENTS.md` and `CODEX_GOAL.md` as implementers of the numbered contract.

source: `README.md` "Animate from Prism GT audio"; `docs/37-completion-gate.md` item 32; `companion/README.md`
confidence: observed

## 5. Runtime and platform

Helper language rows, unchanged: Python 318 files, Rust 71, JavaScript 19, TypeScript 6, Shell 5, plus JSON, Markdown, HTML, TOML, and CSS. `pyproject.toml` depends on fastapi, uvicorn, and pillow, and requires Python `>=3.9`. The foreground runner defaults to host `127.0.0.1` and port `8000`. The README tells the operator to use port `8765`. `companion/README.md` requires macOS 12 or later, Rust, Node, and a pinned `uv` / CPython for a Tauri sidecar. Two browser surfaces exist: `web/avatar/` and `rust/wizard_avatar_engine/web/`.

source: `02-inventory.md`; `pyproject.toml`; `tools/run_wizard_avatar_server.py`; `README.md`; `companion/README.md`
confidence: observed

## 6. Adjacent ecosystem

Direct names in the inspected papers and manifests: ASCILINE frame streaming, FastAPI, Uvicorn, Pillow, Prism GT / CDISS visual advice, Tauri 2 companion, and a separate Prism repository named in the 2026-07-25 audit as `jedisherpa/prism-geometry-talk`. That neighboring repository was not opened. Inventory omissions include `uv.lock` and Cargo lockfiles, so transitive versions were not listed.

source: `pyproject.toml`; `README.md`; `docs/character-director/CURRENT_STATE_AUDIT_2026-07-25.md`; `02-inventory.json` omissions
confidence: observed

## 7. Paper trail

- `CODEX_GOAL.md` — build the procedural wizard; numbered docs are one prompt.
- `AGENTS.md` — docs are the acceptance contract; stop at `docs/37`.
- `README.md` — Python service on 8765; Rust called historical; wings required.
- `docs/INDEX.md` — index of docs `00` through `37` plus later programs.
- `docs/00-goal-and-visual-contract.md` — elderly winged wizard, cell construction, no flattened PNG.
- `docs/37-completion-gate.md` — 32-item gate, including rainbow wings and direct cell frames.
- `docs/30-visual-tests.md` — golden frames must keep stable rainbow wings.
- `evidence/wizard/FINAL_VERIFICATION.md` — first pass, gate not satisfied, base SHA `59f17bb2…`.
- `docs/wizard/COMPLIANCE_GAP_AUDIT.md` — 2026-07-12, gate "Not complete".
- `docs/cartoon-animation-program/CURRENT_STATE_AUDIT.md` — 2026-07-13, rates a Python runtime complete on other commits.
- `docs/pose-library-expansion/README.md` — calls the Rust ASCILINE server the production path.
- `docs/cartoon-animation-program/research/04-project-delivery.md` — claims docs 30 and 37 forbid wings.
- `docs/character-director/PRODUCTION_VERIFICATION.md` — 2026-07-18, strong partial, not production promotion.
- `docs/character-director/CURRENT_STATE_AUDIT_2026-07-25.md` — not a production-completion declaration.
- `docs/companion/PRODUCTION_READINESS.md` — local acceptance only, not public distribution.
- `docs/character-director/KINGFISHER_PAIRWISE_REVIEW_PROTOCOL_V1_2026-07-31.md` — review pairs stay `runtime_admitted` false.
- `assets/reference/README.md` — runtime uses generated JSON cells, not the source PNG stream.
- `DOCUMENT_MANIFEST.json` — lists docs `00`–`37` as the document set.

source: paths above
confidence: observed

## 8. What we did not read

Vision walk inspected fewer than 200 files. Unread as bodies: most of docs `01`–`29` and `31`–`36`, most Character Director reviews, JoeVille per-character audits, pose item tickets, evidence images, lockfiles, `.git`, and the omitted Kingfisher `generated` directory. The open GitHub issue body was not read. Tests were not executed. The Prism repository was not opened.

source: this run's read set
confidence: observed
