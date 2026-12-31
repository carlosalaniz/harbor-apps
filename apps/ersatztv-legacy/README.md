# ErsatzTV Legacy

ErsatzTV builds live TV channels from your own media. A channel follows a schedule you make, and any player that understands IPTV can show it with a program guide.

## First start

1. Under **Media Sources**, add your folder (`/media`) or connect Jellyfin, Emby or Plex.
2. Make a channel, a schedule for it, and a playout that joins the two.
3. Add the channel list to your TV player: the links are at the top of the ErsatzTV page.

## Good to know

- The makers call this version Legacy: they are writing a new one next to it.
- There is no login. Harbor puts its own password in front of new installs; a TV player cannot type it, so turn it off on the app's page if you want to watch on a TV, and keep the app on your home network.

## What is kept

- `config`: Channels, schedules and settings.
- `transcode`: Short-lived video pieces made while a channel plays.
- `downloads`: Your films and series (ErsatzTV only reads them).

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://ersatztv.org
- Source code: https://github.com/ErsatzTV/legacy
- Help: https://github.com/ErsatzTV/legacy/issues

## Pictures

- The icon is the same picture as `ersatztv.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
