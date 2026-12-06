# Informar de un problema

[Italiano](IT-Segnalare-un-problema) · [English](EN-Reporting-a-problem) · **Español**

Abre una incidencia en [Issues](https://github.com/Aleps31/Maginat/issues), o escribe en [Discussions](https://github.com/Aleps31/Maginat/discussions) si no estás seguro de que sea un error.

## Qué escribir

- versión de Maginat (por ejemplo 0.1.4) y si usas la sesión en vivo o el sistema instalado;
- modelo del ordenador;
- BIOS o UEFI, Secure Boot activado o no;
- qué querías hacer, qué pasó y qué esperabas;
- si ocurre siempre o solo a veces.

## Información útil (desde un terminal)

```
uname -r
lspci -nn
lsusb
```

Para problemas de arranque o de controladores:

```
sudo dmesg
```

Si el texto es largo, adjúntalo como archivo. **No pegues contraseñas ni claves.**

## Problemas de instalación

Indica qué modo elegiste (disco completo, espacio libre, etc.), si activaste el cifrado y qué otros sistemas había en el disco.
