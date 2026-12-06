# Frequently asked questions

[Italiano](IT-FAQ) · **English** · [Español](ES-FAQ)

**Is Maginat based on another distribution?**
No. It is built from scratch following Linux From Scratch 12.4 (SysV init, no systemd), with the Xfce desktop.

**Can I use it every day?**
It is a young project under development. Always keep a backup of your data.

**What is the live session password?**
User `utente`, password `maginat` (only needed to unlock the screen).

**A blue screen appears at start: is that normal?**
Yes, with Secure Boot on it is the key enrollment: see [Secure Boot](EN-Secure-Boot).

**Can I install it next to Windows?**
Yes, with *Free space* mode: see [Dual boot](EN-Dual-boot). Free up space first and, with BitLocker, suspend it.

**Can I encrypt the disk?**
Yes, in every mode: see [Disk encryption](EN-Disk-encryption). You get a recovery key; if you lose both the password and the key the data cannot be recovered.

**Does Maginat shrink partitions?**
No.

**How do I update?**
With Aggiorna Maginat: see [Updates](EN-Updates).

**Can I carry it on a USB stick?**
Yes: the *Portable USB* mode installs a system on USB that boots on any PC (BIOS and UEFI).

**How much RAM does it use?**
At idle under 600 MB on a real laptop (live session).

**Does it work with NVIDIA, Broadcom wl Wi-Fi or fingerprint readers?**
Broadcom wl Wi-Fi and fingerprint readers: yes, both are included but **off by default** (see [Hardware](EN-Hardware-and-printing)). NVIDIA: only the free nouveau driver for now; the proprietary driver is planned for a future version.

**Where are the sources?**
See [Sources and licenses](EN-Sources-and-licenses).
