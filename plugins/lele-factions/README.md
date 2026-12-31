# More Factions (Rhine Lab & Kazdel)

Rhine Lab research and devices, Kazdel souls and the 21-tile cannon, class-change equipment; includes Muyn's second skill.

Individually selectable, off by default. Put it in `plugins/lele-factions/` of a host built from this repo's 0.4.2 adaptation and select it in the official room plugin panel.

Requires the Lele host adaptation API 1; not a vanilla drop-in plugin. Without it, the official checker refuses to enable it with `PLUGIN_PATCH_PATH`. The shared engine lives in the host adaptation layer and feature data locks with this plugin; never overwrite game source with plugin files.

## Source and credits

- https://github.com/YUYUYUYUYUYUYUTOUA/Stronghold-Protocol-Rhine/tree/19f8f2d853144c94cd71554c0989d7550ad9de65
- https://github.com/SrC2O4/Stronghold-Protocol/tree/c76a81fb5cd8ca5bb360ff10f834cc9a166b0c88

Thanks to @YUYUYUYUYUYUYUTOUA and @SrC2O4; this repo handles compatibility integration. Full pinned commits and port boundaries: see `notices/SOURCES.md` in the repository root.
