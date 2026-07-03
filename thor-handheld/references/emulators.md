# Emulators & frontend: packages, config, install & update

## Known-good stack (versions verified working on a Thor, mid-2026)

| Platform | App | Package | Source / update channel |
|---|---|---|---|
| Frontend | **Cocoon FE** beta 2.2 | `rip.moth.cocoonshell` | GitHub `inssekt/CocoonFE` releases (`cocoon-*.apk`); wiki cocoon-shell.com |
| Multi-system | RetroArch 1.22.x (aarch64) | `com.retroarch.aarch64` | `https://buildbot.libretro.com/stable/<ver>/android/RetroArch_aarch64.apk` — parse `/stable/` index for newest ver |
| PS1 | DuckStation (standalone) | `com.github.stenzek.duckstation` | **Play Store only** now (no GitHub Android APKs) — update on-device |
| PS2 | NetherSX2 v2.2n | `xyz.aethersx2.android` | GitHub `Trixarian/NetherSX2-classic` releases |
| 3DS | Azahar | `org.azahar_emu.azahar` | GitHub `azahar-emu/azahar` releases — use the **vanilla** apk, not googleplay |
| Switch | Eden (optimized build) | `dev.eden.eden_emulator` | **Official: `git.eden-emu.dev`** Forgejo API — `https://git.eden-emu.dev/api/v1/repos/eden-emu/eden/releases`; APK variants: standard / **optimized** (use on 8 Gen 2) / legacy / chromeos. Most "eden emulator" sites in web search are SEO fakes — never download from them |
| GC/Wii | Dolphin | `org.dolphinemu.dolphinemu` | Play Store |
| Wii U | Cemu | `info.cemu.cemu` | Play Store |
| PSP | PPSSPP | `org.ppsspp.ppsspp` | Official site: `https://www.ppsspp.org/files/<ver_with_underscores>/ppsspp.apk` (e.g. `1_20_4`) — GitHub releases carry **no** Android APK |
| PS Vita | Vita3K | `org.vita3k.emulator` | GitHub `Vita3K/Vita3K-Android` releases |
| PS3 (**alpha**) | RPCSX | `net.rpcsx` | GitHub `RPCSX/rpcsx-ui-android-build` (date-tagged builds; expect breakage — PS3 on Android is early) |
| Dreamcast | Flycast | `com.flycast.emulator` | GitHub `flyinghead/flycast` releases |
| NDS | **MelonDualDS** (dual-screen fork) | `me.magnum.melondualds` | GitHub `SapphireRhodonite/melonDS-android` releases; coexists with plain melonDS (`me.magnum.melonds`) — prefer DualDS on the Thor |
| Steam / PC | GameNative | `app.gamenative` | GitHub `utkarshdalal/GameNative` (use the plain apk, not `-xr`; ~540MB). Winlator-based with Steam/Epic/GOG login. **Keep games on internal storage** — external causes crashes |
| N64 | RetroArch core (Mupen64Plus-Next) | — | Standalone alternative: M64Plus FZ (Play Store) |
| Saturn | RetroArch core (Beetle Saturn / YabaSanshiro) | — | Standalone alternative: Yaba Sanshiro 2 (Play Store) |
| Spare frontend | Daijishō | — | `TapiocaFox/Daijishou` (good fallback if Cocoon misbehaves) |

Dual-screen note (Thor is dual-screen): split-screen forks exist beyond MelonDualDS —
Azahar Plus / AzaharDS (3DS), CemuDS (Wii U) — via the community's Obtainium "Emulation Pack"
route if wanted.

## First-run needs (what each emulator asks for before it plays)

