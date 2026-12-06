# Reporting a problem

[Italiano](IT-Segnalare-un-problema) · **English** · [Español](ES-Informar-de-un-problema)

Open an issue in [Issues](https://github.com/Aleps31/Maginat/issues), or write in [Discussions](https://github.com/Aleps31/Maginat/discussions) if you are not sure it is a bug.

## What to write

- Maginat version (for example 0.1.4) and whether you use the live session or the installed system;
- computer model;
- BIOS or UEFI, Secure Boot on or off;
- what you wanted to do, what happened and what you expected;
- whether it always happens or only sometimes.

## Useful information (from a terminal)

```
uname -r
lspci -nn
lsusb
```

For boot or driver problems:

```
sudo dmesg
```

If the text is long, attach it as a file. **Do not paste passwords or keys.**

## Installation problems

Say which mode you chose (whole disk, free space, etc.), whether you turned encryption on and what other systems were on the disk.
