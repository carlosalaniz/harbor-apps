# Duplicati

Duplicati saves copies of a folder on a schedule. It locks them with a passphrase before they leave this machine, and after the first time it sends only what changed.

## First start

1. Enter the password Harbor showed after install.
2. Press **Add backup** and choose a passphrase. Write it down: without it nobody can open the backup, not even you.
3. Choose where the copy goes, and `/umbrel` as the folder to save.
4. Run it once, and try to restore one file.

## Good to know

- **The folder is called `/umbrel` inside Duplicati.** The name comes from the system this package was first made for. It stays, because backup jobs on installed copies use it.
- Duplicati sees only that folder. To back up your Harbor apps, use **Settings → Backups** in Harbor.

## What is kept

- `data`: Your backup jobs, their settings and the record of what was saved.
- `storage`: The files to back up, or a place for backups. Duplicati calls it /umbrel.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://duplicati.com/
- Source code: https://github.com/duplicati/duplicati
- Help: https://forum.duplicati.com/

## Pictures

- The icon is the same picture as `duplicati.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
