# Seat

## Q1 Purpose

What is the core purpose this piece of software is built to achieve?

The root papers and the Python entrypoints describe a server-authoritative square-cell wizard that stands on a fixed white stage, walks, flies, changes expression, moves its mouth, and sends generated cells over a WebSocket. `CODEX_GOAL.md` and `docs/37-completion-gate.md` forbid substituting a prerecorded video, flattened sprite, or moving PNG. `README.md` names the Python service as the production target and calls the Rust tree historical. `docs/pose-library-expansion/README.md` names the Rust ASCILINE server as that program's production path. Those two production claims disagree. The newest commit does not change `wizard_avatar/`; it locks a Kingfisher beak pair whose protocol keeps `runtime_admitted` false. So the core purpose evidenced at the root is still the live procedural character, while the tip of `main` is a review-only asset lock for a second character.

Purpose test: This repository is for running a server-owned square-cell character on a fixed white stage, and streaming that character's movement, expression, and speech as generated cells rather than as a played-back picture.

## Q2 Finished state

What would this repository's software stack work like in its finished state?

An operator starts the Python server and opens the browser page. The page shows Wizard Joe as colored square cells on a white background with a faint checkered floor. Keyboard, gamepad-shaped input, and semantic HTTP routes move him, turn him through eight directions, walk circles and a figure-eight, and play expressions and actions while speech drives the mouth. Frames leave through `/ws/avatar/wizard` with adaptive encoding, and a reconnect can resync. Prism, when connected, may send sanitized visual advice and must not become the authority that moves the character. A macOS companion can supervise its own packaged Python child for a local Prism user. The numbered gate in `docs/37-completion-gate.md` is the root picture of done. Later papers add a Character Director and more characters, and they still withhold production promotion and public companion distribution. Inference: the finished stack is this same Python service, companion, and frame protocol brought up to those written gates, not a replacement engine.

## Q3 Gap

What is the gap between where we are now and that finished state?

Missing product versus missing polish, from files:

The early receipt `evidence/wizard/FINAL_VERIFICATION.md` says the 38-document gate is not satisfied and names a different base commit. `docs/wizard/COMPLIANCE_GAP_AUDIT.md` (2026-07-12) marks doc 37 "Not complete". Later pages on other commits claim a working Python runtime (`docs/cartoon-animation-program/CURRENT_STATE_AUDIT.md`) and then refuse production promotion (`docs/character-director/PRODUCTION_VERIFICATION.md`, `docs/character-director/CURRENT_STATE_AUDIT_2026-07-25.md`). `docs/companion/PRODUCTION_READINESS.md` lists four release blockers and says not to call the companion production-ready. `AGENTS.md` still points completion at `docs/37-completion-gate.md`. This run did not execute the test suite, so current pass/fail on HEAD is NOT_TESTED.

Pieces that exist and do not yet do the Kingfisher job: HEAD adds Kingfisher review assets, and the protocol says `user_approved` and `runtime_admitted` stay false. A search found no `kingfisher` string under `wizard_avatar` Python or definition JSON.

Paper gaps that block a single "done":

- `README.md` says production is Python on port 8765 and Rust is historical. `docs/pose-library-expansion/README.md` says the Rust server is the production path. Both sentences are in the tree.
- `README.md` tells the operator to use port 8765. `tools/run_wizard_avatar_server.py` defaults to port 8000.
- `docs/cartoon-animation-program/research/04-project-delivery.md` says docs 30 and 37 forbid wings. Current `docs/30-visual-tests.md` line 47 and `docs/37-completion-gate.md` line 4 require rainbow wings.

Missing polish is not the whole gap. The root contract is still an unclosed gate, the newest character work is explicitly not admitted to the runtime, and the papers disagree about which server is production. Whether the Python routes actually sustain 24 FPS, reconnect, and the browser demo on this commit is NOT_TESTED.

## Q4 Child sequence

What would a child with no context need to see and or hear first, then second, then third, in order to understand what this is for?

