# IDrive

Backs up your Harbor apps to your **IDrive** account: the personal backup plan, which has no S3 access.
Harbor does the backups (schedule, encryption, how long they are kept, restores); this app is the bridge.

- Harbor encrypts everything with your backup key before it reaches this app. IDrive only ever holds encrypted
  files.
- **No second copy here.** Each file goes to IDrive and is deleted on this machine once IDrive confirms it. The app
  keeps restic's settings and keys (a few KB), a list of what IDrive holds, and an upload buffer of 1 GB at most.
  When the buffer is full, Harbor's backup waits for IDrive.
- Restores bring files back from IDrive as Harbor asks for them, checked against their names (each name is the
  file's SHA-256).

## IDrive's terms

This app downloads **IDrive for Linux** from IDrive (idrivedownloads.com) at first start, checks it against the
version it was tested with, and installs it without asking. **By installing this app you accept IDrive's terms
of service and its licence for IDrive for Linux** (idrive.com/terms-of-service). IDrive's client is not part of
this app or of Harbor; it belongs to IDrive. This app is not made or supported by IDrive.

## First run

1. Open IDrive and sign in with your IDrive email and password. Two-factor codes, a trusted-device check and a
   private encryption key are asked one at a time, with IDrive's own answers beside them.
2. In Harbor, **Settings → Backups → Add a place → IDrive** (no form: *Test and add*).

Your backups land in the folder `harbor-backups` of your IDrive account.

## After a dead disk

Install Harbor, install this app, sign in to the same IDrive account. The app reads what `harbor-backups` holds,
and Harbor shows *Backups of another Harbor are here*: open them with your recovery card and restore.

## Good to know

- The app itself is never backed up, and Harbor will not uninstall it with its data while a backup place points
  at it. Remove the place in Settings → Backups first.
- A backup is on IDrive once this app has sent it; the app page shows when that last happened.
- Checks and restores download from IDrive, so they take as long as your connection needs.

Source: [carlosalaniz/harbor `images/idrive`](https://github.com/carlosalaniz/harbor/tree/main/images/idrive).

## Pictures

- The icon was drawn for Harbor. It is not the logo of IDrive, and IDrive did not make this app.
