# Collectibles

46 collectibles, pick 1 of 3 after battle, one revival, enemy-wave transfer and more; the Pear Phone is not included.

Individually selectable, off by default. Put it in `plugins/lele-relics/` of a host built from this repo's 0.4.2 adaptation and select it in the official room plugin panel.

Requires the Lele host adaptation API 1; not a vanilla drop-in plugin. Without it, the official checker refuses to enable it with `PLUGIN_PATCH_PATH`. The shared engine lives in the host adaptation layer and feature data locks with this plugin; never overwrite game source with plugin files.

## Source and credits

- https://github.com/UNDFFIO/Stronghold-Protocol-dlc/tree/7edfb9662f26a7b8e829f378a069a847b341a583
- UI reference: https://github.com/UNDFFIO/Stronghold-Protocol-dlc/tree/5429757aa53d544cfffbfccd29cb92243401cd5a (3-column icon preview, more entry, text scaling)

Thanks to @UNDFFIO; this repo handles compatibility integration. Full pinned commits and port boundaries: see `notices/SOURCES.md` in the repository root.
