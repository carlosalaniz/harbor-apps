# Virtual Machine

A full computer inside Harbor. Pick an operating system when you install it, then use its desktop in your browser.
It runs on [QEMU](https://www.qemu.org/) with hardware acceleration, packaged by
[qemus/qemu](https://github.com/qemus/qemu).

- Source code: https://github.com/qemus/qemu

**Operating systems.** Kali Linux for now. More will come as choices in the same app.

**What it needs.**

- Hardware virtualization: Intel VT-x or AMD-V turned on in the machine's firmware settings. Without it Harbor
  refuses the install and says so.
- Harbor asks you to allow one thing: running virtual machines (`/dev/kvm`). Nothing else on this machine.
- Space: about 3 GB to download, then about 17 GB for Kali's disk. The extra disk only takes what the machine writes.

**First start.** The app downloads Kali's ready-made disk and unpacks it; the page shows the progress. Then Kali starts
in about 30 seconds, already installed. Everything you change stays on the machine's disk across restarts.

**Change the password first.** Kali's ready-made disk signs in as `kali` with the password `kali`. Open a terminal and
run `passwd` before you use it.

**Network.** The machine reaches the internet and your network through the app. Other devices cannot connect to
services inside the machine.

**Access.** The page is the machine's screen and keyboard, so Harbor's app login is always on. The password is shown
once at install; the app page shows it again.

**Clipboard.** Open the viewer's side menu → **Clipboard**. Text you copy in the machine shows up there; text you put
there can be pasted in the machine. The machine needs `spice-vdagent` running (Kali: `sudo apt install spice-vdagent`
if it is missing, then sign out and in).

**Several machines.** Install the app again for a second machine; each copy has its own disk and settings.
