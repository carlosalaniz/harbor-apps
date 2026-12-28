# Baikal

Baikal is a calendar and address book server. The calendar app you already use on your phone or computer connects to it. Baikal itself shows no calendar.

## First start

1. Open Baikal and follow its setup. Choose the administrator password.
2. Go to `/admin` at the end of the app's address and sign in as `admin`.
3. Under **Users and resources**, add a user for each person.
4. On your phone, add a CalDAV account (and a CardDAV account for contacts) with the address of this app followed by `/dav.php`, and that user's name and password.

## Good to know

- iPhones and Macs have CalDAV and CardDAV built in. Android needs an app such as DAVx5.
- Phones connect only over a secure address (https) in many cases: use the secure LAN address, Tailscale or a domain.

## What is kept

- `config`: Settings.
- `specific`: Calendars, contacts and users.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://sabre.io/baikal/
- Source code: https://github.com/sabre-io/Baikal
- Help: https://github.com/sabre-io/Baikal/issues

## Pictures

- The icon is the same picture as `baikal.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
