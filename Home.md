*Italiano · [English](Home-en)*

# ropa30

**ropa30** è un'applicazione web gratuita e open source per creare, aggiornare ed esportare il **Registro delle attività di trattamento** previsto dall'art. 30 del Regolamento (UE) 2016/679 (GDPR).

Funziona in modalità *local-first*: i dati del registro restano nel tuo browser. Il server che distribuisce l'applicazione all'indirizzo [ropa30.eu](https://ropa30.eu) fornisce solo i file dell'app e non riceve né conserva i dati che inserisci.

ropa30 è progettato secondo i principi di **privacy by design e by default** (art. 25 GDPR): l'architettura *local-first* fa sì che i dati del registro restino sul dispositivo dell'utente, senza raccolta né trasmissione a terzi.

L'app consente di gestire sia il **registro del titolare del trattamento** sia il **registro del responsabile del trattamento**, secondo le diverse previsioni dell'art. 30 GDPR.

ropa30 è uno strumento di supporto alla redazione e alla gestione del registro: non sostituisce la valutazione giuridica del titolare del trattamento, del responsabile, del DPO o del consulente privacy.

Applicazione: **[ropa30.eu](https://ropa30.eu)**

---

## Guida

- **[Introduzione](Introduzione)** — Cos'è il registro art. 30 e a chi serve
- **[Primi passi](Primi-passi)** — Avvio, dati nel browser, configurazione iniziale
- **[Gestire i trattamenti](Gestire-i-trattamenti)** — Aggiungere, modificare ed eliminare le attività
- **[Backup e ripristino](Backup-e-ripristino)** — Salvare e ripristinare i dati in formato JSON
- **[Esportare il registro](Esportare-il-registro)** — Generare il registro in PDF, XLSX, ODS e Markdown
- **[Domande frequenti](FAQ)** — Sicurezza dei dati e domande comuni
- **[Accessibilità](Accessibilita)** — Standard di riferimento, verifiche e segnalazioni

---

## Dati locali e backup

ropa30 non usa account, cloud o sincronizzazione automatica: i dati sono salvati nel browser del dispositivo utilizzato.

Questo aumenta la riservatezza, ma richiede attenzione: se cambi browser, dispositivo o profilo utente, oppure se cancelli i dati del sito, il registro potrebbe non essere più disponibile.

Per questo è importante creare periodicamente un **backup JSON**.

---

## Backup ed export

Il **backup JSON** serve a salvare e ripristinare i dati dell'applicazione.

Gli **export PDF, XLSX, ODS e Markdown** servono invece a produrre il registro in formato consultabile, stampabile o modificabile con strumenti esterni.

Backup ed export hanno quindi funzioni diverse:

- il backup serve a **conservare e ripristinare** il lavoro;
- l'export serve a **consultare, condividere o archiviare** il registro in un formato leggibile.

---

## Persistenza nel browser

Al primo utilizzo, il browser potrebbe chiedere il consenso all'**archiviazione persistente**. Concederla aiuta a ridurre il rischio che i dati vengano rimossi automaticamente dal browser per liberare spazio.

La persistenza dello storage non sostituisce comunque il backup: è sempre consigliabile esportare regolarmente un backup JSON.

---

## Progetto

ropa30 è software libero rilasciato sotto licenza **AGPL-3.0-or-later**.

© 2026 Nicola Fabiano

Codice sorgente: [codeberg.org/nicfab/ropa30](https://codeberg.org/nicfab/ropa30)