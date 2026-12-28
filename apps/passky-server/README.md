# Passky Server

Server for the Passky password manager. It has a known security hole that is not fixed: never give it a public address. Vaultwarden is the better choice for a new start.

## First run

1. Harbor creates the `admin` login at install and shows its password once. It opens the server's admin pages.
2. In a Passky app, or in the **Passky Client** app here, enter this server's address and choose **Sign up**.

## Good to know

- **Harbor's password.** New installs get Harbor's own password in front, because parts of this server answer without a login. The Passky phone and browser apps cannot pass that password. If you use them, turn it off on the app page, and keep the server on your home network or Tailscale.

## Security (2026-10-23)

Passky Server 8.1.8 runs PHP 8.2.15, which is **not patched against PHP2Shell** (CVE-2026-109618/109619, remote code execution with no login needed). The fix upstream is Passky Server 9, a rewrite that Harbor has not tested yet (how its data moves over is unknown). Until then, keep it on your home network or Tailscale and do not give it a public address. Harbor 0.58.0 and newer refuse to publish it on the internet.

## Links

- Website: https://passky.org
- Source code: https://github.com/Rabbit-Company/Passky-Server
- Help: https://passky.org/contact

## Pictures

The icon matches `src/admin/assets/logo.svg` in [the project's repository](https://github.com/Rabbit-Company/Passky-Server), on a plain background. Names and logos belong to their owners.
