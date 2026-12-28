# Foldergram

Foldergram shows photos and videos in a feed with likes, reels and collections. Nothing is posted anywhere.

## First start

1. Open the settings and connect your **Immich**: its address and an API key. Foldergram only reads from it.
2. Choose the folders and albums to show.

## Good to know

- **No upload.** Foldergram has no upload button, and this package cannot use a folder of your own yet. Without Immich the feed stays empty.
- The login is off at first. You can set a password in Foldergram's settings.

## What is kept

- `gallery`: Foldergram's own photo folder.
- `db`: Likes, collections and settings.
- `thumbnails`: Small versions of your photos (made again when missing).
- `previews`: Medium-size versions of your photos (made again when missing).

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://foldergram.app
- Source code: https://github.com/foldergram/foldergram
- Help: https://github.com/foldergram/foldergram/issues

## Pictures

- The icon was added on 12 October 2026. It came from the project's own repository or website, or from [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0); which one was not written down.
- Names and logos belong to their owners. This package is not made or endorsed by the project.
