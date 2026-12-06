# Hardware, Wi-Fi, stampa e scansione

**Italiano** · [English](EN-Hardware-and-printing) · [Español](ES-Hardware-e-impresion)

## Wi-Fi, Bluetooth, audio

Wi-Fi, Bluetooth, audio e gestione energia sono inclusi. Il firewall è attivo di default.

- Alcune schede Wi-Fi Broadcom più vecchie richiedono un firmware non ridistribuibile (b43): Maginat avvisa quando il firmware manca e offre l'utilità **Firmware Wi-Fi Broadcom** (menu Applicazioni) che lo scarica e lo installa: serve un'altra connessione a Internet (Ethernet o tethering USB dal telefono).
- Sono inclusi i driver Broadcom b43 e brcmsmac.

## Video, lettori di impronte e Wi-Fi Broadcom wl

- **Accelerazione video** (VA-API, VDPAU) e **Vulkan** sono inclusi (Mesa 25.1.8): driver Intel iHD (da Broadwell in poi) e i965 (GPU Intel più vecchie).
- **Lettori di impronte**: l'utilità **Lettore di impronte** (menu Applicazioni) registra le impronte. L'accesso con impronta è **spento di default**.
- **Wi-Fi Broadcom wl** (driver proprietario): **spento di default**. L'utilità **Driver Wi-Fi Broadcom (wl)** (menu Applicazioni) mostra prima la licenza e poi lo attiva.
- Le **tastiere cablate ASUS** funzionano.

Non tutti i dispositivi sono coperti: se il tuo non funziona, raccontacelo nelle [Discussions](https://github.com/Aleps31/Maginat/discussions).

## Non ancora supportati

- driver **NVIDIA** proprietari (c'è solo il driver libero **nouveau**; quello proprietario è previsto in una versione futura);
- webcam **Intel IPU6**.

Con il Secure Boot e il lockdown del kernel, i moduli non firmati non si caricano: un driver proprietario dovrebbe arrivare come pacchetto firmato.

## Stampa e scansione

- stampanti e scanner **senza driver** (USB e rete);
- **HPLIP** (solo stampa), **brlaser** (Brother) e **splix** (Samsung, Xerox, Dell, Lexmark, Toshiba);
- driver **Epson** (ESC/P-R: serie L, ET, XP, WF e altre), **foo2zjs** (HP LaserJet 1018, 1020, P1102 e altre, Dell, Konica Minolta, Kyocera) e circa **4300 profili Foomatic** (HP, Canon, Brother, Samsung, Lexmark, Ricoh e molte altre);
- la finestra **Stampanti** (menu Applicazioni) cerca prima il driver senza driver e, per le stampanti USB o senza IPP, ti fa scegliere il driver (il primo della lista è di solito il migliore; "Mostra tutti i driver" apre l'elenco completo con ricerca);
- alcune HP LaserJet (1000, 1005, 1018, 1020, P1005-P1008, P1505) richiedono un file firmware non libero che Maginat non contiene: con Internet attivo, da root, `getweb 1018` (o il tuo modello) lo scarica e viene caricato da solo a ogni accensione. La P1102 non lo richiede;
- non incluse: i driver chiusi di Canon (CNijFilter, UFR II), Brother (brscan) e delle Samsung più recenti; spesso funzionano in rete senza driver.
- alcune stampanti HP richiedono un plug-in proprietario non ridistribuibile: usa l'utilità **Plug-in stampanti HP** (menu Applicazioni), che lo scarica da HP, ne controlla la firma, ti mostra la licenza di HP e lo installa. Serve Internet e non è ancora stata provata con una stampante HP vera.

## Schermo nero all'avvio

Scegli **Grafica sicura** nel menu di avvio, oppure **Compatibilità**.
