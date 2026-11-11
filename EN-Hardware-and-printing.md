# Hardware, Wi-Fi, printing and scanning

[Italiano](IT-Hardware-e-stampa) · **English** · [Español](ES-Hardware-e-impresion)

## Wi-Fi, Bluetooth, audio

Wi-Fi, Bluetooth, audio and power management are included. The firewall is on by default.

- Some older Broadcom Wi-Fi cards need non-redistributable firmware (b43): Maginat warns you when the firmware is missing and offers the **Broadcom Wi-Fi firmware** utility (Applications menu) that downloads and installs it: you need another Internet connection (Ethernet or phone USB tethering).
- The older Broadcom drivers b43 and brcmsmac are included.

## Not supported yet (planned for 0.1.4)

- proprietary **NVIDIA** drivers;
- Broadcom **wl** Wi-Fi;
- **fingerprint** readers.

With Secure Boot and kernel lockdown, unsigned modules do not load: that is why these drivers will arrive as signed packages.

## Printing and scanning

- **driverless** printers and scanners (USB and network);
- **HPLIP** (printing only), **brlaser** (Brother) and **splix** (Samsung, Xerox, Dell, Lexmark, Toshiba);
- some HP printers need a proprietary plug-in that cannot be redistributed: use the **HP printer plug-in** utility (Applications menu), which downloads it from HP, checks its signature, shows you HP's license and installs it. It needs an Internet connection and has not yet been tested with a real HP printer.

## Black screen at start

Choose **Safe graphics** in the boot menu, or **Compatibility**.
