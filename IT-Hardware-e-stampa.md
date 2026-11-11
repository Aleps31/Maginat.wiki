# Hardware, Wi-Fi, stampa e scansione

**Italiano** · [English](EN-Hardware-and-printing) · [Español](ES-Hardware-e-impresion)

## Wi-Fi, Bluetooth, audio

Wi-Fi, Bluetooth, audio e gestione energia sono inclusi. Il firewall è attivo di default.

- Alcune schede Wi-Fi Broadcom più vecchie richiedono un firmware non ridistribuibile (b43): Maginat avvisa quando il firmware manca e offre l'utilità **Firmware Wi-Fi Broadcom** (menu Applicazioni) che lo scarica e lo installa: serve un'altra connessione a Internet (Ethernet o tethering USB dal telefono).
- Sono inclusi i driver Broadcom b43 e brcmsmac.

## Non ancora supportati (previsti per la 0.1.4)

- driver **NVIDIA** proprietari;
- Wi-Fi Broadcom **wl**;
- lettori di **impronte digitali**.

Con il Secure Boot e il lockdown del kernel, i moduli non firmati non si caricano: per questo questi driver arriveranno come pacchetti firmati.

## Stampa e scansione

- stampanti e scanner **senza driver** (USB e rete);
- **HPLIP** (solo stampa), **brlaser** (Brother) e **splix** (Samsung, Xerox, Dell, Lexmark, Toshiba);
- alcune stampanti HP richiedono un plug-in proprietario non ridistribuibile: usa l'utilità **Plug-in stampanti HP** (menu Applicazioni), che lo scarica da HP, ne controlla la firma, ti mostra la licenza di HP e lo installa. Serve Internet e non è ancora stata provata con una stampante HP vera.

## Schermo nero all'avvio

Scegli **Grafica sicura** nel menu di avvio, oppure **Compatibilità**.
