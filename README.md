<p align="center"><img src="BindForge-banner.png"></p>


# BindForge

**Find unused keys. Bind smarter. Keep your setup safe.**

A free, open-source keybinding manager for World of Warcraft: Forever by Hearthline Tools.

[Download on CurseForge](https://www.curseforge.com/wow/addons/bindforge) · [Report a bug](https://github.com/HearthlineTools/BindForge/issues)

![Actual in-game visual keyboard, v0.9.2-beta](docs/visual-keyboard.png)

## Features

- Visual keyboard with all eight Shift/Ctrl/Alt layers.
- Searchable bindings, physical key capture and conflict previews.
- Access to Blizzard's native Quick Keybind Mode.
- Named snapshots, comparisons, confirmed restoration and session-only undo.
- Portable profile import and export; imports do not change live keys.
- Draggable minimap shortcut, scalable window and in-game guide.

## Installation

Install BindForge from CurseForge (select the Forever game installation), or extract the installation release ZIP into `_forever_/Interface/AddOns/`. Enable the addon and type `/bindforge` or `/bforge`. Save a baseline and export a private profile before editing or restoring bindings. See the [full usage guide](BindForge/README.md) and [migration guide](BindForge/MIGRATION.md) if upgrading from BindLedger.

## Compatibility and safety

Current public version: **0.9.2-beta**, targeting Forever 1.60.1 / interface 16001. Earlier versions received extensive live testing; independent beta testing is still needed. The full guide contains historical development notes. Normal bindings only: no action-bar contents, macro bodies or contextual overrides. Full restore can remove live bindings absent from the selected snapshot. Account-wide edits affect the shared binding set. Undo is conditional and session-only; recovery after a failed write is not guaranteed. Controller, numpad visualization, international keyboard layouts and comprehensive account-wide restoration remain unverified or incomplete.

## Source and feedback

Addon source is in [`BindForge/`](BindForge/); offline tests and QA records are in [`tests/`](tests/). Please include addon version (`/bindforge version`), steps to reproduce, and any Lua errors in a bug report. Remove personal information from screenshots and exports. AI-assisted development with human in-game testing.

MIT licensed. Independent community project, not affiliated with or endorsed by Blizzard Entertainment.
