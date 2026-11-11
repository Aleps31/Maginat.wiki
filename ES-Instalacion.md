# Instalar Maginat

[Italiano](IT-Installazione) · [English](EN-Installation) · **Español**

Desde la sesión en vivo abre el icono **Instalar Maginat** del escritorio. El instalador gráfico funciona con BIOS y con UEFI y muestra una barra de progreso real.

> Haz una copia de seguridad de tus datos importantes antes de instalar. El software es joven: no lo uses en máquinas con datos sin copia de seguridad.

## Los cuatro modos

| | Modo | Qué hace | Cifrado |
|---|---|---|---|
| 1 | **Disco completo** | borra el disco elegido y lo usa entero | opcional |
| 2 | **Partición existente** | instala en una partición que ya has preparado (las demás se conservan) | opcional (hace falta una partición para `/boot`) |
| 3 | **USB portátil** | instala en una memoria USB que arranca en cualquier PC (BIOS y UEFI) | opcional |
| 4 | **Espacio libre** | usa el espacio libre de un disco, sin borrar nada (arranque dual) | opcional |
| 5 | **Reducir una partición** *(experimental)* | reduce una partición Windows (NTFS) o Linux (ext2/3/4) para hacer espacio y luego instala como en el modo 4 | opcional |

- El modo *espacio libre* solo añade particiones y necesita al menos **12 GiB** libres en un disco: véase [Arranque dual](ES-Arranque-dual).
- El cifrado (LUKS2) se explica en [Cifrado de disco](ES-Cifrado-de-disco).
- El modo *Reducir una partición* es **experimental**: conserva los archivos de la partición, pero un corte de luz o un error aún pueden causar pérdida de datos. **Haz antes una copia de seguridad.** Véase [Arranque dual](ES-Arranque-dual).

## Los pasos guiados

El idioma de la interfaz ya se elige en la primera pantalla del arranque. Después el instalador pregunta, por orden:

1. **Bienvenida**: pulsa *Siguiente*.
2. **Teclado y zona horaria**: una de las 27 distribuciones (US, UK, italiana, alemana, francesa, española, portuguesa de Portugal y de Brasil, neerlandesa, belga, suiza, sueca, noruega, danesa, finlandesa, islandesa, irlandesa, polaca, checa, eslovaca, húngara, croata, eslovena, estonia, turca, francesa de Canadá, japonesa) y zona horaria.
3. **Cómo quieres instalar**: uno de los cuatro modos; después, según el modo, elige el disco o la partición.
4. **Cifrado del disco** (todos los modos): marca *Cifrar el disco* y elige la contraseña del disco, de al menos 8 caracteres y sin el carácter `|`. En el modo *Partición existente* eliges también la partición para `/boot` (al menos 512 MiB, se borrará). Después aparece la **clave de recuperación**: anótala y marca la confirmación.
5. **Quién eres**: nombre de usuario (minúsculas, sin espacios), nombre del equipo y contraseña (al menos 4 caracteres) escrita dos veces.
6. **Confirmación**: un aviso dice lo que se borrará (o que no se borrará nada, en el modo espacio libre). Solo entonces empieza la instalación.
7. **Instalación**: barra de progreso. Al final elige *Reiniciar ahora* o *Quedarse en la sesión en vivo*.
8. Reinicia y quita la memoria USB.

## Después de instalar

- El sistema ocupa unos **4,1 GB**.
- Con Secure Boot activado, el primer arranque desde el disco puede requerir registrar la clave: véase [Secure Boot](ES-Secure-Boot).
- Los demás sistemas encontrados en el disco se añaden al menú de arranque.
- Las **contraseñas** que se escriben antes de que arranque el sistema (la del disco) usan la distribución elegida durante la instalación; con un teclado que no esté en la lista, elige US y escríbela como en un teclado americano. La contraseña del disco solo puede contener letras sin acentos, dígitos y símbolos comunes.
