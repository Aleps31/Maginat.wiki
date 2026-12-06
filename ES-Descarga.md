# Descargar Maginat y verificar el archivo

[Italiano](IT-Download) · [English](EN-Download) · **Español**

## Requisitos

| | Mínimo | Recomendado |
|---|---|---|
| Procesador | x86-64-v2 (de 2009 aproximadamente o más reciente) | cualquier PC reciente |
| RAM | 2 GB | 4 GB |
| Disco para instalar | 20 GB | 40 GB o más |
| Memoria USB | 4 GB | – |

Funciona tanto con BIOS como con UEFI (también con Secure Boot, véase [Secure Boot](ES-Secure-Boot)).

## Archivos de la versión

En la página de [Releases](https://github.com/Aleps31/Maginat/releases) descarga:

| Archivo | Para qué sirve |
|---|---|
| `maginat-0.1.4.iso` | sesión en vivo e instalador (unos 1,64 GB) |
| `SHA256SUMS` | sumas de verificación para comprobar la ISO |
| `maginat-0.1.4-sources.tar` | fuentes de los paquetes nuevos o cambiados y configuración del kernel |
| `maginat-sviluppo-0.1.4.tar.xz` | herramientas de desarrollo, que descarga la Tienda: no hace falta bajarlo a mano y no se debe renombrar |

## Verificar la ISO

Pon `maginat-0.1.4.iso` y `SHA256SUMS` en la misma carpeta y ejecuta:

```
sha256sum -c SHA256SUMS
```

El SHA-256 de la ISO 0.1.4 es `e255892be352e74fd0cdebd65c6e1ff206c6a789b81ccf21cbcd1369f96ccb33`.

Debe mostrar `OK`. Si muestra `FALLÓ` (o `FAILED`), descarga el archivo de nuevo.

## Grabar la ISO en una memoria USB

Hace falta una herramienta que grabe la ISO tal cual (no que solo copie el archivo):

- Linux: `sudo dd if=maginat-0.1.4.iso of=/dev/sdX bs=4M status=progress conv=fsync` (sustituye `sdX` por tu memoria, comprobándolo con `lsblk`: elegir mal el disco borra sus datos)
- Windows y macOS: balenaEtcher; con Rufus elige el modo **Imagen DD**

La memoria USB se borra.

## Sesión en vivo

Arranca desde la memoria (normalmente F12, F10, Esc o F2 al encender, según el PC). El usuario es `utente` y la contraseña es `maginat`: solo sirve para desbloquear la pantalla. El idioma (italiano, inglés, español) se elige en la primera pantalla.

Menú de arranque:

1. **Maginat 0.1.4**: arranque normal
2. **Con persistencia**: conserva tus archivos en la memoria (`sudo maginat-persistenza`)
3. **Gráficos seguros**: para pantallas que se quedan negras
4. **Compatibilidad**: opciones extra para hardware antiguo o particular
5. **Configuración del firmware**: abre la configuración UEFI (solo UEFI)

Con Secure Boot activado, la primera vez hay que registrar la clave: véase [Secure Boot](ES-Secure-Boot).
