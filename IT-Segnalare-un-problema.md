# Segnalare un problema

**Italiano** · [English](EN-Reporting-a-problem) · [Español](ES-Informar-de-un-problema)

Apri una segnalazione nelle [Issues](https://github.com/Aleps31/Maginat/issues), oppure scrivi nelle [Discussions](https://github.com/Aleps31/Maginat/discussions) se non sei sicuro che sia un errore.

## Cosa scrivere

- versione di Maginat (per esempio 0.1.4) e se usi la sessione live o il sistema installato;
- modello del computer;
- BIOS o UEFI, Secure Boot attivo o no;
- cosa volevi fare, cosa è successo e cosa ti aspettavi;
- se si ripete sempre o solo a volte.

## Informazioni utili (da un terminale)

```
uname -r
lspci -nn
lsusb
```

Per problemi all'avvio o di driver:

```
sudo dmesg
```

Se il testo è lungo, allegalo come file. **Non incollare password o chiavi.**

## Problemi di installazione

Indica la modalità scelta (intero disco, spazio libero, ecc.), se hai attivato la cifratura e che altri sistemi c'erano sul disco.
