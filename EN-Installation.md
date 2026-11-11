# Installing Maginat

[Italiano](IT-Installazione) · **English** · [Español](ES-Instalacion)

From the live session open the **Install Maginat** icon on the desktop. The graphical installer works on both BIOS and UEFI and shows a real progress bar.

> Back up your important data before installing. The software is young: do not use it on machines holding data without a backup.

## The four modes

| | Mode | What it does | Encryption |
|---|---|---|---|
| 1 | **Whole disk** | erases the chosen disk and uses all of it | optional |
| 2 | **Existing partition** | installs into a partition you have already prepared (the others are kept) | optional (needs a partition for `/boot`) |
| 3 | **Portable USB** | installs onto a USB stick that boots on any PC (BIOS and UEFI) | optional |
| 4 | **Free space** | uses the free space of a disk, nothing is erased (dual boot) | optional |
| 5 | **Shrink a partition** *(experimental)* | shrinks a Windows (NTFS) or Linux (ext2/3/4) partition to make room, then installs as in mode 4 | optional |

- *Free space* mode only adds partitions and needs at least **12 GiB** free on one disk: see [Dual boot](EN-Dual-boot).
- Encryption (LUKS2) is explained in [Disk encryption](EN-Disk-encryption).
- *Shrink a partition* mode is **experimental**: it keeps the partition's files, but a power cut or an error can still lose data. **Back up first.** See [Dual boot](EN-Dual-boot).

## The guided steps

The interface language is already chosen on the first screen at boot. Then the installer asks, in order:

1. **Welcome**: press *Next*.
2. **Keyboard and time zone**: one of 27 layouts (US, UK, Italian, German, French, Spanish, Portuguese from Portugal and Brazil, Dutch, Belgian, Swiss, Swedish, Norwegian, Danish, Finnish, Icelandic, Irish, Polish, Czech, Slovak, Hungarian, Croatian, Slovenian, Estonian, Turkish, Canadian French, Japanese), and time zone.
3. **How do you want to install**: one of the four modes; then, depending on the mode, choose the disk or partition.
4. **Disk encryption** (every mode): tick *Encrypt the disk* and choose the disk password, at least 8 characters and without the `|` character. In *Existing partition* mode you also choose the partition for `/boot` (at least 512 MiB, it will be erased). Then the **recovery key** is shown: write it down and tick the confirmation.
5. **Who are you**: user name (lowercase, no spaces), computer name, password (at least 4 characters) entered twice.
6. **Confirmation**: a warning says what will be erased (or that nothing will be erased, in free space mode). Only then does the installation start.
7. **Installation**: progress bar. At the end choose *Restart now* or *Stay in the live session*.
8. Restart and remove the USB stick.

## After installing

- The system takes about **4.1 GB**.
- With Secure Boot on, the first start from the disk may require enrolling the key: see [Secure Boot](EN-Secure-Boot).
- Other systems found on the disk are added to the boot menu.
- **Passwords** typed before the system starts (the disk password) use the layout chosen during installation; with a keyboard that is not in the list, choose US and type it as on an American keyboard. The disk password can only contain letters without accents, digits and common symbols.
