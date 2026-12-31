# Virtual Machine

A full computer inside Harbor. Pick an operating system when you install it, then use its desktop in your browser.
It runs on [QEMU](https://www.qemu.org/) with hardware acceleration, packaged by
[qemus/qemu](https://github.com/qemus/qemu), with a [viewer made for Harbor](https://github.com/carlosalaniz/harbor-vm-image).

- Source code: https://github.com/qemus/qemu and https://github.com/carlosalaniz/harbor-vm-image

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

**Clipboard.** Copy and paste between your computer and the machine with the usual shortcuts. On a Mac use Cmd+C and
Cmd+V; in a terminal add Shift. It shares text, up to 1 MB. At an https address Chrome asks once to read the clipboard;
allow it and the paste entries in the machine's own menus work too. The machine needs `spice-vdagent`, which Kali has.

**Screen size.** The machine's screen can take the size of the browser window. Kali needs this once: open a terminal on
its desktop and run

```
curl -fsSL https://raw.githubusercontent.com/carlosalaniz/harbor-vm-image/main/guest/kali-fit-screen.sh | sh
```

It works for new and existing machines, and stays on after a restart. Until then the picture is scaled to fit.

**Updating from release 2.** The machine keeps its disk and restarts once.

**Several machines.** Install the app again for a second machine; each copy has its own disk and settings.
