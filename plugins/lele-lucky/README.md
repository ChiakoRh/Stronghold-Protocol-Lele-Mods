# Lucky Start

Each seat starts with a different random tier-5 operator, still drawn from the shared pool.

Individually selectable, off by default. Put it in `plugins/lele-lucky/` of a host built from this repo's 0.4.2 adaptation and select it in the official room plugin panel.

Requires the Lele host adaptation API 1; not a vanilla drop-in plugin. Without it, the official checker refuses to enable it with `PLUGIN_PATCH_PATH`. The shared engine lives in the host adaptation layer and feature data locks with this plugin; never overwrite game source with plugin files.

## Source and credits

- https://github.com/RiZhiZhaoYi/Stronghold-Protocol/tree/941e6ef25c6b50a7a1b8e3a3fd73798b39d79c21

Thanks to @RiZhiZhaoYi; this repo handles compatibility integration. Full pinned commits and port boundaries: see `notices/SOURCES.md` in the repository root.
