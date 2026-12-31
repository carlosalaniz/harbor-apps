# LibrePhotos

LibrePhotos shows your photos on a timeline and a map, recognizes faces and objects on this machine, and makes albums from trips.

## First start

1. Sign in as `admin` with the password Harbor showed after install. Keep that password: LibrePhotos may set it back to Harbor's at every start.
2. Upload your photos, then start a scan in the settings.

## Good to know

- The first scan takes long: recognizing faces is hard work for a small machine.
- Harbor's store also has Immich, which has phone apps that back your photos up by themselves.

## What is kept

- `photos`: Your original photos.
- `protected-media`: Small versions of your photos and face pictures.
- `db`: People, albums, places and settings.
- `logs`: Log files.
- `cache`: Downloaded recognition models (downloaded again when missing).

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://docs.librephotos.com/
- Source code: https://github.com/LibrePhotos/librephotos
- Help: https://github.com/LibrePhotos/librephotos/issues

## Pictures

- The icon is the same picture as `librephotos.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
