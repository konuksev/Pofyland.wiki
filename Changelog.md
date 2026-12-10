# Changelog

All versions: [Releases](https://github.com/konuksev/Pofyland/releases).

## 1.1.3 · 10 Dec 2026
- Phone chat: tap areas stay on their buttons (tapping ☰ or ⚓ in Big chat no longer closes it); model and mode chips fit or get their own row; the Pofy card sits above the keyboard.
- Sea labels never overlap: the oldest waiting Pofy's balloon stays readable, other balloons shorten or fade, pills and chips move aside.
- Landmarks (Lighthouse, Library, Astrolabe, Pier, Connection Station, GitHub fountain) grow with real data; drag or fling islands; previous Pofys on the island.
- Thinner top bar with a Dynamic Island; PR merge / refresh and new-PR notifications; Codex / Antigravity chat box fixes.
- Less disk writing (state files written only when they change); idle server connections close. Plugin 2.15.271.

## 1.1.2 · 4 Dec 2026
- Permission answers no longer get stuck in a hidden Terminal window: if the session does not pick up Pofyland's answer within 2 seconds, it is typed into the session's terminal (only for the same prompt).
- Big chat: topics, 3-second undo, tablet and share-sheet support; simpler island card.
- Phone keyboard closes again; verified leftover work no longer shows as open on island notes.
- Plugin 2.15.228.

## 1.1.1 · 1 Dec 2026
- **No more Terminal windows piling up.** A new Pofy runs in a hidden Terminal window that opens in the background and does not steal focus; opening its terminal from Pofyland shows it, and it closes itself when the session ends.
- **Switch desktops in full screen.** Full-screen Pofyland stays on its own desktop (Space), so swiping takes you to your other desktops.
- Terminal windows are matched by their fixed id, so the wrong window is never picked or closed.
- Plugin 2.15.223: the island card shows the release status.

## 1.1.0 · 1 Dec 2026
- **The sea rests when idle.** After 60 seconds without input the sea, its SVG animations and decorations stop and redraw once a second (about 1% CPU instead of about one core), so the fan stays quiet on older Intel Macs. Mouse, keyboard, or a Pofy that starts waiting or changes state wakes it.
- Big chat on the phone: history, a sea map, a drawer that follows your finger.
- Slash commands sent from Pofyland now run in the session; an undeliverable message stays on its card with the reason.
- Island notes with "Next" / "Continue" actions; new work goes to the Pofy that already knows the topic.
- Antigravity 2.36+ usage limits are read again; Mac memory next to plan limits.
- Plugin 2.15.222.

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
