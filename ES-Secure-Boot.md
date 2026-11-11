# Secure Boot

[Italiano](IT-Secure-Boot) · [English](EN-Secure-Boot) · **Español**

Maginat arranca con Secure Boot activado: usa shim y GRUB firmados (por Ubuntu 24.04) y un kernel firmado con la **clave de Maginat**. Como la clave no está en el firmware de los PC, hay que registrarla **una vez por ordenador**. Queda en el firmware y vale también para el sistema instalado.

## Primer registro

1. Arranca la ISO. Un mensaje explica lo que pasa y después aparece una **pantalla azul (MokManager)**: pulsa una tecla en menos de 10 segundos.
2. Elige **Enroll key from disk**, selecciona `maginat-sb.cer` y luego **Continue**, **Yes**, **Reboot**.
3. Arranca la ISO otra vez: ahora inicia con normalidad.

## Alternativas

- probar Maginat en una máquina virtual;
- desactivar Secure Boot en la configuración del firmware.

## Cuidado con BitLocker

Si el PC usa **BitLocker** o el cifrado de dispositivo de Windows, cambiar los ajustes de Secure Boot puede hacer que Windows pida la clave de recuperación en el siguiente arranque. Ten la clave a mano o elige registrar la clave (la primera opción) sin tocar los ajustes.

## Qué cambia con el lockdown

El kernel funciona en modo **lockdown**. Por eso:

- los módulos sin firmar no se cargan (por ejemplo los controladores propietarios de NVIDIA o los módulos de host de VirtualBox);
- la hibernación no está disponible.

## Instalación portátil

La memoria USB portátil con Secure Boot también necesita que la clave esté registrada en cada ordenador donde la uses.
