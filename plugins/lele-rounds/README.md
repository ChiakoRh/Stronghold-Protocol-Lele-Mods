# Extra 4 Rounds

Normal rounds 14→18, short solo 9→13. The normal Boss stays in the final round; the Hidden Boss keeps the original trigger and enters round 19 when met in normal mode.

Individually selectable, off by default. Put it in `plugins/lele-rounds/` of a host built from this repo's 0.4.2 adaptation and select it in the official room plugin panel.

Requires the Lele host adaptation API 1; not a vanilla drop-in plugin. Without it, the official checker refuses to enable it with `PLUGIN_PATCH_PATH`. The shared engine lives in the host adaptation layer and feature data locks with this plugin; never overwrite game source with plugin files.

## Source and credits

- https://github.com/llleeeqi/Stronghold-Protocol-Lele-Mods

Thanks to @llleeeqi; this repo handles compatibility integration. Full pinned commits and port boundaries: see `notices/SOURCES.md` in the repository root.
