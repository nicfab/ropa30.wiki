*Italiano · [English](Getting-started)*

# Primi passi

## Avvio e dati nel browser

ropa30 si apre direttamente all'indirizzo [ropa30.eu](https://ropa30.eu): non occorre creare un account né installare nulla.

I dati che inserisci vengono salvati nel **browser del dispositivo** che stai usando. Al primo utilizzo il browser potrebbe chiederti di consentire l'**archiviazione persistente**: concederla aiuta a ridurre il rischio che i dati vengano rimossi automaticamente per liberare spazio.

Poiché i dati restano nel browser, ricorda fin da subito che dovrai **esportare periodicamente un backup JSON** per conservarli al sicuro (vedi **[Backup e ripristino](Backup-e-ripristino)**).

## Due modi per iniziare

Alla prima apertura, ropa30 propone due possibilità:

- **Ho già un backup** — apre la selezione di un file JSON di backup e avvia il ripristino di un registro creato in precedenza, con una richiesta di conferma prima dell'importazione. Scegli questa opzione se stai riprendendo un lavoro già avviato o spostando il registro su un altro dispositivo.
- **Inizia da zero** — apre la schermata di configurazione per creare un nuovo registro inserendo i dati del titolare.

## Configurare il titolare

Scegliendo _Inizia da zero_ compili la schermata **Configura il registro**, che contiene i dati generali utilizzati per intestare e configurare il registro ex art. 30. I campi sono raggruppati in sezioni:

- **Titolare del trattamento**: denominazione, forma giuridica, codice fiscale, partita IVA, telefono.
- **Indirizzo**: via, civico, CAP, città, provincia, paese.
- **Contatti**: email, PEC, sito web.
- **Rappresentante nell'Unione (art. 27)**: vedi sezione dedicata più sotto.
- **Responsabile della protezione dei dati (DPO)**: vedi sezione dedicata più sotto.
- **Obbligo di tenuta del registro (art. 30, par. 5)**: vedi sezione dedicata più sotto.
- **Registro**: lingue del registro e lingua principale.

I **campi obbligatori** per salvare sono cinque:

- la **denominazione** del titolare;
- la **città**;
- il **Paese**;
- l'**email**;
- almeno una **lingua del registro**.

Tutti gli altri campi sono utili per completare l'intestazione, ma non sono necessari per salvare: puoi compilarli subito o in un secondo momento.

Accanto al titolo di ogni sezione trovi il pulsante ⓘ (**Guida**): mostra una breve spiegazione in linguaggio chiaro, con i riferimenti al GDPR, di che cosa indicare in quella sezione.

## Lingua dell'interfaccia e lingua del registro

In ropa30 esistono **due nozioni di lingua distinte**, da non confondere:

- la **lingua dell'interfaccia** è quella con cui vedi l'applicazione (menu, pulsanti, etichette). Si cambia dal selettore **Lingua** in alto a destra.
- la **lingua del registro** è quella in cui rediggi i contenuti del registro. Si imposta nella sezione _Registro_ della configurazione: puoi abilitarne una (Italiano o English) o entrambe, e indicare quale sia la **lingua principale**, usata per impostazione predefinita.

La lingua principale è usata come riferimento predefinito per la compilazione e la validazione dei contenuti essenziali del registro.

Abilitare entrambe le lingue del registro **non traduce automaticamente** i contenuti che inserisci: ti consente invece di compilare e gestire i campi in entrambe le lingue. La traduzione resta a cura di chi redige il registro.

## Il rappresentante nell'Unione

Se l'organizzazione non è stabilita nell'Unione europea ma vi offre beni o servizi, oppure monitora il comportamento di persone che si trovano nell'Unione, deve di norma designare per iscritto un **rappresentante nell'Unione** (art. 27 GDPR). In tal caso spunta la casella _È stato designato un rappresentante nell'Unione_: compariranno i campi per indicarne nome o denominazione e dati di contatto.

Se l'organizzazione è stabilita nell'Unione, lascia la casella deselezionata.

Se indicati, i dati del rappresentante compaiono nell'intestazione del registro esportato.

## Il DPO

Se l'organizzazione ha designato un **Responsabile della protezione dei dati (DPO)**, spunta la casella _È stato designato un DPO_: compariranno i campi per indicarne nome o denominazione, email e PEC. La guida della sezione indica quando la designazione è obbligatoria (art. 37 GDPR).

Se l'hai designato, indica anche la base della designazione: art. 37, par. 1, lett. a), b) o c), oppure designazione facoltativa.

Se il DPO non è stato designato, lascia la casella deselezionata.

Se indicato, i dati del DPO compaiono nell'intestazione del registro esportato (vedi **[Esportare il registro](Esportare-il-registro)**).

## L'obbligo di tenuta del registro

In questa sezione indica il numero di persone impiegate dall'organizzazione (persone, non unità lavorative annue; nel dubbio scegli la fascia superiore) e la sua natura, privata o pubblica. Servono a ropa30 per indicare, per ciascun trattamento, se la registrazione è obbligatoria (art. 30, par. 5). La sezione indica anche quale testo dell'art. 30, par. 5, si applica.

Non sono campi obbligatori: se non li compili, ropa30 considera la registrazione obbligatoria in via prudenziale.

## Salvare e continuare

Compilati almeno i campi obbligatori, clicca **Salva e continua**. Verrai portato alla schermata del registro con la lista dei trattamenti.

Se non hai ancora inserito trattamenti, vedrai lo stato iniziale, da cui potrai aggiungere il primo trattamento. Da qui in avanti, vedi **[Gestire i trattamenti](Gestire-i-trattamenti)**.