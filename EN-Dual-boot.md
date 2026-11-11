# Dual boot: Maginat next to another system

[Italiano](IT-Dual-boot) · **English** · [Español](ES-Arranque-dual)

The **Free space** mode installs Maginat in the unallocated space of a disk, without touching existing partitions. Maginat only adds partitions and puts the other systems it finds (for example Windows) in its own boot menu.

## Before you start

1. **Back up your important data.** Any change to the partition table carries a risk.
2. **Free up space** from the other system: you need at least **12 GiB** unallocated on one disk (better 20 GB or more, since the system takes about 4.1 GB and you need room for your files). Maginat does not shrink partitions: do it from Windows with *Disk Management* (*Shrink Volume*), or from a live session with a partitioning tool. If no disk has enough free space, the installer tells you and stops without changing anything.
3. **BitLocker:** if Windows uses BitLocker or device encryption, **suspend it first** and keep the recovery key at hand.
4. **Turn off Windows fast startup** and hibernation, if enabled, to avoid partitions left in a "dirty" state.

## After installing

- At start the GRUB menu shows Maginat and the other systems found.
- On UEFI, Maginat registers its own entry in the firmware; if the PC starts Windows again, choose Maginat from the firmware boot menu (usually F12).
- With Secure Boot on, the key must be enrolled: see [Secure Boot](EN-Secure-Boot).

## Does your disk already have another Linux?

It is added to the boot menu like the others.
