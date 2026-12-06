# Hardware, Wi-Fi, impresión y escaneo

[Italiano](IT-Hardware-e-stampa) · [English](EN-Hardware-and-printing) · **Español**

## Wi-Fi, Bluetooth, audio

Wi-Fi, Bluetooth, audio y gestión de energía están incluidos. El cortafuegos está activado por defecto.

- Algunas tarjetas Wi-Fi Broadcom más antiguas necesitan un firmware no redistribuible (b43): Maginat avisa cuando falta el firmware y ofrece la utilidad **Firmware Wi-Fi Broadcom** (menú Aplicaciones) que lo descarga e instala: hace falta otra conexión a Internet (Ethernet o conexión compartida por USB del teléfono).
- Se incluyen los controladores Broadcom más antiguos b43 y brcmsmac.

## Vídeo, lectores de huellas y Wi-Fi Broadcom wl

- **Aceleración de vídeo** (VA-API, VDPAU) y **Vulkan** incluidos (Mesa 25.1.8): controlador Intel iHD (de Broadwell en adelante) e i965 (GPU Intel más antiguas).
- **Lectores de huellas**: la utilidad **Lector de huellas** (menú Aplicaciones) registra las huellas. El inicio de sesión con huella está **desactivado por defecto**.
- **Wi-Fi Broadcom wl** (controlador propietario): **desactivado por defecto**. La utilidad **Controlador Wi-Fi Broadcom (wl)** (menú Aplicaciones) muestra primero la licencia y después lo activa.
- Los **teclados con cable de ASUS** funcionan.

No todos los dispositivos están cubiertos: si el tuyo no funciona, cuéntanoslo en las [Discussions](https://github.com/Aleps31/Maginat/discussions).

## Todavía sin soporte

- controladores propietarios de **NVIDIA** (solo está el controlador libre **nouveau**; el propietario está previsto para una versión futura);
- webcams **Intel IPU6**.

Con Secure Boot y el lockdown del kernel, los módulos sin firmar no se cargan: un controlador propietario tendría que llegar como paquete firmado.

## Impresión y escaneo

- impresoras y escáneres **sin controlador** (USB y red);
- **HPLIP** (solo impresión), **brlaser** (Brother) y **splix** (Samsung, Xerox, Dell, Lexmark, Toshiba);
- controladores **Epson** (ESC/P-R: series L, ET, XP, WF y otras), **foo2zjs** (HP LaserJet 1018, 1020, P1102 y otras, Dell, Konica Minolta, Kyocera) y unos **4300 perfiles Foomatic** (HP, Canon, Brother, Samsung, Lexmark, Ricoh y muchas más);
- la ventana **Impresoras** (menú Aplicaciones) prueba primero sin controlador y, para impresoras USB o sin IPP, te deja elegir el controlador (el primero de la lista suele ser el mejor; "Mostrar todos los controladores" abre la lista completa con búsqueda);
- algunos modelos HP LaserJet (1000, 1005, 1018, 1020, P1005-P1008, P1505) necesitan un archivo de firmware no libre que Maginat no incluye: con Internet, como root, `getweb 1018` (o tu modelo) lo descarga y se carga solo en cada encendido. La P1102 no lo necesita;
- no incluidos: los controladores cerrados de Canon (CNijFilter, UFR II), Brother (brscan) y de las Samsung más recientes; a menudo funcionan en red sin controlador.
- algunas impresoras HP necesitan un complemento propietario que no se puede redistribuir: usa la utilidad **Complemento de impresoras HP** (menú Aplicaciones), que lo descarga de HP, comprueba su firma, te muestra la licencia de HP y lo instala. Hace falta Internet y aún no se ha probado con una impresora HP real.

## Pantalla negra al arrancar

Elige **Gráficos seguros** en el menú de arranque, o **Compatibilidad**.
