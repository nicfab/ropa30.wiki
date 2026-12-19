*Italiano · [English](Exporting-the-register)*

# Esportare il registro

## Export documentale e backup JSON: la differenza

L'**export** produce il registro in un documento leggibile e condivisibile (PDF, XLSX, ODS o Markdown), adatto alla consultazione, alla stampa, alla conservazione e all'esibizione.

È cosa diversa dal **backup JSON**, che serve invece a salvare e ripristinare i dati dentro ropa30 (vedi **[Backup e ripristino](Backup-e-ripristino)**). In sintesi: il backup conserva e ripristina il lavoro; l'export lo rende leggibile all'esterno.

## Come esportare

L'export riguarda il **registro attivo** in quel momento: seleziona prima **Registro del titolare** o **Registro del responsabile**, a seconda di quello che vuoi generare.

Apri quindi il menu **Azioni**, scegli **Esporta registro** e seleziona il formato. Il documento viene generato e scaricato sul dispositivo.

Per ottenere entrambi i registri, esegui l'export due volte, una per ciascun registro.

Se nell'elenco è attivo un filtro per unità organizzativa o per obbligo di registrazione, l'export comprende solo i trattamenti filtrati e il documento è intestato come estratto, con l'indicazione del filtro applicato. La ricerca testuale nell'elenco, invece, non limita l'export.

## I formati: PDF, XLSX, ODS e Markdown

ropa30 propone quattro formati, con usi diversi:

- **PDF** — per stampa, conservazione ed esibizione. È il formato adatto a presentare il registro, ad esempio in caso di richiesta da parte dell'autorità di controllo (art. 30, par. 4).
- **XLSX** — per l'elaborazione con Microsoft Excel.
- **ODS** — per LibreOffice e altri programmi compatibili con il formato OpenDocument.
- **Markdown** — documento strutturato in testo semplice, leggibile con qualsiasi editor e convertibile in Word o PDF. Comprende una verifica di completezza rispetto all'art. 30 e un'impronta di integrità (vedi più sotto).

I formati XLSX e ODS sono utili quando occorre rielaborare i dati in un foglio di calcolo; il PDF è preferibile quando il registro va consultato o conservato come documento impaginato; il Markdown quando serve un formato aperto e verificabile, da conservare, confrontare tra versioni successive o convertire con altri strumenti.

## Cosa contiene l'export

Il documento riporta in **intestazione** i dati identificativi dell'organizzazione che tiene il registro (denominazione, forma giuridica, codice fiscale, partita IVA, indirizzo e contatti) e, se indicati, i dati del **rappresentante nell'Unione** (art. 27) e del **Responsabile della protezione dei dati (DPO)**, oltre alla data di generazione.

