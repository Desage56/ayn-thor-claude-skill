# AYN Thor skill for Claude Code

A [Claude Code skill](https://code.claude.com/docs/en/skills) that teaches Claude to operate an
**AYN Thor** Android gaming handheld over ADB from a PC: install and update emulators, configure
the **Cocoon** frontend, transfer ROMs, fix "my game isn't showing up" problems, drive the
device's controller-first UI remotely (with a screenshot-verify loop), and keep the whole rig
maintained — storage, saves backups, firmware, box art.

It was distilled from a real multi-hour setup-and-troubleshooting session on a Thor Max, so it's
full of the practical stuff that never makes it into docs: which keyevents Cocoon actually
responds to, why taps land on "Delete Platform" when a dropdown closes, how Android's folder
picker likes to grant the wrong directory, MSYS path-mangling traps on Windows, and the
one-folder-deep scanning rule that causes most missing-game mysteries.

## What's inside

```
thor-handheld/
├── SKILL.md                        # front door: device facts, connection, golden rules, failure checklist
└── references/
    ├── ui-automation.md            # keyevent map, Cocoon navigation, SAF picker, known UI traps
    ├── emulators.md                # known-good emulator stack, packages, official update channels, per-app config
    └── library-maintenance.md      # adding games, .m3u multi-disc, backups, health check
```

## Install

Copy the `thor-handheld` folder into your personal skills directory:

```bash
git clone https://github.com/Desage56/ayn-thor-claude-skill
cp -r ayn-thor-claude-skill/thor-handheld ~/.claude/skills/
```

Next session, Claude auto-loads it whenever you talk about the Thor, Cocoon, or putting games on
the handheld — or invoke it directly with `/thor-handheld`.

## Requirements

- [Claude Code](https://claude.com/claude-code) on the PC
- `adb` (Android platform-tools) — `winget install Google.PlatformTools` on Windows
- USB debugging enabled on the Thor (Settings → About device → tap Build number 7×, then
  Developer options → USB debugging)
- The command examples assume a POSIX shell (Git Bash on Windows) — the skill explains why

## Customize it

The skill ships generic; a few things are worth personalizing after install (plain markdown,
edit freely — or just tell Claude to do it):

- **Your adb path** in `SKILL.md` if it isn't the winget default
- **Your PC staging folder** for the ROM library (noted in SKILL.md / library-maintenance.md)
- The **installed stack table** in `references/emulators.md` — prune to what you actually run
- The skill tells Claude to update these files whenever your setup changes, so it improves
  with use

## What it will not do

No ROMs, BIOS files, firmware, or decryption keys are included, linked, or downloaded by this
skill. It assumes you dump those from hardware and games you own and explicitly instructs
Claude never to fetch copyrighted BIOS/keys/firmware from the internet. Emulators are installed
only from their official sources (developer GitHub/Forgejo releases, official project sites, or
the Play Store).

## Fair warning

This skill drives a real device: it installs APKs, moves files, and taps around your launcher's
settings via ADB. It bakes in a screenshot-verify-then-act loop precisely because remote UI
automation mis-taps, but review what Claude is doing like you would with any agent holding a
tool that can delete things. The skill's own war story: a blind tap once landed on
"Delete Platform". It recovered in under a minute — because of the verify loop.

## License

MIT — see [LICENSE](LICENSE).
