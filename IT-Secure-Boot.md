# Secure Boot

**Italiano** · [English](EN-Secure-Boot) · [Español](ES-Secure-Boot)

Maginat parte con il Secure Boot attivo: usa shim e GRUB firmati (da Ubuntu 24.04) e un kernel firmato con la **chiave di Maginat**. Poiché la chiave non è nei firmware dei PC, va registrata **una volta per computer**. Resta nel firmware e vale anche per il sistema installato.

## Prima registrazione

1. Avvia la ISO. Un messaggio spiega cosa succede, poi compare una **schermata blu (MokManager)**: premi un tasto entro 10 secondi.
2. Scegli **Enroll key from disk**, seleziona `maginat-sb.cer`, poi **Continue**, **Yes**, **Reboot**.
3. Avvia di nuovo la ISO: ora parte normalmente.

## Alternative

- provare Maginat in una macchina virtuale;
- disattivare il Secure Boot nelle impostazioni del firmware.

## Attenzione con BitLocker

Se il PC usa **BitLocker** o la cifratura del dispositivo di Windows, cambiare le impostazioni del Secure Boot può far chiedere la chiave di ripristino al prossimo avvio di Windows. Tienila a portata di mano, oppure scegli la registrazione della chiave (la prima opzione) senza toccare le impostazioni.

## Cosa cambia con il lockdown

Il kernel gira in modalità **lockdown**. Di conseguenza:

- i moduli non firmati non si caricano (per esempio i driver NVIDIA proprietari o i moduli host di VirtualBox);
- l'ibernazione non è disponibile.

## Installazione portatile

Anche la chiavetta portatile con Secure Boot richiede la registrazione della chiave sul computer in cui la usi.
