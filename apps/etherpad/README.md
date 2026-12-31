# Etherpad

A pad is one page that several people write on at the same time. Give the others its address and start.

## First start

1. Type a name for your first pad and open it.
2. Send its address to the people who should write with you.
3. For plugins and settings, open `/admin` and sign in as `admin` with the password Harbor showed after install.

## Good to know

- **Pads have no login.** Anyone who can open the app and knows or guesses a pad's name can read and change it. Harbor puts its own password in front of new installs; the people you invite then need it too.

## What is kept

- `plugins`: Plugins you added.
- `etherpad-var`: Working files.
- `postgres-data`: Your pads and all their versions.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://etherpad.org/
- Source code: https://github.com/ether/etherpad
- Help: https://github.com/ether/etherpad/issues

## Pictures

- The icon is the same picture as `etherpad.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
