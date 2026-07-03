# Driving the Thor's UI over ADB

All commands assume `ADB` is set to the full adb.exe path from SKILL.md. Screen coordinate space
is the **landscape screenshot**: 1920 wide x 1080 tall.

## Core loop

```bash
"$ADB" shell input keyevent <code>      # or: input tap X Y | input swipe x1 y1 x2 y2 <ms>
sleep 1-2
"$ADB" exec-out screencap -p > shot.png  # then view shot.png and LOOK before the next action
```

Do not chain more than ~2 UI actions without a screenshot. Reasons observed in practice:
- Taps land on the wrong element after a dropdown closes and the layout reflows
  (this is how "Delete Platform" got hit instead of "Add New ROMs Folder" once).
- Scroll swipes overshoot alphabetical lists; you often need one corrective swipe back.
- Screenshots occasionally capture a mid-animation garbage frame (noise bands) — retake.
- The OLED anti-burn-in screensaver takes over idle screens ("pixel refresh in progress,
  tap to exit") — `input tap 960 540`, wait 2s, re-screenshot.

## Keyevent map (what the apps actually respond to)

| Key | Code | Effect in Cocoon |
|---|---|---|
| D-pad up/down/left/right | 19 / 20 / 21 / 22 | Move the red focus ring |
| **BUTTON_A** | **96** | **Activate focused item** (DPAD_CENTER 23 does NOT work) |
| BUTTON_B | 97 | Back/cancel |
| **BUTTON_Y** | **98** | Contextual action shown in blue `Y` pills (e.g. add platform) |
| **BUTTON_START** | **108** | Global menu: Apps / New / Search / Edit Grid / **Cocoon Settings** |
| KEYCODE_BACK | 4 | Android back |

Touch also works everywhere; use taps for list items whose coordinates you can see, and
D-pad+A when precision matters (dialog buttons after reflow). The red glow ring shows current
focus — confirm it's on the intended item in a screenshot **before** sending 96.

## Cocoon map (package `rip.moth.cocoonshell`)

- Launch: `"$ADB" shell monkey -p rip.moth.cocoonshell -c android.intent.category.LAUNCHER 1`
- Home grid = folders/games. Long-press or ≡ on an item → context menu (Open / Edit).
- **Start (108) → "Cocoon Settings"** → sidebar: Appearance / **Library & Data** / Integrations /
  System & Advance / About.
- **Library & Data** (the important one): Default Sort, Show Hidden Games, **Rescan Games**,
  Clear Downloaded Media, **Scrape** (metadata+art), Export Metadata (ES-DE gamelist.xml),
  ES-DE Integration, Smart Subfolders toggle, Jingles, then the **Platforms** list.
- **Platforms**: each entry = Default Emulator (dropdown of installed compatible emulators) +
  **ROMs Paths** (one or more SAF folder grants, each with its own "Scan Subfolders" toggle) +
  Delete Platform. The blue `Y +` pill on the Platforms header opens **Add Platforms** — an
  alphabetical multi-select (platforms listed as "Nintendo 3DS", "Sony PlayStation", etc., with
  "N players available" = installed emulators Cocoon recognizes); check entries, confirm with
  the ✓ button top-right.
- **Danger zone**: inside a platform dialog the vertical order is Default Emulator →
  ROMs Paths → Add New ROMs Folder → **Delete Platform**. If a tap lands one row low after a
  reflow you delete the platform (toast: "Platform removed"). Recovery is cheap — re-add via
  `Y +` and reattach the folder — but verify focus first and prefer D-pad+A here.
- Confirm/save a platform dialog with the ✓ pill top-right (toast "Changes saved").
- Cocoon **only scans configured ROMs Paths, only on Rescan**, and with Scan Subfolders off it
  reads exactly one level deep.

## Android SAF folder picker (appears for every "add folder" / grant)

The system DocumentsUI opens (portrait-style list, breadcrumb at top, "USE THIS FOLDER" pill at
bottom):

1. Breadcrumb shows `AYN Thor > ROMs > <dir>`. Tap a breadcrumb segment to go up; if the
   breadcrumb isn't visible, swipe down a little to reveal it. The ≡ drawer (top-left ~65,110)
   lists roots ("AYN Thor" = internal storage).
2. Folders are a 4-column grid, alphabetical. Scroll with swipes
   (`input swipe 960 800 960 300 250`); expect to overshoot and correct.
3. Tap the target folder to enter it, then tap **USE THIS FOLDER** (~960,969), then **ALLOW**
   (~1432,655) on the "Allow <app> to access files in <dir>?" dialog.
4. **Read the dialog text before allowing** — it names the folder actually being granted. If it
   says the wrong folder (e.g. `ROMs` root when you wanted `ps2`), CANCEL (~1251,655) and
   re-navigate; a mis-tap that failed to enter the folder is the usual cause.
5. Note: the picker can't select the storage root ("Can't use this folder — to protect your
   privacy").

## Other input tricks

- `wm size` → confirm resolution. `pm list packages | grep -iE '<name>'` → find package names.
- `appops set <pkg> MANAGE_EXTERNAL_STORAGE allow` — pre-grant "All files access" without
  touching the UI (worked for RetroArch, Cocoon, Azahar). SAF per-folder grants still need
  the picker.
- `input text 'foo'` types into a focused field (escape spaces as `%s`).
- Launch any app: `monkey -p <package> -c android.intent.category.LAUNCHER 1`.
- Screen may be off when idle: `input keyevent 224` (WAKEUP) then screenshot to check state.
