# Bazarr

Bazarr looks at the films and series that Sonarr and Radarr manage and downloads the subtitles that are missing, in the languages you choose.

## First start

1. Open **Settings** and connect Sonarr and Radarr: their address and API key.
2. Choose your languages and the subtitle sites to search.
3. If Sonarr and Radarr know the folder under another name, set the path mapping there too.

## Good to know

- **Bazarr needs Sonarr or Radarr.** It does not look for films on the disk by itself, and Harbor's store has neither of the two.
- It saves subtitles next to the videos, so it must see the same folder. Harbor gives a folder to one app only.
- The login is off at first. You can turn it on under **Settings**, **General**, **Security**.

## What is kept

- `config`: Settings, subtitle history and the list of your films and series.
- `downloads`: The films and series Bazarr adds subtitles to.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://www.bazarr.media/
- Source code: https://github.com/morpheus65535/bazarr
- Help: https://wiki.bazarr.media

## Pictures

- The icon is the same picture as `bazarr.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
