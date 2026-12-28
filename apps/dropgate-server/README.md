# Dropgate Server

Dropgate gives you a link for a file you upload. Only someone with the full link can open it. Two people who are both online can also send a file straight from browser to browser.

## Good to know

- The limits in this package: 100 MB for each file, one download, 24 hours, and 10 GB for all files together.
- To send files to people outside your home, the app needs an address they can open.
- There is no login, so anyone who can open the page can upload. Harbor puts its own password in front of new installs; people you send a link to then need that password too.
- Locking files in the browser needs a secure address (https).

## What is kept

- `uploads`: Uploaded files until they expire.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://diamonddigital.dev/projects/dropgate
- Source code: https://github.com/diamonddigitaldev/Dropgate
- Help: https://github.com/diamonddigitaldev/Dropgate/issues

## Pictures

- The icon is `server/public/assets/icon.png` from [the project's own repository](https://github.com/diamonddigitaldev/Dropgate).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
