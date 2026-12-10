# Context pack — jedisherpa/wizardjoeavatar @ 65b5988e

Budgeted excerpts. Quotes are under 400 characters. Inventory language rows are the helper's, not a rewrite.

## README purpose and runtime

"The production target is the ASCILINE Python service on port `8765`. It provides a fixed-tick animation runtime, adaptive square-cell streaming, keyboard and gamepad movement, ground and flight control, a complete pose picker, a random Repeat mode, speech mouth animation with captions, and a content-free Prism visual-advisory input. Rust experiments in this checkout are historical and are not production dependencies."

source: `README.md` lines 37–42

"Rainbow wings are required for the current reference avatar."

source: `README.md` line 24

## Root contract

"Build the complete procedural ASCILINE wizard avatar described by the numbered specifications in `docs/INDEX.md`."

"The result must be a carefully constructed, editable, server-authoritative procedural ASCII character—not a prerecorded video, flattened sprite, or moving PNG."

source: `CODEX_GOAL.md` lines 3 and 7–8

"Do not declare completion until `docs/37-completion-gate.md` is satisfied."

source: `AGENTS.md` lines 22–23

## Completion gate, item 2 and closing sentence

"The character retains the accepted rainbow wings and supports winged takeoff, flight, and landing."

"The final result must be a carefully constructed, editable, procedural ASCILINE wizard character living in a fixed white studio environment—not a moving image, prerecorded sprite animation, flattened character asset, or video playback trick."

source: `docs/37-completion-gate.md` lines 4 and 38

## Visual tests on wings

"stable rainbow wings on winged poses, with no detached cells or unapproved disappearance"

source: `docs/30-visual-tests.md` line 47

## Early status versus later status

"status: first procedural implementation pass, not completion-gate approval"

"remaining limitations: the full 38-document completion gate is not satisfied yet"

source: `evidence/wizard/FINAL_VERIFICATION.md` lines 3 and 16. Base commit named there is `59f17bb2e534e987242b5c7ae2b47f42f95c8792`, not HEAD.

"Current rating: **complete Python ASCILINE cartoon animation runtime and repeatable 89-pose character package**."

source: `docs/cartoon-animation-program/CURRENT_STATE_AUDIT.md` lines 35–36. The page dates itself 2026-07-13 and names other commits.

"**Strong partial acceptance; not production promotion.**"

source: `docs/character-director/PRODUCTION_VERIFICATION.md` line 11. Date 2026-07-18. Candidate SHA on that page is not HEAD.

"This is an implementation audit, not a production-completion declaration."

source: `docs/character-director/CURRENT_STATE_AUDIT_2026-07-25.md` lines 18–19. Audited base `7eb53f5c33ff6f7230fe68178735135013864735`.

## Production-path disagreement

"This program's production path is the Rust ASCILINE server."

source: `docs/pose-library-expansion/README.md` lines 34–36

## Wings-note disagreement

"The legacy visual tests and completion gate say there must be no wings (`docs/30-visual-tests.md:36-49`, `docs/37-completion-gate.md:3-8`)."

source: `docs/cartoon-animation-program/research/04-project-delivery.md` lines 49–50

The current text of those cited ranges requires wings. See the quotes from docs 30 and 37 above.

## Entrypoints observed in code

`tools/run_wizard_avatar_server.py` defaults `--port` to `8000` and `--host` to `127.0.0.1`, and says the character package "Defaults to Wizard Joe."

source: `tools/run_wizard_avatar_server.py` lines 28–39

`wizard_avatar/server.py` registers `@app.websocket("/ws/avatar/wizard")` and reads `codec` from the query string with default `"adaptive"`.

source: `wizard_avatar/server.py` lines 965–976

`class ProceduralWizardFrameSource` is declared in `wizard_avatar/frame_source.py` at line 261.

`wizard_avatar/definitions/wizard_joe_character_package.json` names character `wizard-joe-v1`, renderer `asciline_square_cells`, pose library `reference_avatar_pose_cells.json`.

## Newest commit boundary

Protocol: "Keep `user_approved` and `runtime_admitted` false."

source: `docs/character-director/KINGFISHER_PAIRWISE_REVIEW_PROTOCOL_V1_2026-07-31.md` lines 32–34

A search of `wizard_avatar/**/*.py` and `wizard_avatar/definitions/**/*.json` for `kingfisher` returned no matches.

## Manifests

`pyproject.toml` name `wizardjoeavatar`, version `0.1.0`, description "Procedural ASCILINE WizardJoe avatar renderer and demo server", dependencies fastapi, uvicorn, pillow.

`DOCUMENT_MANIFEST.json` lists docs `00` through `37` and sets `complete_prompt` to `CODEX_GOAL.md`.

## Inventory card (helper)

Coverage `complete_with_declared_exclusions`. Fingerprint `eb1af2a16ba772275b8f059bdd071883dc8735cb9f76d978995fd82ee8bd4d26`. Files included 16844. Omissions 8. Errors 0. Python 318 files / 112412 lines. Rust 71 / 23993. JavaScript 19. TypeScript 6.

source: `02-inventory.md`
