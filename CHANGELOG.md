# Changelog

## 1.1.0

Minecraft 26.4.x only. Use 1.0.0 for 26.2 – 26.3.x.

- Update to Minecraft 26.4, Fabric API 0.169.4+26.4 and Fabric Loader 0.20.1 (now the minimum).
- Port `/run` commands to 26.4's command argument and suggestion types. Without this, 26.4 refuses to load the server's commands.

## 1.0.0

First release. Minecraft 26.2 – 26.3.x, Fabric, server-side only.

- Run tracking: attempt counter, run timer, death log, splits with best times, boss kills, win/fail detection
- Per-player sidebar (vanilla clients): `/run sidebar` to hide or show it, `min`/`normal`/`max` presets, and toggles for deaths, dims, bosses, splits and stats. Server default set in the config
- Dimension times: when anyone first entered the Nether, the End and modded dimensions, with best times
- Optional custom advancement splits (none by default)
- Run time in the sidebar title; optional boss bar timer (off by default)
- Titles, sounds and an end-of-run summary
- `/run` commands: status, deaths, splits, history, stats, leaderboard, start, end, reset, reload
- World reset via restart (3 second countdown, `confirm` to skip the in-progress prompt), with a random, same or chosen seed; datapacks preserved; optional old-world archive
- Options: end on first death / all dead / never, shared death, spectator on death, auto-reset, exit code for crash-only restarts

Fixes made before the 1.0.0 jar was published:

- Preserve staged datapacks across failed reset retries and resume interrupted restoration.
- Keep datapacks in archived worlds and fail safely when a world move crosses filesystems.
- Record actual health lost after armor, enchantments and absorption, including lethal hits before the run ends.
