---
name: thor-handheld
description: >-
  Operate an AYN Thor Android handheld over ADB from a PC — install/update emulators
  and the Cocoon frontend, add/transfer ROMs and BIOS files, fix "game not showing up" problems,
  drive the on-device UI remotely, and maintain the device (firmware, storage, backups, artwork).
  Use this skill whenever the user mentions the Thor, the handheld, Cocoon, adding or updating a
  game/ROM/emulator on the device, transferring files to it, or anything not appearing in its
  game library — even if they don't say "ADB" or name the skill.
---

# AYN Thor operation

## The device

**AYN Thor** — dual-screen Android 13 handheld, Snapdragon 8 Gen 2 ("kalama") on Base/Pro/Max
models, OLED main display. Main display: portrait 1080x1920 physical, UI renders landscape
(screenshots come out 1920x1080). This skill assumes the Thor is a retro emulation rig run by
the **Cocoon** frontend with per-platform emulators (see `references/emulators.md`).

The dual screen is a first-class feature: the chin button opens the **AYN Menu** (route content to
top/bottom/both screens, per-screen brightness/volume). Long-press an app icon → "Screen Launch"
picks which screen an app opens on. 3DS/DS emulation benefits from dual-screen forks.

## Connecting from the PC

If adb was installed with `winget install Google.PlatformTools`, it lives at (PATH may not
include it — use the full path):

```
%LOCALAPPDATA%\Microsoft\WinGet\Packages\Google.PlatformTools_Microsoft.Winget.Source_8wekyb3d8bbwe\platform-tools\adb.exe
```

- Verify with `adb devices -l` → expect a `device` entry with `product:kalama model:AYN_Thor`.
- **"unauthorized" happens transiently** after reconnects/idle. Re-run `adb devices` first — it
  usually self-heals in seconds. If it persists: unplug/replug and check the Allow dialog on-device.
- If nothing is listed at all: USB debugging may be off (Settings → System → Developer options,
  enabled by tapping Build number 7x under About device) or the device is in MTP-only mode
  (shows as an "AYN Thor" portable device in Windows Explorer).
- **Use a POSIX shell (Git Bash), not PowerShell, for adb work.** PowerShell mangles nested
  quotes in `adb shell` commands and corrupts binary output. In Git Bash, prefix
  `adb push`/`pull` with `MSYS_NO_PATHCONV=1` when the device path starts with `/sdcard`
  (else MSYS rewrites it to `C:/Program Files/Git/sdcard/...`). `adb shell '...'`
  single-quoted strings pass through fine.
- Screenshots: `adb exec-out screencap -p > shot.png` (binary-safe in Git Bash), then view the PNG.

## Storage layout (don't rearrange without updating app configs)

| Path | What |
|---|---|
| `/sdcard/ROMs/<system>` | ROM library, ES-DE-style folder names (`psx`, `ps2`, `n3ds`, `switch`, `snes`, ...) |
| `/sdcard/ROMs/bios` | User-dumped BIOS/keys the emulators consume (PS1/PS2 BIOS, Switch `prod.keys` + firmware zip, ...) |
| `/sdcard/ROMs/n3ds` | ALSO Azahar's user-data dir (`nand/`, `sdmc/`, `config/`, saves) — do not delete those subfolders |
| `/sdcard/RetroArch/system` | RetroArch BIOS dir |

Keep a staging copy of the library on the PC and note its path here when customizing this skill.

## The golden rule of remote UI work

Cocoon and the emulators are **controller-first** apps. Drive them with `input keyevent` /
`input tap` / `input swipe`, and **screenshot after every action to verify what actually
happened before acting again** — taps mis-land, layouts shift when dropdowns close, and
destructive buttons (e.g. Cocoon's "Delete Platform") sit adjacent to safe ones. A blind tap
deleted a platform once; the screenshot-verify loop is what catches that in one step instead
of ten. Full keyevent map, Cocoon navigation, and known UI traps: **`references/ui-automation.md`**.

## Task routing

| Task | Go to |
|---|---|
| Add / remove / organize games, multi-disc (.m3u), BIOS, artwork scraping, rescans | `references/library-maintenance.md` |
| Install or **update** an emulator/frontend APK; per-emulator config & packages | `references/emulators.md` |
| Drive the on-device UI (Cocoon settings, SAF folder pickers, emulator wizards) | `references/ui-automation.md` |
| Device firmware | Settings → System → **Thor OTA** (download icon, then restart) |
| Fan / performance / triggers / remapping | Settings → **Thor Settings** (perf modes Standard/Medium/High; fan Quiet/Smart/Sports with custom curves) |

## The #1 recurring failure: "my game isn't showing up"

Work this checklist top-down; every real incident so far has been one of these:

1. **File buried one level too deep.** Cocoon platform paths (with Scan Subfolders off) and
   Azahar only see files directly in the configured folder. Extracted-zip nesting like
   `n3ds/Game Name/Game Name.cci` is invisible — `mv` the file up. (Beware: PC-side
   `Get-ChildItem -Recurse -File | Select Name` hides nesting; list directories explicitly.)
2. **Cocoon platform has no ROMs Path, or a stale one.** Classic case: paths pointing at a
   folder that was later moved/renamed/flattened. Check Cocoon Settings → Library & Data →
   Platforms → the platform → ROMs Paths. Fix, then Library & Data → **Rescan Games**.
3. **Emulator lost its SAF folder grant** (happens after app updates — Azahar shows
   "lost write permissions" on launch). Re-pick the folder in the app's own settings.
4. **Rescan never ran.** Cocoon does not watch the filesystem; after any ROM change, run
   Rescan Games (or its per-platform scan).

## Session hygiene

- The OLED anti-burn-in screensaver ("fuzzy white noise band", text "tap to exit") interrupts
  idle sessions — `input tap 960 540` dismisses it. Screenshots can also catch garbage
  transition frames; wait 1–2s and re-capture before concluding anything.
- After finishing device work, update this skill's reference files if the setup changed
  (new emulator, new platform mapping, layout change), so it stays accurate.
