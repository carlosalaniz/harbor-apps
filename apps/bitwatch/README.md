# Bitwatch

Bitwatch follows a list of Bitcoin addresses, or whole wallets by their public key, and shows every change in their balance. It can tell you on Telegram.

## Good to know

- **The page may stay on Loading.** It opens a second connection on port 3117, which Harbor does not publish. In our test it did not get past the loading screen.
- By default it asks mempool.space, so that service sees the addresses you watch. You can point it at your own node in its settings.
- It only watches. It holds no keys and cannot spend anything.
- There is no login. Harbor puts its own password in front of new installs.

## What is kept

- `data`: The addresses you watch, their balances and the settings.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://github.com/zapomatic/bitwatch
- Help: https://github.com/zapomatic/bitwatch/issues

## Pictures

- The icon is `client/public/apple-icon-152x152.png` from [the project's own repository](https://github.com/zapomatic/bitwatch).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
