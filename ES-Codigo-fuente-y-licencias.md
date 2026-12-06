# Código fuente, licencias y construcción

[Italiano](IT-Sorgenti-e-licenze) · [English](EN-Sources-and-licenses) · **Español**

## Licencia

El código original de Maginat está bajo **GPL-2.0** (véase `LICENSE` en el repositorio). Cada paquete incluido conserva su **propia licencia**: la lista completa, con los textos, está en el sistema (`LICENZE.txt`, `/usr/share/licenses`).

## Código fuente

- Los scripts de construcción y la configuración están en el [repositorio](https://github.com/Aleps31/Maginat), en las carpetas `build/`, `system/` y en las de cada versión (`0.1.1/`, `0.1.2/`, `0.1.3/`, `0.1.4/`: scripts en `build/`, archivos en `overlay/`).
- Los archivos de fuentes se adjuntan a cada versión: las fuentes base en la versión 0.1, los paquetes más recientes en las siguientes. Para la 0.1.4 es `maginat-0.1.4-sources.tar` (incluye la configuración del kernel).
- En el sistema, `SOURCE-CODE.txt` explica dónde encontrar las fuentes de cada paquete.
- Los binarios oficiales (por ejemplo Mullvad Browser, LibreOffice, Tutanota) provienen de los proyectos originales.

## Notas

Maginat no está afiliada a los proyectos que incluye.

Creada por Aleps31: el autor construyó la base LFS y diseñó e integró el sistema; el código Python, C y shell se escribió y corrigió junto con Claude (Anthropic).
