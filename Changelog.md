# Changelog

All versions: [Releases](https://github.com/konuksev/Pofyland/releases).

## 1.0.4 · 16 Nov 2026
- **One-click update.** When a new version is out the menu button becomes "Update (1.0.x)": the dmg downloads, the app swaps itself and reopens. Log: `~/Library/Logs/pofy-update.log`.
- **The Claude plugin keeps up with the app.** On every launch the plugin copy in `~/.claude/pofyland` is compared with the one inside the app and refreshed when the version differs.
- English demo data (`/demo?lang=en`).

## 1.0.3 · 16 Nov 2026
- New first-launch guide: plugin first, then notifications and phone; one sentence and one button per screen.
- New **Ready** screen with a live line that shows the first Pofy arriving; missing steps listed in red.
- "Later" skips a step instead of closing the guide; the guide is always under Pofyland menu → Setup steps.
- Diagnose script `doctor.sh`.

## 1.0.2 · 16 Nov 2026
- The new-session panel finds `codex` and `agy` in your own Terminal `PATH` too (nvm, volta, bun, pnpm).
- When a command is missing, the warning says how to install it.

## 1.0.1 · 16 Nov 2026
- One-command install script (`install.sh`).
- First Intel (x86_64) build.
- "Let Pofy decide" for waiting questions; "Let Codex do it" hand-off on plan approval.
- Helpers: commit suggestion when a job ends, PR comment and CI tracking, Codex hand-off when the limit runs low. All ask first.
- Proof screenshots (phone + desktop) in the Today card.
- Tools (skills) list; the app knows its own version, so update notices work.

## 1.0.0 · 6 Nov 2026
- First test release, Apple Silicon only.
