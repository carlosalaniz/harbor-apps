# Network Drive

Use this machine as a network drive: your files appear in Finder, in File Explorer and in the Files app of a phone.

- **Folders**: make as many as you like. Each can have a size limit.
- **People**: everyone has a login name and a password, and sees only their folders.
- **Who can do what**: for every person and folder, *No access*, *Can open* or *Can change*.
- **Time Machine**: a Mac can use a folder as its backup disk.

## First run

1. Open Network Drive and **add a person**. Write the password down: the app cannot show it again.
2. Make a **folder** and choose who can use it.
3. Open **Connect a computer or phone** for the steps of your device.

## Where the files are

Choose the disk when you install: *Your own folder* keeps the files as normal folders on that disk. A folder that is there
already can be shared too: make a folder with exactly its name, and its files stay as they are.

## Good to know

- **Size limits are not exact.** A full folder tells computers that there is no space left. A program that writes without
  asking, or a fast copy, can go about 2% over, plus what arrives in the next few seconds. Then the folder takes no more data. People can always open and delete files. When that
  happens a Mac may eject the drive: connect again.
- **At home and with Tailscale only.** The drive does not answer to addresses from the internet. Do not forward port 445 on
  your router.
- It needs port 445. If this machine already shares files with Samba, turn that off first.
- **Back up** what you cannot lose. Files on your own disk are not part of Harbor's backups.
- Removing a person keeps the files. Deleting a folder in the app erases its files.

Network Drive is made for Harbor and uses [Samba](https://www.samba.org) (GPL-3.0).
