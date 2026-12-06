# Hardware, Wi-Fi, printing and scanning

[Italiano](IT-Hardware-e-stampa) · **English** · [Español](ES-Hardware-e-impresion)

## Wi-Fi, Bluetooth, audio

Wi-Fi, Bluetooth, audio and power management are included. The firewall is on by default.

- Some older Broadcom Wi-Fi cards need non-redistributable firmware (b43): Maginat warns you when the firmware is missing and offers the **Broadcom Wi-Fi firmware** utility (Applications menu) that downloads and installs it: you need another Internet connection (Ethernet or phone USB tethering).
- The older Broadcom drivers b43 and brcmsmac are included.

## Video, fingerprint readers and Broadcom wl

- **Video acceleration** (VA-API, VDPAU) and **Vulkan** are included (Mesa 25.1.8): Intel iHD driver (Broadwell and newer) and i965 (older Intel GPUs).
- **Fingerprint readers**: the **Fingerprint reader** utility (Applications menu) enrolls fingerprints. Fingerprint login is **off by default**.
- **Broadcom wl Wi-Fi** (proprietary driver): **off by default**. The **Broadcom Wi-Fi driver (wl)** utility (Applications menu) shows the license first and then enables it.
- **ASUS wired keyboards** work.

Not every device is covered: if yours does not work, tell us in the [Discussions](https://github.com/Aleps31/Maginat/discussions).

## Not supported yet

- proprietary **NVIDIA** drivers (only the free **nouveau** driver is available; the proprietary one is planned for a future version);
- **Intel IPU6** webcams.

With Secure Boot and kernel lockdown, unsigned modules do not load: a proprietary driver would have to arrive as a signed package.

## Printing and scanning

- **driverless** printers and scanners (USB and network);
- **HPLIP** (printing only), **brlaser** (Brother) and **splix** (Samsung, Xerox, Dell, Lexmark, Toshiba);
- **Epson** drivers (ESC/P-R: L, ET, XP, WF series and more), **foo2zjs** (HP LaserJet 1018, 1020, P1102 and others, Dell, Konica Minolta, Kyocera) and about **4300 Foomatic profiles** (HP, Canon, Brother, Samsung, Lexmark, Ricoh and many more);
- the **Printers** window (Applications menu) tries driverless first and, for USB or non-IPP printers, lets you choose the driver (the first one in the list is usually the best; "Show all drivers" opens the full list with search);
- some HP LaserJet models (1000, 1005, 1018, 1020, P1005-P1008, P1505) need a non-free firmware file that Maginat does not contain: with Internet on, as root, `getweb 1018` (or your model) downloads it and it is loaded automatically at every power-on. The P1102 does not need it;
- not included: the closed drivers from Canon (CNijFilter, UFR II), Brother (brscan) and newer Samsung models; they often work over the network without a driver.
- some HP printers need a proprietary plug-in that cannot be redistributed: use the **HP printer plug-in** utility (Applications menu), which downloads it from HP, checks its signature, shows you HP's license and installs it. It needs an Internet connection and has not yet been tested with a real HP printer.

## Black screen at start

Choose **Safe graphics** in the boot menu, or **Compatibility**.
