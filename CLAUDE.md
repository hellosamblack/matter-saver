# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Matter Saver is a Home Assistant custom integration (HACS-installable) that monitors and repairs Matter/Thread devices, shipping its own bundled Lovelace cards. There is **no build step and no local test suite** — the code that lives in the repo is exactly what runs in Home Assistant.

`AGENTS.md` holds the agent-facing conventions (async patterns, translation coverage, "where to look first"); read it too. This file focuses on the cross-file architecture that isn't obvious from any single file.

## Commands

- **Release** (bump manifest version, prompt for notes, commit, tag, push, publish GitHub release):
  - VS Code task **"Matter Saver: Release next version"**, or `python3 scripts/release_next_version.py`
  - Flags: `--bump patch|minor|major|custom [--version X.Y.Z]`, `--notes`, `--dry-run`, `--allow-dirty`. Requires a clean worktree and authenticated `git` + `gh`.
  - Versions may be 2–4 dotted parts. `manifest.json` currently carries a 4-part version (`0.2.3.1`); a bump preserves the component count and zeroes lower parts (patch → `0.2.4.0`, minor → `0.3.0.0`).
- **Validation** — there is no local runner. CI (`.github/workflows/`) runs **Hassfest** (`home-assistant/actions/hassfest`) and **HACS validation** (`hacs/action`, category `integration`) on every push/PR. Optimize metadata/structure changes to pass these.

## Architecture: the data pipeline

Everything flows through one `DataUpdateCoordinator` per config entry. The pipeline is the thing to understand:

```
Matter Server (WebSocket ws://…:5580/ws)
  → MatterSaverCoordinator._fetch_matter_nodes()      # __init__.py — raw WS get_nodes / get_thread_border_routers
  → _parse_nodes()                                    # raw Matter attributes → rich node dicts + Thread topology
  → _async_update_data()                              # status-change logging, offline history, offline-window stats
  → coordinator.data = {nodes, total, online, offline, activity_log, border_routers}
  → sensor.py _encode_device()                        # rich dict → COMPACT single-letter-keyed dict (state attrs)
  → www/*.js cards                                    # decode compact payload and render
```

**Key invariant — the compact payload contract.** `sensor.py` shrinks each node into single-letter keys (`i`, `n`, `av`, `r`, `rt`, `sr`…) to keep HA state attributes small. The JS cards decode those exact keys. If you change a device field, update **both** the encoder (`_encode_device` / `_encode_route_path` in `sensor.py`) and the JS decoders (`www/matter-saver-device-data.js`, `www/matter-saver-card-utils.js`) so keys and defaults stay aligned. `.github/skills/payload-sync-review/SKILL.md` exists for exactly this check.

**Matter attribute access.** Raw node attributes are keyed `"endpoint/cluster/attribute"` (e.g. `"0/40/1"`). Read them via `_get_matter_attr(attributes, cluster_id, attr_id, default)`, which scans all endpoints. Clusters in use: **40** BasicInformation (names, serial, sw version), **47** PowerSource (battery, reported 0–200 = 2× percent), **53** ThreadNetworkDiagnostics (role, neighbor/route tables, error counters, ext address).

**Thread topology reconstruction** (`_parse_nodes` + `_extend_route_to_leader`) is the most intricate part: it resolves each node's RLOC base and child→parent links, then walks router hops toward the Leader to build a `route_path` (device → parent → …routers… → Leader → Home Assistant) with per-hop signal. Last-known parents persist in `_recent_parents` so a temporarily-offline child still shows its link. Read the code before touching it.

**Light vs full parse.** The *first* refresh calls `_parse_nodes_light()` (no device-registry lookups) for fast startup; every refresh after uses the full `_parse_nodes()` with `_build_node_device_map()`, which joins Matter node IDs to the HA device/entity/area/floor registries for friendly names, areas, and firmware-update status.

**Persistence & history.** The coordinator keeps an `activity_log`, `_last_seen`, `offline_history` (per-node offline periods), `_recent_parents`, and the `auto_recovery` flag in an HA `Store` (`matter_saver_data`). Offline periods left open across an HA restart are closed at the last observed point (`_stale_offline_period_end`) so restart gaps aren't counted as downtime. `_offline_window_stats` computes 24h/7d/30d counts and minutes.

**Auto-recovery** (`_auto_recovery_loop`) periodically pings then re-interviews offline nodes. *Note:* `start_auto_recovery()` exists but is **not currently wired into startup** (see README roadmap) — the flag and loop are present but not launched by `async_setup_entry`.

## Services

Registered in `async_setup_entry` (`__init__.py`) and mirrored in `services.yaml` — keep the two in sync. All take `node_id: int`. `ping_node`, `interview_node`, `reset_counters` (sends Thread cluster-53 `resetCounts`, with a `ResetCounts` casing fallback via `_run_action`'s `fallback_args`). Actions log start/success/failure to the activity log and raise `HomeAssistantError` on failure.

## Sensors

Four `CoordinatorEntity` sensors (`sensor.py`), all under one device: **Devices** (count; `devices` + `border_routers` in attributes — the main card's data source), **Online**, **Offline** (offline `device_names` for automations), **Activity Log**. High-cardinality attributes are excluded from recorder history via `_unrecorded_attributes`.

## Frontend cards

Plain bundled JS in `www/`, served at `/api/matter_saver/<file>` and preloaded via `add_extra_js_url` in `_async_register_lovelace_resources`. **Load order matters**: shared globals (`window.MatterSaverCardUtils`, `window.MatterSaverDeviceData`) must load before the cards that consume them. When adding/removing/renaming a JS asset, update the `LOVELACE_CARD_FILENAMES` tuple in `__init__.py` (its order = load order). Cards: `matter-saver-card` (main), `-log-card`, `-topology-card`, `-mesh-card`, plus `-card-editor`/`-card-utils`/`-device-data` helpers. See `.github/instructions/frontend-assets.instructions.md`.

## Localization note

The codebase mixes English and German user-facing text (`idee.md` is German; some log/action strings are German). Per AGENTS.md, don't "correct" language unless the task is specifically about wording consistency. Log messages carry a `message_key` for client-side (JS) localization; Python provides English fallbacks (`ERROR_COMMENT_LABELS_EN`, `ACTION_LABELS_EN`).
