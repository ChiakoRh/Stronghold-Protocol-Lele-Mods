# New Operators Pack

Yuki Makoto, Narantuya, Angelina Yu and Sakiko Toyokawa, with their real skills and modules.

Individually selectable, off by default. Put it in `plugins/lele-operators/` of a host built from this repo's 0.4.2 adaptation and select it in the official room plugin panel.

Requires the Lele host adaptation API 1; not a vanilla drop-in plugin. Without it, the official checker refuses to enable it with `PLUGIN_PATCH_PATH`. The shared engine lives in the host adaptation layer and feature data locks with this plugin; never overwrite game source with plugin files.

## Source and credits

- https://github.com/remember-4/Stronghold-Protocol-Rem/tree/97887cac3abc474f4933ac620ecbd043974c6f3d

Thanks to @remember-4; this repo handles compatibility integration. Full pinned commits and port boundaries: see `notices/SOURCES.md` in the repository root.
