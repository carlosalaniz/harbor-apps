# DocuSeal

DocuSeal turns a PDF into a form that people fill in and sign on a phone or a computer. You see who has signed and download the finished document.

## First start

1. Open DocuSeal and fill in **Initial Setup**. The first account is the administrator.
2. Upload a PDF and drag the fields onto it.
3. Send the signing link to the people who must sign.

## Good to know

- **People outside your home can only sign if they can open the app's address.** You need a public address for that.
- To send emails, add your mail server in the settings. Without one, copy the link and send it yourself.
- Whether a signature like this is enough depends on your country and on the document.

## What is kept

- `app`: Documents and signed copies.
- `db`: Users, templates and who signed what.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://www.docuseal.com/
- Source code: https://github.com/docusealco/docuseal
- Help: https://github.com/docusealco/docuseal/issues

## Pictures

- The icon is the same picture as `docuseal.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
