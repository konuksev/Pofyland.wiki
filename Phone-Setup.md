# Phone Setup

The same sea opens on your phone. When a Pofy starts waiting you get a push notification; tap it, the card opens, you answer from there.

<p align="center"><img src="https://raw.githubusercontent.com/konuksev/Pofyland/main/docs/pofyland-phone-en.png" width="320" alt="Pofyland on a phone"></p>

## How it connects

Pofyland's server listens only on your Mac. The phone reaches it over **Tailscale**, an encrypted private network between your
own devices. Nothing goes through a Pofyland server, and nobody outside your Tailscale account can open it.

## Steps

1. Install [Tailscale](https://tailscale.com/download) on the **Mac** and on the **phone**. Sign in with the **same account** on both, and switch it on.
2. On the Mac: Pofyland menu → **Setup steps** → Phone → **Open Pofyland on Tailscale**. A QR code appears.
3. Scan the QR code with the phone camera. The sea opens in Safari.
4. For notifications on iPhone: in Safari tap **Share → Add to Home Screen**, open Pofyland from the new icon and allow notifications.
   (iOS only sends web push to apps added to the Home Screen.)

## Keep the Mac reachable

The phone can only talk to the Mac while the Mac is awake. A MacBook with its lid closed usually goes to sleep, and then the phone shows
**"Can't reach your Mac"**.

- Keep it on power and stop it sleeping: **System Settings → Battery → Options**,
  or use the power setting in Pofyland's **Setup steps**.
- Tailscale must be on for both devices.

More: [[Troubleshooting#the-phone-says-cant-reach-your-mac]]
