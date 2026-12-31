# Docmost

Docmost is a wiki. Pages live in spaces, for example one for the house and one for work, and you decide who sees which.

## First start

1. Open Docmost, name your workspace and create your account.
2. Make a space and write your first page.
3. Invite others in the workspace settings.

## Good to know

- Some features, such as single sign-on, need a paid license.
- Invitations by email need a mail server, which this package does not set up. Copy the invitation link and send it yourself.

## What is kept

- `docmost-data`: Pictures and files on your pages.
- `db-data`: Your pages, comments and users.
- `redis-data`: Short-lived working data.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://docmost.com/
- Source code: https://github.com/docmost/docmost
- Help: https://github.com/docmost/docmost/issues

## Pictures

- The icon is the same picture as `docmost.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- The screenshots were added on 12 October 2026. They came from the project's own repository, documentation or website and were turned into JPEG files.
- Names and logos belong to their owners. This package is not made or endorsed by the project.
