# EN port notes (0.4.2-1)

This branch ports the Lele host patch and its eight plugins from upstream 0.4.2 to the English fork [YuriRestia/Stronghold-Protocol-EN-translation](https://github.com/YuriRestia/Stronghold-Protocol-EN-translation), version `0.4.2-1`, and translates all player-facing text to English.

## Baseline and patch

- Host baseline: EN fork commit `bef2ec041ff0951428676cbd6f0f369b20e986b2` (upstream 0.4.2 merge + staging merge + M1 merge-defect fixes + post-merge CSS/lobby fixes).
- `patches/modpack-code.patch` is regenerated against that baseline (host code only; plugin folders live in `plugins/lele-*` as upstream), including the EN fork's `dff583094` loadout/briefing/bond display fixes (modpack source `3f5c6606ad1677955f8b479408e6f70206669ae2`). Apply it on a clean checkout of the pinned revision, seed `economy.leleHost` in `data/config.json` (see `scripts/finalize-plugin-host.mjs`), then copy the plugin folders into `plugins/`.
- The host API contract is unchanged: `LELE_HOST_API = 1`, `economy.leleHost.packages.<feature>` payloads merged by `applyLelePackages` in `shared/lelePlugins.js`, feature flags propagated by `leleFlags`.

## What was ported, feature by feature

1. `lele-rounds` pilot: minimal host plumbing (`shared/lelePlugins.js`, one call in `contentSet.js`, `leleHost` seed). Rounds are data-driven (`doubleRounds` needs no sim branch).
2. `lele-damage`, `lele-lucky`, `lele-targeted`, `lele-relics`: damage board engine/UI + sampling, lucky opening grant, targeted reward/item bias (`pool` bondBoost, `customRules`), relics engine + containers + UI.
3. `lele-operators`, `lele-recruits`: custom kits, `modProfiles` dataProfile, `operatorFixesEnabled` flags, custom actions, token-variant validation fallback.
4. `lele-factions`: Rhine Lab research/devices, Kazdel souls/cannon, Muyn; `PlayerResearch` container, `fields.js` layer-allowance rework merged with the fork's Mod Z allowance, `contentSet` host-effect registration restored.

Conflict policy throughout: fork behavior wins where the EN fork diverged (SPA-CC risk LP, lobby rules in battle flags, squad/ending views, Steam Knight presentation), Lele additions are merged on top.

## Translation

- Manifests: bilingual `name`/`description` objects (`zh` kept as fallback, `en` added).
- UI and server strings: `t()`/`msg()` msgids with English entries in the fork's `public/i18n/en.json` (damage board, relic panel, Kazdel/Rhine HUDs, mod info modal, detail panel, placement refusals, relic definitions in `shared/relics.js`, device texts in `shared/rhineRange.js`/`rhineResearch.js`).
- Data texts: per-plugin `i18n/en.json` overlays in the data/i18n format for `lele-operators` (252 leaves), `lele-recruits` (312) and `lele-factions` (1138). Chinese stays as source text in plugin data; composition merges the overlay. `descRaw` leaves are translated as plain English text (rich-text highlight tags are not reproduced).

## Known deviations and limits

- Boss-round flow keeps the fork's `later(DELAYS.SETTLE)` instead of Lele's `_waitRelicChoices` gate after boss battles (relic choices still gate normal settles).
- Damage statistics populate in server-combat mode; in client-combat the server sampler intentionally skips (`_sampleDamage` early return), so the panel shows its empty state.
- The six-player supply-beacon UI hint text exists, but the beacon granting logic from the upstream Lele patch was not ported (six-seat rules stay out of scope, as upstream).
- Gameplay plugins support Season 2 Part 2 (`act2autochess`) only, matching upstream.

## Verification performed

- `node tools/plugin.mjs check --strict` for all 8 plugins: 0 problems, 0 warnings.
- `test/i18n.test.js`: 11/11 pass. `test/plugins/contentSet.test.js`: 12/12 pass.
- All 8 plugins compose individually and together with no problems; composed set i18n contains the plugin overlays.
- Real-browser E2E against a local server: EN title screen (8 plugins installed) → lobby (Allow mods, Season 2 Part 2) → solo room → plugin panel enables rounds/damage/lucky/relics → content check passed, English 18-round briefing → match start with English Lucky Start toast → rounds 1-2 battles → page reload reconnected into round 3 with MOD content retained.
- Fork e2e harness (`test/e2e/coop-solo`, real Chrome): fails identically on the clean `d60bd126e` baseline in this test environment (asset junction mismatch), so the failure is environmental, not port-caused.
