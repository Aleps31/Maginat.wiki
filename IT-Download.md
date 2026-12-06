# Scaricare Maginat e verificare il file

**Italiano** · [English](EN-Download) · [Español](ES-Descarga)

## Requisiti

| | Minimo | Consigliato |
|---|---|---|
| Processore | x86-64-v2 (circa 2009 o più recente) | qualsiasi PC recente |
| RAM | 2 GB | 4 GB |
| Disco per installare | 20 GB | 40 GB o più |
| Chiavetta USB | 4 GB | – |

Funziona sia con BIOS sia con UEFI (anche con Secure Boot, vedi [Secure Boot](IT-Secure-Boot)).

## File della release

Dalla pagina [Releases](https://github.com/Aleps31/Maginat/releases) scarica:

| File | A cosa serve |
|---|---|
| `maginat-0.1.4.iso` | sessione live e installatore (circa 1,64 GB) |
| `SHA256SUMS` | checksum per verificare la ISO |
| `maginat-0.1.4-sources.tar` | sorgenti dei pacchetti nuovi o cambiati e configurazione del kernel |
| `maginat-sviluppo-0.1.4.tar.xz` | strumenti di sviluppo, scaricati dal Negozio: non serve scaricarlo a mano e non va rinominato |

## Verificare la ISO

Metti `maginat-0.1.4.iso` e `SHA256SUMS` nella stessa cartella e lancia:

```
sha256sum -c SHA256SUMS
```

Lo SHA-256 della ISO 0.1.4 è `e255892be352e74fd0cdebd65c6e1ff206c6a789b81ccf21cbcd1369f96ccb33`.

Deve comparire `OK`. Se compare `FALLITO`, scarica di nuovo il file.

## Scrivere la ISO su una chiavetta

Serve uno strumento che scriva la ISO così com'è (non che copi il file):

- Linux: `sudo dd if=maginat-0.1.4.iso of=/dev/sdX bs=4M status=progress conv=fsync` (sostituisci `sdX` con la chiavetta, controllando con `lsblk`: sbagliare disco cancella i suoi dati)
- Windows e macOS: balenaEtcher; con Rufus scegli la modalità **Immagine DD**

La chiavetta viene cancellata.

## Sessione live

Avvia dalla chiavetta (di solito F12, F10, Esc o F2 all'accensione, dipende dal PC). L'utente è `utente` e la password è `maginat`: serve solo per sbloccare lo schermo. La lingua (italiano, inglese, spagnolo) si sceglie nella prima schermata.

Menu di avvio:

1. **Maginat 0.1.4**: avvio normale
2. **Con persistenza**: conserva i file sulla chiavetta (`sudo maginat-persistenza`)
3. **Grafica sicura**: per gli schermi che restano neri
4. **Compatibilità**: opzioni in più per hardware vecchio o particolare
5. **Impostazioni del firmware**: apre il setup UEFI (solo UEFI)

Con il Secure Boot attivo, la prima volta devi registrare la chiave: vedi [Secure Boot](IT-Secure-Boot).
