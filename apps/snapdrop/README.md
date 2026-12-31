# Snapdrop

Sends files between phones and computers in the same home, in the browser. No longer updated, with a known security hole: keep it at home. LocalSend or PairDrop are newer.

## First run

Open the app on two devices. Each one shows the other; tap it and pick a file.

## Good to know

- **Login.** Snapdrop has no login of its own. Harbor asks for its own password first on new installs. Turn that off on the app page only if everyone who can reach the app may use it.

## Security (2026-10-23)

The Snapdrop image (linuxserver/snapdrop) is deprecated and gets no new builds, so its PHP is **not patched against PHP2Shell** (CVE-2026-109618/109619, remote code execution with no login needed) and never will be. Keep it on your home network or Tailscale, and do not give it a public address. Harbor 0.58.0 and newer refuse to publish it on the internet.

## Links

- Website: https://snapdrop.net/
- Source code: https://github.com/RobinLinus/snapdrop
- Help: https://github.com/RobinLinus/snapdrop/blob/master/docs/faq.md

## Pictures

The icon matches `snapdrop` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0), on a plain background. Names and logos belong to their owners.