### First

- See: A wizard made of colored squares standing on a white floor.
- Hear: This is a picture the computer draws one square at a time, so the wizard can be moved while you watch.

### Second

- See: The same wizard walking, turning, and opening his mouth while a window stays open on the computer.
- Hear: The computer in charge decides where he stands and what his face does, and it sends that drawing to the window.

### Third

- See: A stack of instruction pages, a later note that says the big checklist is still unfinished, and a bird-character folder from the newest save that says it is not allowed into the show yet.
- Hear: People are still building the show, and the newest pictures of the bird are practice pictures, not the live wizard.

## Evidence

- `CODEX_GOAL.md` — procedural character, not a prerecorded video or flattened sprite
- `README.md` lines 24, 37–42, 76–82 — wings required; Python on 8765; Rust called historical; run instructions
- `AGENTS.md` lines 7–9 and 22–23 — numbered docs are the contract; completion waits on doc 37
- `docs/37-completion-gate.md` lines 1–32 and 38 — the gate, including wings and direct cell frames
- `docs/30-visual-tests.md` line 47 — stable rainbow wings
- `docs/00-goal-and-visual-contract.md` lines 1–28 — cell construction, no flattened PNG
- `assets/reference/README.md` lines 53–58 — runtime uses generated JSON cells
- `wizard_avatar/server.py` lines 871–927 and 965–976 — move, path, circle, figure-eight, expression, speak; websocket defaults codec to adaptive
- `wizard_avatar/frame_source.py` line 261 — `ProceduralWizardFrameSource`
- `wizard_avatar/definitions/wizard_joe_character_package.json` — `wizard-joe-v1`, `asciline_square_cells`
- `tools/run_wizard_avatar_server.py` lines 28–39 — default port 8000, default character Wizard Joe
- `pyproject.toml` — fastapi, uvicorn, pillow
- `evidence/wizard/FINAL_VERIFICATION.md` — first pass, gate not satisfied, other SHA
- `docs/wizard/COMPLIANCE_GAP_AUDIT.md` line 83 — doc 37 "Not complete"
- `docs/cartoon-animation-program/CURRENT_STATE_AUDIT.md` lines 35–36 — complete-runtime rating on a 2026-07-13 page
- `docs/pose-library-expansion/README.md` lines 34–36 — Rust named as production path
- `docs/cartoon-animation-program/research/04-project-delivery.md` lines 49–50 — claims a no-wings rule at cited lines that now require wings
- `docs/character-director/PRODUCTION_VERIFICATION.md` line 11 — not production promotion
- `docs/character-director/CURRENT_STATE_AUDIT_2026-07-25.md` lines 18–19 — not a completion declaration
- `docs/companion/PRODUCTION_READINESS.md` lines 1–2 and 45–47 — not public distribution
- `docs/character-director/KINGFISHER_PAIRWISE_REVIEW_PROTOCOL_V1_2026-07-31.md` lines 5–8 and 32–34 — pairwise review; `runtime_admitted` false
- `git show --name-only HEAD` — Kingfisher assets and that protocol file only
- `02-inventory.md` — 16844 files, Python 318, Rust 71, coverage complete with declared exclusions

## Inferences

- The finished system should extend this Python service and its written gates rather than start a new product. The papers describe completion of the existing server, companion, and frame route. A user running the server on this commit would confirm it.
- Evidence MP4 files under `evidence/` are recordings around the work, and the frame path cited above is a cell websocket. This run did not prove that no code path plays those MP4s as the avatar. Grade for "runtime ignores evidence video": NOT_TESTED.
- Old test totals (31, 171, 517, 428) describe the commits named on those pages. They are not a result for `65b5988e`.

## What I did not read

Most numbered docs `01`–`29` and `31`–`36` in full, JoeVille character reviews, pose tickets, image and audio bodies, lockfiles, the omitted Kingfisher `generated` directory, the GitHub issue body, and the Prism repository. No test run, server, or browser pass.
