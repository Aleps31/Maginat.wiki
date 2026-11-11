# Arranque dual: Maginat junto a otro sistema

[Italiano](IT-Dual-boot) · [English](EN-Dual-boot) · **Español**

El modo **Espacio libre** instala Maginat en el espacio sin asignar de un disco, sin tocar las particiones existentes. Maginat solo añade particiones y pone los demás sistemas que encuentra (por ejemplo Windows) en su propio menú de arranque.

## Antes de empezar

1. **Haz una copia de seguridad de tus datos importantes.** Cualquier cambio en la tabla de particiones conlleva un riesgo.
2. **Libera espacio** del otro sistema: necesitas al menos **12 GiB** sin asignar en un disco (mejor 20 GB o más, porque el sistema ocupa unos 4,1 GB y necesitas sitio para tus archivos). Maginat no reduce particiones: hazlo desde Windows con la *Administración de discos* (*Reducir volumen*) o desde una sesión en vivo con un programa de particiones. Si ningún disco tiene espacio libre suficiente, el instalador te lo dice y se detiene sin cambiar nada.
3. **BitLocker:** si Windows usa BitLocker o el cifrado de dispositivo, **suspéndelo antes** y ten a mano la clave de recuperación.
4. **Desactiva el inicio rápido de Windows** y la hibernación, si están activados, para evitar particiones en estado «sucio».

## Después de instalar

- Al arrancar aparece el menú de GRUB con Maginat y los demás sistemas encontrados.
- En UEFI, Maginat registra su propia entrada en el firmware; si el PC vuelve a arrancar Windows, elige Maginat en el menú de arranque del firmware (normalmente F12).
- Con Secure Boot activado hay que registrar la clave: véase [Secure Boot](ES-Secure-Boot).

## ¿Tu disco ya tiene otro Linux?

Se añade al menú de arranque como los demás.
