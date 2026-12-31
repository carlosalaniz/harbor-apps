# Jackett

Jackett translates. Your programs ask it one question, it asks every torrent site you added and gives back one list.

## First start

1. Press **Add indexer** and choose the sites you use.
2. Set an **Admin password** lower on the page.
3. In Sonarr, Radarr or another program, add Jackett with the address and API key it shows.

## Good to know

- Jackett downloads no films by itself. You need another program for that.
- The login is off until you set the Admin password. Harbor puts its own password in front of new installs; other programs cannot type it, so set Jackett's own password before you turn Harbor's off.

## What is kept

- `data`: Your sites, their sign-ins and the settings.
- `downloads`: Torrent files Jackett saves for other programs.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://github.com/Jackett/Jackett
- Help: https://github.com/Jackett/Jackett/wiki

## Pictures

- The icon is the same picture as `jackett.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
