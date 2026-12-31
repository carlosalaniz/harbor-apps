# code-server

[code-server](https://github.com/coder/code-server) is Visual Studio Code running on your own machine and opened in a
browser. It has its own files and a real Linux terminal (Debian, with `sudo`), so you can write code, run programs and
let coding agents work there.

## Getting started

1. Open the app over **HTTPS** (Harbor's secure LAN address, Tailscale or a domain) and type the password Harbor shows
   after install. On plain http the editor opens, but extension panels and the clipboard do not work. On the secure LAN
   address, the device must trust Harbor's certificate.
2. Open a folder, or a terminal (**Menu → Terminal → New Terminal**) and `git clone` a project.

## Run Claude Code

In a terminal:

```sh
curl -fsSL https://claude.ai/install.sh | bash
```

Open a new terminal, go to your project, run `claude` and sign in. Claude Code keeps itself up to date. If you prefer a
panel in the editor, install the **Claude Code** extension from the Extensions view.

Other command-line agents work the same way. A terminal ends some time after you close the browser, so start a long job
inside `tmux` (`sudo apt-get update && sudo apt-get install -y tmux`).

## What is kept

| Where | After a restart | After an update |
|---|---|---|
| Your home folder, `/home/coder`: projects, settings, extensions, sign-ins, Claude Code | kept | kept |
| Everything else, including packages installed with `sudo apt-get` | can be lost | lost |

Git is included; Node.js, Python and compilers are not. Install tools in your home folder when you can (Claude Code,
`nvm` for Node.js and `uv` for Python do this on their own). Programs that are running stop when the app restarts or
updates.

## Good to know

- **Updates:** Harbor updates code-server. Extensions and Claude Code update themselves.
- **Web servers you start** inside open at this app's address followed by `/proxy/<port>/`, behind the same password.
- **Extensions come from [Open VSX](https://open-vsx.org)**, not Microsoft's marketplace. Some Microsoft extensions
  (Pylance, C/C++, Remote SSH) are not there.
- **What an agent can reach:** it works inside this app's container and does not see this machine's files or your other
  apps' data. It does have the internet, your network and everything in this home folder, including saved sign-ins. Install
  a second copy of the app to keep projects apart.
- There is no Docker inside the app.

## Pictures

- The icon is the same picture as `code-server.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
