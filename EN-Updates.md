# Updates

[Italiano](IT-Aggiornamenti) · **English** · [Español](ES-Actualizaciones)

The **Aggiorna Maginat** (Update Maginat) app updates both Flatpak apps and system packages.

## System packages

- Packages, **kernel included**, come from Maginat's own channel and are **signed** (Ed25519): the signature is verified before installing.
- Security updates stay within the same version series (fixes only).
- After a kernel update the **previous kernel stays in the boot menu** as a fallback: if the new one does not start, pick the previous one.
- **Undo the last update** lets you go back.
- When needed, the app asks you to restart.

## Automatic check

On the installed system a daily check looks for new updates and tells you with a notification (it asks permission once). In the live session the check is off.

## Moving to a new Maginat version

When a new version is published as an update, you move to it from **Aggiorna Maginat**, with no new ISO and no reinstall. Maginat arrives as a signed package, like the other updates. 0.1.4 is not distributed this way: to get it, download the new ISO.

- System settings you **changed** stay yours: the new version of the file is saved next to it as `FILE.nuovo-VERSION` (for example `/etc/chrony.conf.nuovo-0.1.4`), so you can compare. Files you did not touch are updated.
- Your home folder, disks, computer name, keyboard and time zone are not touched. Settings already saved in your home folder (panel, wallpaper) do not change.
- The version number and the boot menu entries ("Maginat 0.1.4") change.
- Firmware, Secure Boot keys and the encrypted-disk boot image are updated with separate packages.
- **Undo the last update** works here too. A restart is needed.

## Flatpak apps

The **Maginat Store** uses Flathub. The icons of Flatpak apps are converted automatically, so they display correctly.