Seguono i **trattamenti** del registro, ciascuno con tutte le sezioni compilate (identificazione, finalità, basi giuridiche, categorie di interessati e di dati, destinatari, trasferimenti, conservazione, misure di sicurezza, processi automatizzati, valutazione d'impatto e note, obbligo di registrazione). L'intestazione indica se si tratta del registro del titolare (art. 30, par. 1) o del responsabile (art. 30, par. 2); per il responsabile è riportato anche il campo *Titolari per conto dei quali si agisce*.

## Il documento Markdown

### Struttura

Il documento si apre con un blocco di **metadati** in formato YAML, letto da strumenti come Pandoc e dai generatori di siti statici: titolo, organizzazione, data, lingua e un blocco `ropa30` con i dati tecnici del documento (versione della specifica dei dati e del formato del documento, tipo di registro, ambito, data e ora di generazione, versione di ropa30, riepilogo della verifica di completezza, impronta di integrità). Il blocco `ropa30` è descritto da uno schema pubblico della specifica dei dati di ropa30 ([`document-metadata.schema.json`](https://codeberg.org/nicfab/ropa30/src/branch/main/public/schema/v1/document-metadata.schema.json)); ogni voce è accompagnata da un'etichetta nella lingua del documento.

Seguono:

1. **Controllo del documento** — ambito (registro completo o estratto), numero di attività, lingua, data e ora di generazione, versione di ropa30;
2. i **dati del titolare** o del responsabile;
3. la **Sintesi delle attività** — una tabella con i dati essenziali di ciascuna attività e l'esito della verifica di completezza; il nome di ogni attività rimanda alla sua scheda, quindi la tabella funge anche da indice;
4. la **Verifica di completezza** (vedi sotto);
5. le **attività di trattamento**, ciascuna con le sezioni numerate (1.1, 1.2 e così via) come nella vista di dettaglio;
6. in chiusura, lo strumento con cui il documento è stato generato e un'avvertenza.

Il testo inserito nei campi è riportato così com'è: i simboli che in Markdown hanno un significato (per esempio `#`, `*`, `|` o le parentesi quadre) sono neutralizzati e non alterano la struttura del documento. Il documento non contiene HTML.

### Verifica di completezza

La verifica confronta ciascuna attività, e i dati dell'organizzazione che tiene il registro, con i contenuti richiesti dall'art. 30, secondo la mappatura della specifica dei dati di ropa30:

- **Da completare** — è vuoto un contenuto che l'art. 30 richiede (per esempio, nel registro del titolare, le finalità o le categorie di destinatari), oppure un elemento presente è incompleto (per esempio un trasferimento senza Paese di destinazione o un contitolare senza dati di contatto);
- **Da verificare** — è vuoto un contenuto che l'art. 30 richiede «ove possibile» (termini di conservazione, descrizione generale delle misure di sicurezza), oppure la garanzia di un trasferimento è ancora da verificare.

L'assenza di contenuti richiesti solo «ove applicabile», come i contitolari o i trasferimenti verso Paesi terzi, non è segnalata. I testi dei modelli ancora da sostituire, indicati tra parentesi quadre (per esempio «[Inserire il nome del fornitore]»), sono considerati non compilati. Ogni elemento segnalato riporta la disposizione dell'art. 30 cui si riferisce. Il documento indica anche le traduzioni mancanti nella lingua dell'export.

La verifica ha valore indicativo: segnala gli elementi mancanti rispetto alla struttura dell'art. 30, ma non valuta la correttezza dei contenuti, che resta responsabilità del titolare o del responsabile.

### Impronta di integrità

Il blocco di metadati contiene l'impronta SHA-256 del testo che segue i metadati stessi. Consente di verificare che il contenuto del documento non sia stato modificato dopo l'esportazione. Su macOS o Linux, dal terminale:

```
awk 'f; /^---$/ && ++n == 2 { f = 1 }' documento.md | shasum -a 256
```

Il risultato deve coincidere con il valore `improntaSha256` dei metadati (su Linux si può usare anche `sha256sum`). L'impronta attesta l'integrità del testo, non l'identità di chi lo ha prodotto: non è una firma elettronica.

A parità di dati, due esportazioni differiscono solo per la data e l'ora di generazione: versioni successive del registro si possono quindi confrontare con i comuni strumenti di confronto dei testi.

### Aprire e convertire il documento

Il file è testo semplice in UTF-8: si legge con qualsiasi editor ed è reso con titoli, elenchi e tabelle da Codeberg, GitHub, Obsidian e dagli editor che supportano Markdown.

Per convertirlo in Word si può usare [Pandoc](https://pandoc.org), indicando il formato GitHub Flavored Markdown, così che i collegamenti dell'indice funzionino:

```
pandoc -f gfm -s documento.md -o documento.docx
```

Per il PDF Pandoc si appoggia a un motore di impaginazione da installare a parte (per esempio LaTeX, Typst o WeasyPrint). Chi usa il formato Markdown proprio di Pandoc deve indicare `-f markdown+gfm_auto_identifiers`.

## Lingua dell'export

Il documento viene generato nella lingua attiva nell'interfaccia. Se hai abilitato entrambe le lingue del registro, imposta la lingua desiderata dal selettore **Lingua** prima di esportare.

Le intestazioni e le etichette del documento seguono la lingua selezionata; i contenuti che hai inserito restano invece nella lingua in cui li hai scritti, poiché ropa30 non li traduce automaticamente.

## Custodia del documento esportato

Come il backup, anche il documento esportato può contenere **dati personali** e informazioni organizzative riservate. Conservalo e condividilo con la dovuta attenzione, limitandone l'accesso a chi ne ha effettiva necessità.

Ricorda che l'export in PDF, XLSX, ODS o Markdown non serve a ripristinare i dati dentro ropa30: per quello occorre il **backup JSON**.
