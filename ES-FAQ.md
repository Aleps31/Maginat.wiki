# Preguntas frecuentes

[Italiano](IT-FAQ) · [English](EN-FAQ) · **Español**

**¿Maginat se basa en otra distribución?**
No. Está construida desde cero siguiendo Linux From Scratch 12.4 (init SysV, sin systemd), con el escritorio Xfce.

**¿Puedo usarla a diario?**
Es un proyecto joven y en desarrollo. Haz siempre una copia de seguridad de tus datos.

**¿Cuál es la contraseña de la sesión en vivo?**
Usuario `utente`, contraseña `maginat` (solo sirve para desbloquear la pantalla).

**Al arrancar aparece una pantalla azul: ¿es normal?**
Sí, con Secure Boot activado es el registro de la clave: véase [Secure Boot](ES-Secure-Boot).

**¿Puedo instalarla junto a Windows?**
Sí, con el modo *Espacio libre*: véase [Arranque dual](ES-Arranque-dual). Libera espacio antes (o prueba la opción 5, experimental, que reduce la partición por ti: haz antes una copia de seguridad) y, con BitLocker, suspéndelo.

**¿Puedo cifrar el disco?**
Sí, en todos los modos: véase [Cifrado de disco](ES-Cifrado-de-disco). Recibes una clave de recuperación; si pierdes la contraseña y la clave, los datos no se recuperan.

**¿Maginat reduce las particiones?**
No.

**¿Cómo actualizo?**
Con Aggiorna Maginat: véase [Actualizaciones](ES-Actualizaciones).

**¿Puedo llevarla en una memoria USB?**
Sí: el modo *USB portátil* instala en USB un sistema que arranca en cualquier PC (BIOS y UEFI).

**¿Cuánta RAM usa?**
En reposo, menos de 600 MB en un portátil real (sesión en vivo).

**¿Funciona con NVIDIA, Wi-Fi Broadcom wl o lectores de huellas?**
Wi-Fi Broadcom wl y lectores de huellas: sí, ambos están incluidos pero **desactivados por defecto** (véase [Hardware](ES-Hardware-e-impresion)). NVIDIA: por ahora solo el controlador libre nouveau; el propietario está previsto para una versión futura.

**¿Dónde están las fuentes?**
Véase [Código fuente y licencias](ES-Codigo-fuente-y-licencias).