- **PPSSPP** — none; point it at `/ROMs/psp` and play.
- **Vita3K** — first-run wizard downloads PS Vita firmware itself (Sony hosts it publicly); games in `/ROMs/psvita`.
- **RPCSX** — needs PS3 firmware `PS3UPDAT.PUP` (legally downloadable from Sony's site) installed in-app; alpha quality, temper expectations.
- **Flycast** — HLE BIOS works for most games; real `dc_boot.bin`/`dc_flash.bin` (user-dumped) go in its content dir for the rest. ROMs `.chd/.gdi` in `/ROMs/dreamcast`.
- **MelonDualDS** — runs with FreeBIOS; real DS BIOS/firmware dumps improve compat. ROMs in `/ROMs/nds`. Configure dual-screen layout in its display settings + AYN Menu screen routing.
- **GameNative** — the user signs into Steam on-device (Steam Guard prompt); installs games into its own container on internal storage. The `steam` ROM folder is NOT used by GameNative — it manages its own library, so launch GameNative directly or map it as the Steam platform's player in Cocoon.
- **Cocoon**: after games exist for a system, add the platform (Settings → Library & Data → Platforms → `Y +`), attach the ROM folder, rescan.

## Update procedure (GitHub-hosted apps)

1. Check latest: `Invoke-RestMethod https://api.github.com/repos/<owner>/<repo>/releases/latest`
   (or the Forgejo URL for Eden) and compare `tag_name` against the installed version
   (`adb shell dumpsys package <pkg> | grep versionName`).
2. Download the right APK asset to a scratch directory.
3. `adb install -r <apk>` — **`-r` upgrades in place and keeps app data**. Never uninstall first
   unless the signature changed and install fails (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`) — that
   error means backup saves before proceeding (see library-maintenance.md).
4. Launch the app once and screenshot — updates are when SAF grants get dropped
   (Azahar's "lost write permissions" dialog). Re-grant folders immediately if prompted.
5. RetroArch buildbot has no JSON API: fetch `https://buildbot.libretro.com/stable/`, regex the
   version dirs `href="/stable/(\d+\.\d+(\.\d+)?)/"`, take the highest.

## Per-emulator configuration facts

### Cocoon
Platform↔emulator mapping lives in Settings → Library & Data → Platforms (see ui-automation.md).
Example mapping: 3DS→Azahar (`/ROMs/n3ds`), Switch→Eden (`/ROMs/switch`),
PS1→DuckStation (`/ROMs/psx`), PS2→AetherSX2/NetherSX2 (`/ROMs/ps2`). Keep Scan Subfolders OFF
on psx-style paths so only the `.m3u` (not the per-disc cue/bin folder) is listed.
Art scraping: Settings → Library & Data → Scrape; SteamGridDB needs an API key pasted under
Settings → Integrations → SteamGridDB (free account at steamgriddb.com).

### Azahar (3DS)
Two separate SAF folders in its Options (⋯ top-left) page — commonly both set to `/ROMs/n3ds`:
- **Select User Folder** — where `nand/ sdmc/ config/ shaders/ sysdata/ cheats/ log/` live.
  Saves are inside `sdmc/` and `nand/`. Moving this folder = moving all save data.
- **Select Applications Folder** — the game list scan dir (one level deep, `.cci/.3ds/.cxi`).
Watch for both after updates; the classic failure mode is a stale path after folders move.
Games must be decrypted; `.cia` files install via Options → Install CIA file instead.

### Eden (Switch)
First-run wizard: Install prod.keys → pick the user's keys from `/ROMs/bios/`; Install
firmware → pick the user's firmware zip; add game dir `/ROMs/switch` (`.nsp/.xci`). Keys and
firmware must be dumped from the user's own console. If games show key errors after an update,
re-run those two installs from the same files.

### NetherSX2 (PS2)
First-run wizard asks for a BIOS: point it at the user's PS2 BIOS dump in `/ROMs/bios/`.
Games: `.iso/.chd` in `/ROMs/ps2`. It's the ad-free community patch of AetherSX2 — package name
stays `xyz.aethersx2.android`, and Cocoon displays it as "AetherSX2".

### DuckStation (PS1)
Needs a BIOS placed/selected in its own settings. **BIOS region matters**: US discs may demand
the US BIOS (`scph5501.bin`) if only a JP one (`scph5500.bin`) is present. The user supplies
BIOS dumps from their own console — never download BIOS files. RetroArch's SwanStation core is
the fallback PS1 route — its BIOS goes in `/sdcard/RetroArch/system`.

### RetroArch
Buildbot APK bundles cores. BIOS/system dir: `/sdcard/RetroArch/system`. Missing cores:
Online Updater → Core Downloader (on-device). Grant MANAGE_EXTERNAL_STORAGE via appops
(see ui-automation.md) to skip the storage-permission dance.

## Firmware & device software

- Device firmware: Settings → System → **Thor OTA** (needs restart; updates have brought
  smart-fan curves, OLED anti-burn-in, control-center themes — keep current).
- Performance/fan/trigger/remap settings: Settings → **Thor Settings**.
- Sources: [Retro Handhelds setup guide](https://retrohandhelds.gg/ayn-thor-setup-guide/),
  [Cocoon wiki](https://cocoon-shell.com/wiki/getting-started/), [Eden releases](https://git.eden-emu.dev/eden-emu/eden/releases).
