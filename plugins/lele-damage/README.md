# Damage Statistics

Real HP-removed damage ranking; summons count for their operator; keeps only the current and previous round.

Individually selectable, off by default. Put it in `plugins/lele-damage/` of a host built from this repo's 0.4.2 adaptation and select it in the official room plugin panel.

Requires the Lele host adaptation API 1; not a vanilla drop-in plugin. Without it, the official checker refuses to enable it with `PLUGIN_PATCH_PATH`. The shared engine lives in the host adaptation layer and feature data locks with this plugin; never overwrite game source with plugin files.

## Source and credits

- https://github.com/Stardust-minus/Stronghold-Protocol/tree/9bb6b2d833978c0aa9ef1713ef188d6c1588169f

Thanks to @Stardust-minus; this repo handles compatibility integration. Full pinned commits and port boundaries: see `notices/SOURCES.md` in the repository root.
