*Italiano · [English](FAQ-en)*

# Domande frequenti (FAQ)

## Dove sono salvati i miei dati?

I dati sono salvati **nel tuo browser**, tramite lo storage locale del browser, e non su un server di ropa30.

Se cambi browser, profilo utente o dispositivo, oppure se cancelli i dati del sito, potresti non ritrovare il registro. Per questo è necessario creare **backup JSON** periodici (vedi **[Backup e ripristino](Backup-e-ripristino)**).

## ropa30 invia i miei dati a un server?

No. L'app viene distribuita dal server, ma i dati che inserisci nel registro restano nel tuo browser: il server fornisce i file dell'applicazione e non riceve né conserva i contenuti del registro.

Gli accessi tecnici al sito possono generare i normali log di un server web, che però non contengono i dati del registro inseriti nell'app.

## Devo creare un account?

No. ropa30 non richiede account, login o registrazione. È una scelta coerente con l'approccio _local-first_: i dati restano nel browser e non vengono sincronizzati sul cloud.

## Cosa succede se cambio browser o dispositivo?

I dati non si spostano automaticamente, perché restano nel browser in cui li hai inseriti e non esiste sincronizzazione tra dispositivi.

Per trasferire il registro, crea un **backup JSON** sul browser di origine e ripristinalo su quello di destinazione (vedi **[Backup e ripristino](Backup-e-ripristino)**).

## Cosa succede se cancello i dati del browser?

Se cancelli i dati del sito o i dati di navigazione, il registro salvato localmente può essere eliminato. In quel caso potrai recuperarlo solo se disponi di un **backup JSON**.

## I dati sono cifrati?

I dati salvati nel browser **non sono cifrati** da ropa30: la protezione dipende dal dispositivo, dal sistema operativo, dal profilo utente e dalle misure di sicurezza adottate (cifratura del disco, password, gestione degli accessi, protezione dell'account).

Anche il **backup JSON non è cifrato**: va conservato come documento riservato e, se necessario, protetto con strumenti di cifratura esterni.

## Posso usare ropa30 offline?

Sì. Dopo il primo caricamento con connessione, ropa30 funziona anche offline: i file dell'app vengono conservati dal browser e l'applicazione resta utilizzabile senza rete. I tuoi dati, del resto, sono già salvati localmente nel browser.

Resta comunque buona pratica conservare un **backup JSON** aggiornato, indipendentemente dall'uso online o offline.

## In che lingue posso tenere il registro?

Il registro può essere gestito in **italiano**, in **inglese** o in **entrambe** le lingue. La lingua dell'interfaccia e la lingua del registro sono concetti distinti (vedi **[Primi passi](Primi-passi)**).

Abilitare entrambe le lingue **non traduce automaticamente** i contenuti: consente di compilare i campi in ciascuna lingua.

## Qual è la differenza tra backup ed export?

Il **backup JSON** serve a salvare e ripristinare i dati dentro ropa30. Gli **export** in PDF, XLSX, ODS e Markdown servono invece a produrre un documento o un foglio consultabile all'esterno.

Gli export non sostituiscono il backup: per ripristinare i dati nell'app occorre il backup JSON (vedi **[Backup e ripristino](Backup-e-ripristino)** ed **[Esportare il registro](Esportare-il-registro)**).

## Posso usare ropa30 per più organizzazioni?

ropa30 gestisce una **configurazione principale per volta**: un'organizzazione con il proprio registro del titolare e, se necessario, il registro del responsabile.

Per gestire più organizzazioni distinte, la soluzione più semplice è usare **backup JSON separati**, uno per ciascuna organizzazione (ad esempio `backup-organizzazione-a.json`, `backup-organizzazione-b.json`), e ripristinare di volta in volta quello su cui vuoi lavorare. In alternativa puoi usare browser o profili separati.

Ricorda che il ripristino **sostituisce** tutti i dati presenti nell'app: prima di passare da un'organizzazione all'altra, crea il backup dello stato corrente.

## Devo tenere il registro se l'organizzazione è piccola?

Dipende dai trattamenti. L'art. 30, par. 5, esonera dal registro le organizzazioni più piccole, ma non per tutti i trattamenti: vedi **[Introduzione](Introduzione)**. Per ciascun trattamento ropa30 indica se la registrazione è obbligatoria (vedi **[Gestire i trattamenti](Gestire-i-trattamenti)**).

## ropa30 mi rende conforme al GDPR?

No. ropa30 è uno **strumento di supporto** alla redazione e alla gestione del registro delle attività di trattamento. La conformità al GDPR dipende dalla correttezza delle informazioni inserite, dalle valutazioni giuridiche del titolare o del responsabile, dalle misure organizzative e tecniche adottate e dall'effettiva gestione dei trattamenti.

ropa30 aiuta a strutturare il registro secondo l'art. 30 GDPR, ma non sostituisce il DPO, il consulente privacy o la valutazione giuridica dell'organizzazione.

## Come segnalo un problema o contribuisco?

ropa30 è software libero rilasciato sotto licenza AGPL-3.0-or-later. Puoi consultare il codice, segnalare problemi e contribuire dal repository del progetto: [codeberg.org/nicfab/ropa30](https://codeberg.org/nicfab/ropa30).