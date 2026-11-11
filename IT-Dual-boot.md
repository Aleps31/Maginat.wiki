# Dual boot: Maginat accanto a un altro sistema

**Italiano** · [English](EN-Dual-boot) · [Español](ES-Arranque-dual)

La modalità **Spazio libero** installa Maginat nello spazio non assegnato di un disco, senza toccare le partizioni esistenti. Maginat aggiunge soltanto partizioni e inserisce gli altri sistemi trovati (per esempio Windows) nel proprio menu di avvio.

## Prima di cominciare

1. **Fai una copia dei dati importanti.** Qualsiasi modifica alla tabella delle partizioni comporta un rischio.
2. **Libera dello spazio** dall'altro sistema: servono almeno **12 GiB** non assegnati su un disco (meglio 20 GB o più, perché il sistema occupa circa 4,1 GB e ti serve spazio per i tuoi file). Puoi farlo da Windows con *Gestione disco* (*Riduci volume*), oppure lasciar fare a Maginat con l'opzione 5 (vedi sotto). Se nessun disco ha abbastanza spazio libero, l'installatore te lo dice e si ferma senza modificare nulla.
3. **BitLocker:** se Windows usa BitLocker o la cifratura del dispositivo, **sospendilo prima** e tieni a portata di mano la chiave di ripristino.
4. **Disattiva l'avvio veloce** di Windows e l'ibernazione, se attivi, per evitare partizioni lasciate in uno stato "sporco".

## Lascia che Maginat riduca la partizione *(sperimentale)*

Con l'opzione **5) Fai spazio riducendo una partizione** l'installatore rimpicciolisce per te una partizione **NTFS** (Windows) o **ext2/3/4** (Linux) e usa lo spazio ottenuto, da **12 GiB** in su. I file della partizione restano dove sono.

- **Fai prima una copia dei dati importanti**: un'interruzione di corrente o un errore possono comunque far perdere dati.
- Dentro la partizione ridotta restano liberi almeno 5 GiB; il programma ti propone il massimo possibile.
- Maginat **rifiuta** (e ti spiega perché) se: Windows è in ibernazione o usa l'avvio rapido, il file system non è pulito o ha errori, la partizione è cifrata con BitLocker, è una partizione logica di un disco MBR. In Windows usa *Riavvia* invece di *Arresta*, oppure disattiva l'avvio rapido, poi spegni del tutto.
- Al primo avvio successivo Windows controllerà il disco: è normale.
- La riduzione parte solo dopo tutte le conferme (password, utente, avviso finale): se annulli prima, non viene toccato nulla.

## Dopo l'installazione

- All'avvio compare il menu di GRUB con Maginat e gli altri sistemi trovati.
- In UEFI, Maginat si registra nel firmware con una propria voce; se il PC riparte da Windows, scegli Maginat dal menu di avvio del firmware (di solito F12).
- Con il Secure Boot attivo serve la registrazione della chiave: vedi [Secure Boot](IT-Secure-Boot).

## Il tuo disco ha già un altro sistema Linux?

Viene aggiunto al menu di avvio come gli altri.
