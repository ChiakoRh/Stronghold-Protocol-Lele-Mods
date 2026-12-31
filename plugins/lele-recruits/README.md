# Extra Operators Pack

Wang, Akira Chen (Blazing Blade), Kal'tsit and Wis'adel; when combined with More Factions, the Kazdel Wis'adel is used.

Individually selectable, off by default. Put it in `plugins/lele-recruits/` of a host built from this repo's 0.4.2 adaptation and select it in the official room plugin panel.

Requires the Lele host adaptation API 1; not a vanilla drop-in plugin. Without it, the official checker refuses to enable it with `PLUGIN_PATCH_PATH`. The shared engine lives in the host adaptation layer and feature data locks with this plugin; never overwrite game source with plugin files.

## Source and credits

- https://github.com/Lunac1a/Stronghold-Protocol/tree/c8141334266fd1d5971ed996d62ac59addb92b5d

Thanks to @Lunac1a; this repo handles compatibility integration. Full pinned commits and port boundaries: see `notices/SOURCES.md` in the repository root.
