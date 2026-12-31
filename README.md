# Stronghold Protocol Lele-Mods — EN port

## More Factions in-game

Rhine Lab research/devices and Kazdel souls, with English operator and skill text (Operator Loadout screenshots from a modded match):

| Rhine Lab | Kazdel |
|---|---|
| ![Rhine Lab roster](docs/shots/more-factions-rhine-roster.png)<br>![Muyn, Rhine Lab](docs/shots/more-factions-rhine-detail.png) | ![Kazdel roster](docs/shots/more-factions-kazdel-roster.png)<br>![Logos, Kazdel](docs/shots/more-factions-kazdel-detail.png) |

English port of [llleeeqi/Stronghold-Protocol-Lele-Mods](https://github.com/llleeeqi/Stronghold-Protocol-Lele-Mods) for the English fork [YuriRestia/Stronghold-Protocol-EN-translation](https://github.com/YuriRestia/Stronghold-Protocol-EN-translation) at version **0.4.2-1** (baseline `bef2ec041ff0951428676cbd6f0f369b20e986b2`). Eight independent gameplay plugins plus a shared host adaptation, all **off by default**, selected per room in the upstream plugin panel. Port notes, deviations and verification: [docs/EN-PORT.md](docs/EN-PORT.md).

**This branch needs the host patch in `patches/modpack-code.patch`.** The 8 plugins cannot be installed on a vanilla host: a few flows (research panel, souls, collectible choice/revival, cross-field enemy transfer) have no complete upstream plugin API yet, so the shared host patch stays. Plugins fail loudly with `PLUGIN_PATCH_PATH` when the host adaptation is missing, rather than starting a broken game. See [docs/PLUGINS.md](docs/PLUGINS.md) (Chinese source docs) and [docs/EN-PORT.md](docs/EN-PORT.md).

In the lobby, choose **Season 2 · Part 2** (`act2autochess`) for gameplay plugins; other versions and unknown rooms keep vanilla rules.

## Install

Build the host from a clean EN fork checkout: apply `patches/modpack-code.patch` at the pinned revision in `upstream.lock.json`, seed `data/config.json`'s `economy.leleHost` (see `scripts/finalize-plugin-host.mjs`), then copy the `plugins/lele-*` folders into the host's `plugins/` directory. On an already-adapted host, single plugins can be installed with this repo's installer:

```bash
node scripts/install-plugins.mjs /abs/game lele-factions lele-relics   # adapted-host only
```

Prebuilt single-plugin zips and a full-set zip are attached to the [en-port-0.4.2-1 release](https://github.com/ChiakoRh/Stronghold-Protocol-Lele-Mods/releases/tag/en-port-0.4.2-1); install a single zip with `node tools/plugin.mjs install <zip>` on an adapted host. The eight folders together are the full set — unpack the full-set zip into `plugins/`; do not import it as a single plugin zip.

## The eight plugins

| Plugin | Effect | Source / author |
|---|---|---|
| Extra 4 Rounds | Normal 14→18 rounds, short solo 9→13; Boss in the final round, Hidden Boss on the original trigger (round 19) | This repo (on the upstream round system) |
| More Factions (Rhine Lab & Kazdel) | Rhine Lab research/devices, Kazdel souls and the 21-tile Many-Souls Cannon, class-change equipment; includes Muyn | [Rhine / YUYUYUYUYUYUYUTOUA](https://github.com/YUYUYUYUYUYUYUTOUA/Stronghold-Protocol-Rhine); Muyn via [SrC2O4](https://github.com/SrC2O4/Stronghold-Protocol) |
| Collectibles | 46 collectibles, pick 1 of 3 after battle; one revival, enemy-wave transfer, healing barriers and combined damage reduction | [dlc / UNDFFIO](https://github.com/UNDFFIO/Stronghold-Protocol-dlc) |
| New Operators Pack | Yuki Makoto, Narantuya, Angelina Yu, Sakiko Toyokawa, with real skills and modules | [Rem / remember-4](https://github.com/remember-4/Stronghold-Protocol-Rem) |
| Damage Statistics | Actual HP-removed ranking; summons count for their operator; current and previous round only, never written to records | [Stardust-minus](https://github.com/Stardust-minus/Stronghold-Protocol) |
| Lucky Start | Each seat starts with a different random tier-5 operator, drawn from the shared pool at normal cost | [RiZhiZhaoYi](https://github.com/RiZhiZhaoYi/Stronghold-Protocol) |
| Extra Operators Pack | Wang, Akira Chen, Kal'tsit, Wis'adel (Kazdel version wins when combined with More Factions) | [Lunac1a](https://github.com/Lunac1a/Stronghold-Protocol) |
| Targeted Draft | Promotion reward slot 1 weighted x2.6 toward your main Alliance; class-change items weighted the same from round 6 | [Strinova-xinghui](https://github.com/Strinova-xinghui/Stronghold-Protocol) |

Plugin folders: `plugins/lele-rounds`, `lele-factions`, `lele-relics`, `lele-operators`, `lele-damage`, `lele-lucky`, `lele-recruits`, `lele-targeted`. Each has its own README, manifest (bilingual name/description, English primary) and lock file; the operator and faction packs also carry an English `i18n/en.json` data overlay for their skill/trait texts. The room host stages selections in the waiting-room plugin panel and applies them once; every player downloads and validates the same content set, re-readies, and the set locks at match start and survives reconnects.

## Sources, licence, credits

Game base: [sganggs/Stronghold-Protocol](https://github.com/sganggs/Stronghold-Protocol), English fork by YuriRestia. Exact source repos, authors, full pinned commits and port boundaries: [notices/SOURCES.md](notices/SOURCES.md). Code is GPL-3.0-or-later; keep `LICENSE`, `NOTICE.md`, `THIRD-PARTY-NOTICES.md` and `notices/*`. Arknights characters, art, audio and official data belong to their respective rights holders; the code licence does not extend to assets.

This EN port (host-patch rebase onto the EN fork at 0.4.2-1, English translation of manifests, UI/server strings and operator data texts) is maintained in this fork. Original gameplay credit stays with the source authors above and with llleeeqi's integration work.
