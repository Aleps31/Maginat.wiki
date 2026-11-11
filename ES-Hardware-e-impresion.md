# Hardware, Wi-Fi, impresión y escaneo

[Italiano](IT-Hardware-e-stampa) · [English](EN-Hardware-and-printing) · **Español**

## Wi-Fi, Bluetooth, audio

Wi-Fi, Bluetooth, audio y gestión de energía están incluidos. El cortafuegos está activado por defecto.

- Algunas tarjetas Wi-Fi Broadcom más antiguas necesitan un firmware no redistribuible (b43): Maginat avisa cuando falta el firmware y ofrece la utilidad **Firmware Wi-Fi Broadcom** (menú Aplicaciones) que lo descarga e instala: hace falta otra conexión a Internet (Ethernet o conexión compartida por USB del teléfono).
- Se incluyen los controladores Broadcom más antiguos b43 y brcmsmac.

## Todavía sin soporte (previsto para la 0.1.4)

- controladores propietarios de **NVIDIA**;
- Wi-Fi Broadcom **wl**;
- lectores de **huellas digitales**.

Con Secure Boot y el lockdown del kernel, los módulos sin firmar no se cargan: por eso estos controladores llegarán como paquetes firmados.

## Impresión y escaneo

- impresoras y escáneres **sin controlador** (USB y red);
- **HPLIP** (solo impresión), **brlaser** (Brother) y **splix** (Samsung, Xerox, Dell, Lexmark, Toshiba);
- algunas impresoras HP necesitan un complemento propietario que no se puede redistribuir: usa la utilidad **Complemento de impresoras HP** (menú Aplicaciones), que lo descarga de HP, comprueba su firma, te muestra la licencia de HP y lo instala. Hace falta Internet y aún no se ha probado con una impresora HP real.

## Pantalla negra al arrancar

Elige **Gráficos seguros** en el menú de arranque, o **Compatibilidad**.
