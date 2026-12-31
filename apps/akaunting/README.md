# Akaunting

Akaunting keeps the books of a small business: send invoices, record expenses, follow bank accounts and see what came in and what went out. One installation can hold several companies.

## First start

1. Open Akaunting and sign in with the email `umbrel@umbrel.local` and the password Harbor showed after install.
2. Open your user profile and choose your own password. Leave the email as it is.
3. Fill in your company's name, address and currency under **Settings**, then create your first invoice.

## Good to know

- **Why that email.** It is only a sign-in name, and no mail goes there. Akaunting's own setup runs again each time the app starts, and it makes this login again if you gave yours another email.
- For the same reason an extra, empty company called **My Company** may appear after a restart. You can ignore or delete it.
- **Keep it on your own network.** Harbor does not offer a public address for this app. Its image runs PHP 8.2, which gets no more security fixes after 31 December 2026. The PHP2Shell holes (CVE-2026-109618 and CVE-2026-109619) are fixed in the PHP version it ships (8.2.35).
- Akaunting's own app store sells extra modules. You do not need them for the basics.

## What is kept

- `db`: Everything you enter: companies, invoices, expenses, contacts and settings.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://akaunting.com/
- Source code: https://github.com/akaunting/akaunting
- Help: https://github.com/akaunting/akaunting/issues

## Pictures

- The icon is the same picture as `akaunting.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
