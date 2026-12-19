*Italiano · [English](Accessibility)*

# Accessibilità

ropa30 è progettato per essere utilizzabile da tutti, comprese le persone che navigano con la sola tastiera o che usano ingranditori e lettori di schermo.

Questa dichiarazione è redatta su base volontaria.

## Standard di riferimento

L'obiettivo è la conformità alle **WCAG 2.2, livello AA** (*Web Content Accessibility Guidelines* del W3C).

## Stato di conformità

Le verifiche descritte di seguito non hanno rilevato non conformità residue.

## Come è stata verificata

Verifiche eseguite sulla versione 1.6.1, novembre 2026:

- **test automatici**, eseguiti a ogni modifica: contrasto dei colori nel tema chiaro e scuro, nome accessibile di ogni controllo, etichette dei campi, finestre di dialogo, pulsanti di guida;
- **audit con axe-core** su 40 stati dell'interfaccia (10 schermate, nel tema chiaro e scuro, in italiano e in inglese), con le regole WCAG 2.0, 2.1 e 2.2 dei livelli A e AA: nessuna violazione;
- **uso con la sola tastiera** di tutte le schermate: ogni elemento è raggiungibile, il focus è sempre visibile, le finestre di dialogo trattengono il focus e alla chiusura lo restituiscono al pulsante che le ha aperte;
- **lettura con lettore di schermo virtuale** (Guidepup Virtual Screen Reader) di tutte le schermate, in italiano e in inglese, con controllo degli stati sull'albero di accessibilità del browser: i problemi rilevati sono stati corretti nella versione 1.6.1.

## Limiti noti

- La lettura con lettore di schermo è stata eseguita con un lettore virtuale, che applica le regole standard ma non riproduce le differenze di comportamento tra i singoli lettori di schermo (per esempio VoiceOver o NVDA) e i browser.
- L'accessibilità dei documenti esportati (PDF generato dal browser, XLSX, ODS, Markdown) dipende anche dai programmi con cui vengono aperti o convertiti e non è stata verificata. Il documento Markdown ha una struttura di titoli, elenchi e tabelle con righe di intestazione e dichiara la lingua nei metadati.

## Segnalazioni

Se incontri un ostacolo, segnalalo aprendo una issue su [Codeberg](https://codeberg.org/nicfab/ropa30/issues) oppure con il pulsante **Email** in fondo all'applicazione. Indica la schermata, il browser e l'eventuale tecnologia assistiva che usi.

Ultimo aggiornamento: 19 dicembre 2026.
