# Sorgenti, licenze e costruzione

**Italiano** · [English](EN-Sources-and-licenses) · [Español](ES-Codigo-fuente-y-licencias)

## Licenza

Il codice originale di Maginat è sotto **GPL-2.0** (vedi `LICENSE` nel repository). Ogni pacchetto incluso mantiene la **propria licenza**: l'elenco completo, con i testi, è nel sistema (`LICENZE.txt`, `/usr/share/licenses`).

## Codice sorgente

- Gli script di costruzione e la configurazione sono nel [repository](https://github.com/Aleps31/Maginat), nelle cartelle `build/`, `system/` e in quelle di ogni versione (`0.1.1/`, `0.1.2/`, `0.1.3/`, `0.1.4/`: script in `build/`, file in `overlay/`).
- Gli archivi dei sorgenti sono allegati a ogni release: i sorgenti di base nella release 0.1, i pacchetti più recenti in quelle successive. Per la 0.1.4 è `maginat-0.1.4-sources.tar` (include la configurazione del kernel).
- Nel sistema, `SOURCE-CODE.txt` spiega dove trovare i sorgenti di ogni pacchetto.
- I binari ufficiali (per esempio Mullvad Browser, LibreOffice, Tutanota) provengono dai progetti originali.

## Note

Maginat non è affiliata ai progetti che include.

Creata da Aleps31: l'autore ha costruito la base LFS e ha progettato e integrato il sistema; il codice Python, C e shell è stato scritto e corretto insieme a Claude (Anthropic).
