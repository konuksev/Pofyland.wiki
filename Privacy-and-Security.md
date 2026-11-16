# Privacy and Security

**Everything runs on your Mac.**

- The Pofyland server listens on **127.0.0.1:7433** only; other machines on your network can't open it.
- Session summaries, commands and file paths never leave the Mac. There is no Pofyland cloud.
- The phone connects straight to the Mac over **Tailscale's** encrypted network, limited to your own devices.
- Push notifications use standard web push (VAPID). The keys live under `~/Library/Application Support/PofyAqua`, readable only by your account.
- Once a day the app asks this repo's GitHub releases whether a new version exists. Nothing else is sent.
- Optional helpers that touch outside services (Gmail for Ulak, GitHub for PR comments) use your own sign-ins and ask before acting.
  Sending a mail is always your decision.

**What the install script touches:** it downloads the dmg from this repo's releases, writes only to the Applications folder (no `sudo`) and clears the
quarantine flag on the copied app. Read it before running: [install.sh](https://github.com/konuksev/Pofyland/blob/main/install.sh).

**Found a security problem?** Please don't open a public issue; follow [SECURITY.md](https://github.com/konuksev/Pofyland/blob/main/SECURITY.md).
