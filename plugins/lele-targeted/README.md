# Targeted Draft

Promotion rewards: first slot weighted x2.6 toward your main Alliance, the other two random; class-change items weighted the same way from round 6.

Individually selectable, off by default. Put it in `plugins/lele-targeted/` of a host built from this repo's 0.4.2 adaptation and select it in the official room plugin panel.

Requires the Lele host adaptation API 1; not a vanilla drop-in plugin. Without it, the official checker refuses to enable it with `PLUGIN_PATCH_PATH`. The shared engine lives in the host adaptation layer and feature data locks with this plugin; never overwrite game source with plugin files.

## Source and credits

- https://github.com/Strinova-xinghui/Stronghold-Protocol/tree/e9bc8c578e1beef7bc7e3deaa226f73f10dd66ba

Thanks to @Strinova-xinghui; this repo handles compatibility integration. Full pinned commits and port boundaries: see `notices/SOURCES.md` in the repository root.
