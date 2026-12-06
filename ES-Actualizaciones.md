# Actualizaciones

[Italiano](IT-Aggiornamenti) · [English](EN-Updates) · **Español**

La aplicación **Aggiorna Maginat** (Actualizar Maginat) actualiza tanto las aplicaciones Flatpak como los paquetes del sistema.

## Paquetes del sistema

- Los paquetes, **kernel incluido**, llegan de un canal propio de Maginat y están **firmados** (Ed25519): la firma se verifica antes de instalar.
- Las actualizaciones de seguridad se mantienen dentro de la misma serie de versiones (solo correcciones).
- Tras actualizar el kernel, el **kernel anterior se conserva en el menú de arranque** como respaldo: si el nuevo no arranca, elige el anterior.
- **Deshacer la última actualización** permite volver atrás.
- Cuando hace falta, la aplicación te pide reiniciar.

## Comprobación automática

En el sistema instalado, una comprobación diaria busca actualizaciones nuevas y te avisa con una notificación (pide permiso una sola vez). En la sesión en vivo la comprobación está desactivada.

## Pasar a una nueva versión de Maginat

Cuando una versión nueva se publica como actualización, se pasa a ella desde **Aggiorna Maginat**, sin nueva ISO ni reinstalación. Maginat llega como paquete firmado, igual que las demás actualizaciones. La 0.1.4 no se distribuye así: para tenerla descarga la nueva ISO.

- Los ajustes del sistema que hayas **modificado** siguen siendo tuyos: la versión nueva del archivo se guarda al lado como `ARCHIVO.nuovo-VERSION` (por ejemplo `/etc/chrony.conf.nuovo-0.1.4`), para que puedas compararla. Los archivos que no tocaste se actualizan.
- Tu carpeta personal, los discos, el nombre del equipo, el teclado y la zona horaria no se tocan. Los ajustes ya guardados en tu carpeta (panel, fondo) no cambian.
- Cambian el número de versión y el nombre de las entradas del menú de arranque («Maginat 0.1.4»).
- El firmware, las claves de Secure Boot y la imagen de arranque del disco cifrado se actualizan con paquetes aparte.
- **Deshacer la última actualización** también funciona aquí. Hace falta reiniciar.

## Aplicaciones Flatpak

La **Tienda Maginat** usa Flathub. Los iconos de las aplicaciones Flatpak se convierten automáticamente, así que se ven correctamente.
