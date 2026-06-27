# Repository Instructions

These instructions apply to the Player Quality repository. Global agent
behavior, source-control safety, generic secret handling, and baseline
validation discipline come from the global Codex AGENTS file.

## Project Context

- Player Quality is a Factorio 2.0 mod named `player_quality`.
- The current version is `0.1.5` and requires `base`, `quality`, and
  `space-age` >= 2.0.0.
- The mod lets players install personal assembler equipment into modular armor.
  Each equipped assembler opens a linked vanilla assembler GUI so Factorio owns
  recipe quality, ingredient quality, module slots, and crafting behavior.
- The current prototype is centered on hidden linked assembling machines on a
  private surface, inventory ingredient/output transfer, and armor-grid energy
  gating.
- Debug tools are available through `Ctrl + Shift + Q`, the shortcut button,
  `/player-quality`, and `/player-quality-test-setup`.

## Repository Layout

- `info.json`: Factorio mod metadata, version, title, dependencies, and portal
  description.
- `data.lua`: personal assembler equipment, hidden linked assembler entities,
  matching items/recipes, shortcut, and keybind prototypes.
- `settings.lua`: runtime-global personal assembler energy multiplier setting.
- `control.lua`: runtime events, bottom-right assembler panel, debug GUI,
  equipment scanning, hidden assembler lifecycle, inventory transfer, energy
  consumption, and output insertion.
- `locale/en/player-quality.cfg`: all English player-facing names,
  descriptions, GUI text, and command help.
- `changelog.txt`: Factorio-facing release notes.
- `scripts/`: check, package, local install, GitHub release, and Factorio Mod
  Portal publish helpers.
- `docs/`: planning, design, architecture, development checklist, and playtest
  docs adapted from reusable templates.
- `README.md`: current state, development commands, release/download paths, and
  document map.

## Local Rules

- Prefix custom prototypes, settings, commands, remote interfaces, and runtime
  names with the `player-quality` / `player_quality` namespace.
- Prefer custom equipment, hidden assemblers, and custom UI over broad patches
  to vanilla player crafting behavior.
- Avoid modifying vanilla quality modules, armor grids, or assembler behavior
  unless testing proves it is required and the compatibility risk is documented.
- Keep migrations explicit once released saves can contain mod-owned state.
- Treat multiplayer and headless behavior as requirements when touching runtime
  state, global tables, GUI events, inventory transfer, energy drain, or
  assembler lifecycle code.
- Keep scans coarse. The current prototype scans equipped assemblers and active
  assembler inventories every 30 ticks for connected players.
- Do not commit generated release zips, generated release notes, portal
  description output, local `.env`, local Factorio logs, or private API keys.

## Factorio Runtime Notes

- The equipment prototypes are currently 4x4 `battery-equipment` so they fit
  standard armor grids and can spend charge while crafting.
- Recipes consume assemblers, matching vanilla quality modules, batteries, and
  tier-appropriate circuit/structural ingredients.
- Recipes are unlocked from matching vanilla quality module technologies when
  those technologies exist; runtime sync disables stale unlocks in old saves
  before research.
- Hidden assembler entities copy vanilla assembling-machine prototypes with
  void energy, no collision mask, no mining, and script-controlled `active`
  state.
- Runtime inventory transfer inserts only item ingredients accepted by the
  assembler input inventory, preserving vanilla quality filters.
- Fluid recipes are not supported by the inventory-feeding layer yet.
- Vanilla assembler behavior should continue to own quality selection, module
  effects, and output quality gates.

## Documentation

- `docs/README.md` explains which reusable template ideas were adapted and
  which Hologirl/ST2-specific content must not be imported.
- `docs/PROJECT_BRIEF.md`, `docs/REQUIREMENTS.md`, and
  `docs/PROJECT_SPEC.md` own product intent, user-visible behavior, and the
  concrete milestone target.
- `docs/TECHNICAL_DIRECTION.md` owns Factorio API/version assumptions,
  validation path, package/release approach, and technical risks.
- `docs/ARCHITECTURE.md` owns runtime responsibilities, state ownership,
  prototype model, event model, and compatibility practices.
- `docs/DESIGN.md` owns gameplay, balance, UX, terminology, art, and
  compatibility direction.
- `docs/DEVELOPMENT_STEPS.md` owns the active checklist and validation
  milestones.
- `docs/PLAYTEST.md` owns release download, install, instant setup, and
  report-back workflow.
- Update the owning doc when changing mod behavior, prototypes, settings,
  release process, compatibility claims, validation paths, or player-facing UX.

## Verification

Run lightweight repository checks:

```sh
scripts/check.sh
```

That validates `info.json` and runs `luac -p data.lua settings.lua control.lua`
when `luac` is available.

Build a local release zip:

```sh
scripts/package.sh
```

Install the packaged zip into the default Linux Factorio mods folder:

```sh
scripts/install-local.sh
```

For real gameplay validation, follow `docs/PLAYTEST.md`. The fast manual test
starts from a new save with `quality`, `space-age`, and `player_quality`
enabled, then uses:

```lua
/player-quality-test-setup
```

Confirm the bottom-right `Personal assemblers` panel appears, `Open` shows the
vanilla assembler GUI, quality/module controls behave through vanilla UI,
ingredients and outputs transfer correctly, energy gating works, and research
gates are respected.

## Release And Publishing

- `scripts/package.sh` writes `dist/player_quality_<version>.zip`.
- `scripts/release.sh` creates or updates the GitHub release for the current
  `info.json` version.
- `scripts/publish-portal.sh` uploads or updates the Factorio Mod Portal
  release.
- Factorio Mod Portal publishing requires an API key with `ModPortal: Publish
  Mods`, `ModPortal: Upload Mods`, and `ModPortal: Edit Mods`.
- Keep `FACTORIO_MOD_PORTAL_API_KEY` or `FACTORIO_API_KEY` only in ignored
  local environment or secret storage. Never paste or print the key.
- Release PRs must keep `info.json`, `changelog.txt`, README download paths,
  playtest docs, and release notes coherent.

## Known Caveats

- V0.1.5 has headless smoke validation on Factorio 2.0.76 for loading,
  `control.lua` compilation, save creation, benchmark load, and runtime smoke.
- The real linked assembler GUI still needs real-client playtesting.
- Personal assembler automatic transfer currently focuses on item ingredients
  and item outputs; fluid recipes need later design.
