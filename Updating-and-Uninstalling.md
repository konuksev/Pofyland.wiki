# Updating and Uninstalling

## Update

Pofyland checks this repo once a day. When a new version is out the menu button becomes **Update (1.0.x)**:

1. Pofyland menu → **Update**.
2. The dmg downloads, the app swaps itself and reopens.
3. On the next launch the Claude plugin copy in `~/.claude/pofyland` is compared with the one inside the app and refreshed if needed
   (`claude plugin update` runs).

Log: `~/Library/Logs/pofy-update.log`.

**On 1.0.3 or older?** Those versions don't have the Update button. Run the install command once; from then on it's one click:

```sh
curl -fsSL https://raw.githubusercontent.com/konuksev/Pofyland/main/install.sh | sh
```

Running the install command again always works as an update too.

## Uninstall

Pofyland menu → **Uninstall**. It removes:
- the app,
- the background server (LaunchAgent),
- the Claude plugin,
- optionally the keys and settings (`~/Library/Application Support/PofyAqua`), if you choose so.
