# Installare Maginat

**Italiano** · [English](EN-Installation) · [Español](ES-Instalacion)

Dalla sessione live apri l'icona **Installa Maginat** sul desktop. L'installatore grafico funziona sia con BIOS sia con UEFI e mostra una barra di avanzamento vera.

> Prima di installare fai una copia dei dati importanti. Il software è giovane: non usarlo su macchine con dati senza copia di sicurezza.

## Le quattro modalità

| | Modalità | Cosa fa | Cifratura |
|---|---|---|---|
| 1 | **Intero disco** | cancella il disco scelto e lo usa tutto | facoltativa |
| 2 | **Partizione esistente** | installa in una partizione che hai già preparato (le altre restano) | non disponibile |
| 3 | **Chiavetta portatile** | installa su una chiavetta USB che parte su qualsiasi PC (BIOS e UEFI) | non disponibile |
| 4 | **Spazio libero** | usa lo spazio libero di un disco, senza cancellare nulla (dual boot) | facoltativa |
| 5 | **Riduci una partizione** *(sperimentale)* | rimpicciolisce una partizione Windows (NTFS) o Linux (ext2/3/4) per fare spazio, poi installa come nella modalità 4 | facoltativa |

- La modalità *spazio libero* aggiunge soltanto partizioni e richiede almeno **12 GiB** liberi su un disco: vedi [Dual boot](IT-Dual-boot).
- La cifratura (LUKS2) si spiega in [Cifratura del disco](IT-Cifratura).
- La modalità *Riduci una partizione* è **sperimentale**: conserva i file della partizione, ma un'interruzione di corrente o un errore possono comunque far perdere dati. **Fai prima una copia di sicurezza.** Vedi [Dual boot](IT-Dual-boot).

## Il percorso guidato

La lingua dell'interfaccia si sceglie già nella prima schermata all'avvio. Poi l'installatore chiede, in ordine:

1. **Benvenuto**: premi *Avanti*.
2. **Tastiera e fuso orario**: uno dei 27 layout (US, UK, italiano, tedesco, francese, spagnolo, portoghese del Portogallo e del Brasile, olandese, belga, svizzero, svedese, norvegese, danese, finlandese, islandese, irlandese, polacco, ceco, slovacco, ungherese, croato, sloveno, estone, turco, francese canadese, giapponese) e fuso orario.
3. **Come vuoi installare**: una delle quattro modalità; poi, secondo la modalità, scegli il disco o la partizione.
4. **Cifratura del disco** (solo modalità 1 e 4): spunta *Cifra il disco* e scegli la password del disco, di almeno 8 caratteri e senza il carattere `|`.
5. **Chi sei**: nome utente (minuscole, senza spazi), nome del computer, password (almeno 4 caratteri) da ripetere.
6. **Conferma**: un avviso dice cosa verrà cancellato (oppure che non verrà cancellato nulla, nella modalità spazio libero). Solo allora parte l'installazione.
7. **Installazione**: barra di avanzamento. Alla fine scegli *Riavvia ora* oppure *Resta nella sessione live*.
8. Riavvia e togli la chiavetta.

## Dopo l'installazione

- Il sistema occupa circa **4,1 GB**.
- Con Secure Boot attivo, alla prima partenza dal disco potrebbe servire la registrazione della chiave: vedi [Secure Boot](IT-Secure-Boot).
- Gli altri sistemi trovati sul disco vengono aggiunti al menu di avvio.
- Le **password** scritte prima dell'avvio (quella del disco) usano il layout scelto durante l'installazione; con una tastiera non in elenco scegli US e scrivila come su una tastiera americana. La password del disco può contenere solo lettere senza accenti, cifre e simboli comuni.
