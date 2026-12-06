# Download Maginat and verify the file

[Italiano](IT-Download) · **English** · [Español](ES-Descarga)

## Requirements

| | Minimum | Recommended |
|---|---|---|
| Processor | x86-64-v2 (about 2009 or newer) | any recent PC |
| RAM | 2 GB | 4 GB |
| Disk to install on | 20 GB | 40 GB or more |
| USB stick | 4 GB | – |

It works with both BIOS and UEFI (also with Secure Boot, see [Secure Boot](EN-Secure-Boot)).

## Release files

From the [Releases](https://github.com/Aleps31/Maginat/releases) page download:

| File | What it is for |
|---|---|
| `maginat-0.1.4.iso` | live session and installer (about 1.64 GB) |
| `SHA256SUMS` | checksums to verify the ISO |
| `maginat-0.1.4-sources.tar` | sources of new or changed packages and the kernel configuration |
| `maginat-sviluppo-0.1.4.tar.xz` | development tools, downloaded by the Store: you do not need to download it by hand and it must not be renamed |

## Verify the ISO

Put `maginat-0.1.4.iso` and `SHA256SUMS` in the same folder and run:

```
sha256sum -c SHA256SUMS
```

The SHA-256 of the 0.1.4 ISO is `e255892be352e74fd0cdebd65c6e1ff206c6a789b81ccf21cbcd1369f96ccb33`.

It must print `OK`. If it prints `FAILED`, download the file again.

## Write the ISO to a USB stick

You need a tool that writes the ISO as it is (not one that just copies the file):

- Linux: `sudo dd if=maginat-0.1.4.iso of=/dev/sdX bs=4M status=progress conv=fsync` (replace `sdX` with your stick, checking with `lsblk`: picking the wrong disk erases its data)
- Windows and macOS: balenaEtcher; with Rufus choose **DD Image** mode

The USB stick is erased.

## Live session

Boot from the stick (usually F12, F10, Esc or F2 at power-on, depending on the PC). The user is `utente` and the password is `maginat`: it is only needed to unlock the screen. The language (Italian, English, Spanish) is chosen on the first screen.

Boot menu:

1. **Maginat 0.1.4**: normal start
2. **With persistence**: keeps your files on the stick (`sudo maginat-persistenza`)
3. **Safe graphics**: for screens that stay black
4. **Compatibility**: extra options for old or unusual hardware
5. **Firmware settings**: opens the UEFI setup (UEFI only)

With Secure Boot on, the first time you must enroll the key: see [Secure Boot](EN-Secure-Boot).
