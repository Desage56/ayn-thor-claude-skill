# Library & file maintenance

## Adding a game (the reliable recipe)

1. Put the file **directly** in `/sdcard/ROMs/<system>/` — never in a nested subfolder (Cocoon
   paths have Scan Subfolders off; Azahar scans one level deep). Un-nest extracted-zip layouts
   (`<system>/Game Name/Game.rom` → `<system>/Game.rom`).
   - From PC: `MSYS_NO_PATHCONV=1 "$ADB" push "C:/path/Game.rom" "/sdcard/ROMs/<system>/"`
     (~35–40 MB/s over USB; a 6.7GB .nsp ≈ 3 min).
   - Big multi-file batches: push the parent dir; `adb push <localdir> /sdcard/ROMs/<sys>`
     creates `<sys>` if absent but nests `<localdir>` inside if it exists — push files, or
     verify with `ls` after.
2. Expected formats: psx `.cue+.bin` (+`.m3u`), ps2 `.iso/.chd`, n3ds `.cci/.3ds` (decrypted),
   switch `.nsp/.xci`, everything RetroArch-based: whatever the core eats, usually zipped is fine.
3. **Rescan**: Cocoon → Start(108) → Cocoon Settings → Library & Data → Rescan Games → SCAN
   (platform filter defaults to all). Scan Complete dialog lists exactly what was added/removed —
   screenshot it as verification.
4. Optionally scrape art: Library & Data → Scrape (needs SteamGridDB key under Integrations for
   the good art; ScreenScraper is the fallback source).

## Multi-disc PS1 games (.m3u pattern)

Keep discs tidy in a subfolder, expose one entry via a playlist at the top level:

```
/sdcard/ROMs/psx/Xenogears/Xenogears (USA) (Disc 1).cue|.bin
/sdcard/ROMs/psx/Xenogears/Xenogears (USA) (Disc 2).cue|.bin
/sdcard/ROMs/psx/Xenogears.m3u        <- scanned entry
```

`.m3u` contents = one **relative** path per line to each `.cue`, in disc order:

```bash
"$ADB" shell "printf 'Xenogears/Xenogears (USA) (Disc 1).cue\nXenogears/Xenogears (USA) (Disc 2).cue\n' > '/sdcard/ROMs/psx/Xenogears.m3u'"
```

(Write it on-device via `adb shell printf` — pushing from Windows risks CRLF and MSYS path
rewriting.) DuckStation/SwanStation handle disc-swap from the playlist. With Scan Subfolders off,
Cocoon sees only the `.m3u` → exactly one tile per game.

## BIOS / keys (`/sdcard/ROMs/bios`)

Central drop-zone for user-dumped console files the emulators consume: PS1/PS2 BIOS, Switch
`prod.keys` + firmware zip, optional Dreamcast/DS BIOS. A copy of the PS1 BIOS also goes in
`/sdcard/RetroArch/system` for RetroArch cores. **Never fetch copyrighted BIOS/keys/firmware
from the internet on the user's behalf** — the user dumps them from hardware they own; this
skill only places and wires up the files.

## Storage & space

- `adb shell 'df -h /sdcard | tail -1'` → capacity (quote it! a bare `/sdcard` argument gets
  MSYS-mangled).
- Find hogs: `adb shell 'du -k -d1 /sdcard/ROMs | sort -rn | head'` (Android `sort` lacks `-h`;
  use `-k`+`sort -rn`).
- Empty `<system>/systeminfo.txt` placeholders from ES-DE-style trees are harmless; stray
  `.log`/`.txt` files at the ROMs root are sweepable.
- microSD is supported for media/ROMs, but keep PC-emulation (GameNative) content on internal.

## Backups (saves are the irreplaceable part)

Pull to a dated backup folder on the PC:

```bash
MSYS_NO_PATHCONV=1 "$ADB" pull /sdcard/ROMs/n3ds/sdmc  <dest>/azahar-sdmc     # 3DS saves
MSYS_NO_PATHCONV=1 "$ADB" pull /sdcard/ROMs/n3ds/nand  <dest>/azahar-nand
MSYS_NO_PATHCONV=1 "$ADB" pull /sdcard/RetroArch/saves <dest>/retroarch-saves # if present
```

DuckStation/NetherSX2/Eden keep saves in app-private or user-chosen dirs — locate before a risky
operation: `adb shell dumpsys package <pkg> | grep -i dataDir`, or check each app's settings UI
for its configured data folder. Do a save backup before: uninstall/reinstall (signature-change
installs), Azahar user-folder moves, or any factory reset. APKs themselves are re-downloadable —
never worth backing up.

## Sync with a PC staging copy

Keep a loose mirror of the device tree on the PC. After adding games device-side, drop a copy in
staging (or vice versa). Full re-push is idempotent-ish but slow and re-nests if the target
exists — prefer per-file pushes.

## Routine health check (run when asked to "check the Thor")

```bash
"$ADB" devices -l                                          # connected + authorized?
"$ADB" shell 'df -h /sdcard | tail -1'                     # free space (quote it! bare /sdcard gets MSYS-mangled)
"$ADB" shell 'find /sdcard/ROMs -maxdepth 2 -type f -newer /sdcard/ROMs/systems.txt' | grep -v systeminfo | head  # files added since initial setup (any old file works as the -newer anchor)
"$ADB" shell 'dumpsys battery | grep -E "level|temp"'      # battery %, temp (tenths of °C: 250 = 25.0°C)
```

Then: any pending emulator updates (see emulators.md update procedure), firmware via
Settings → System → Thor OTA, and a Cocoon Rescan if ROMs changed. Finish by updating this
skill's files if anything about the setup changed.
