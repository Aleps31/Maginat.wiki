# Aggiornamenti

**Italiano** · [English](EN-Updates) · [Español](ES-Actualizaciones)

L'app **Aggiorna Maginat** aggiorna sia le app Flatpak sia i pacchetti di sistema.

## Pacchetti di sistema

- I pacchetti, **kernel compreso**, arrivano da un canale proprio di Maginat e sono **firmati** (Ed25519): la firma viene verificata prima dell'installazione.
- Gli aggiornamenti di sicurezza riguardano la stessa serie di versioni (solo correzioni).
- Dopo un aggiornamento del kernel il **kernel precedente resta nel menu di avvio** come ripiego: se il nuovo non parte, scegli quello precedente.
- **Annulla l'ultimo aggiornamento** permette di tornare indietro.
- Quando serve, l'app chiede di riavviare.

## Controllo automatico

Nel sistema installato un controllo giornaliero cerca nuovi aggiornamenti e te lo segnala con una notifica (chiede il permesso una sola volta). Nella sessione live il controllo è disattivato.

## Passare a una nuova versione di Maginat

Quando una nuova versione viene pubblicata come aggiornamento, si passa da **Aggiorna Maginat** senza nuova ISO né reinstallazione. Maginat arriva come pacchetto firmato, come gli altri aggiornamenti. La 0.1.4 non è distribuita così: per averla scarica la nuova ISO.

- Le impostazioni di sistema che hai **modificato** restano tue: la versione nuova del file si salva accanto, con il nome `FILE.nuovo-VERSIONE` (per esempio `/etc/chrony.conf.nuovo-0.1.4`), così puoi confrontarla. I file che non hai toccato si aggiornano.
- La tua cartella personale, i dischi, il nome del computer, la tastiera e il fuso orario non vengono toccati. Le impostazioni già salvate nella tua cartella (pannello, sfondo) non cambiano.
- Cambiano il numero di versione e il nome delle voci nel menu di avvio ("Maginat 0.1.4").
- Firmware, chiavi Secure Boot e immagine di avvio del disco cifrato si aggiornano con pacchetti a parte.
- **Annulla l'ultimo aggiornamento** funziona anche qui. Serve riavviare.

## App Flatpak

Il **Negozio Maginat** usa Flathub. Le icone delle app Flatpak vengono convertite automaticamente, così si vedono correttamente.
