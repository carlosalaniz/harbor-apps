# Gitea Mirror

Gitea Mirror copies repositories from GitHub, or another code site, to your own Gitea or Forgejo, and keeps the copy up to date.

## First start

1. Open Gitea Mirror and create your account. After the first one nobody else can sign up.
2. On the **Configuration** page, connect GitHub with an access token.
3. Connect your Gitea or Forgejo the same way, then choose what to copy.

## Good to know

- You need Gitea or Forgejo first. Both are in Harbor's store.

## What is kept

- `data`: Your account, the connections and the list of projects.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://gitea-mirror.raylabs.io
- Source code: https://github.com/RayLabsHQ/gitea-mirror
- Help: https://github.com/RayLabsHQ/gitea-mirror/issues

## Pictures

- The icon is the same picture as `gitea-mirror.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
