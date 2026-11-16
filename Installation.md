# Installation

**Requirements**
- macOS 13 (Ventura) or newer, Apple Silicon or Intel.
- [Claude Code](https://claude.com/claude-code): the `claude` command must work in Terminal. The Claude desktop app alone is not enough,
  because the Pofyland plugin is installed with that command. Without it Pofyland still installs; you add the plugin later from the menu.
- Optional: Codex (`npm i -g @openai/codex` or the ChatGPT app) and Antigravity, if you want their sessions in the sea too.
- Optional: [Tailscale](https://tailscale.com) on the Mac and the phone for the phone view.

## One command (recommended)

Open Terminal, paste, press Enter:

```sh
curl -fsSL https://raw.githubusercontent.com/konuksev/Pofyland/main/install.sh | sh
```

What the script does:
1. Checks that this is macOS 13 or newer and picks the right build for your chip (`arm64` or `x86_64`; it reads the hardware, so a Rosetta terminal doesn't fool it).
2. Downloads the latest release dmg from this repo.
3. Closes a running Pofyland, copies **Pofyland.app** into **/Applications**, clears the quarantine flag.
4. Opens the app. The [[First Launch]] guide starts.

No `sudo`. If /Applications isn't writable it uses `~/Applications`. Takes under a minute.

### Options

Set them in front of `sh`:

| Variable | Example | Effect |
|---|---|---|
| `POFYLAND_VERSION` | `v1.0.3` | install a specific version instead of the latest |
| `POFYLAND_DEST` | `~/Applications` | install somewhere else |
| `POFYLAND_NO_OPEN` | `1` | don't open the app afterwards |

```sh
curl -fsSL https://raw.githubusercontent.com/konuksev/Pofyland/main/install.sh | POFYLAND_VERSION=v1.0.3 sh
```

## Manual install

1. From the [latest release](https://github.com/konuksev/Pofyland/releases/latest) download the file for your chip:
   `Pofyland-…-arm64.dmg` (Apple Silicon, M1 and later) or `Pofyland-…-x86_64.dmg` (Intel).
   Not sure? Apple menu → About This Mac: "Chip: Apple M…" means arm64, "Processor: Intel" means x86_64.
2. Open the dmg and drag **Pofyland** into **Applications**.
3. The app isn't Apple-signed yet, so macOS blocks the first launch. Either
   **System Settings → Privacy & Security** → the *"Pofyland was blocked"* row at the bottom → **Open Anyway**, or in Terminal:
   ```sh
   xattr -dr com.apple.quarantine /Applications/Pofyland.app
   ```
4. Open it. Continue with [[First Launch]].

## Next

- [[First Launch]]
- Something didn't work: [[Troubleshooting]]
