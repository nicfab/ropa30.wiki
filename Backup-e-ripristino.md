*Italiano · [English](Backup-and-restore)*

# Backup e ripristino

## A cosa serve il backup

Poiché ropa30 conserva i dati nel browser del dispositivo, il **backup** è lo strumento con cui metti al sicuro il tuo registro. Un backup è un file in formato **JSON** che contiene l'intero contenuto dell'applicazione: dati del titolare, eventuali rappresentante nell'Unione e DPO, impostazioni del registro e tutti i trattamenti di entrambi i registri.

Il backup serve a conservare il lavoro, a spostarlo su un altro dispositivo o browser e a ripristinarlo in caso di perdita dei dati locali.

A differenza degli export (PDF, XLSX, ODS, Markdown), che producono il registro in un formato leggibile, il backup JSON è pensato per essere **ricaricato in ropa30**.

## Creare un backup (Backup completo)

Apri il menu **Azioni** e scegli **Backup completo**: ropa30 genera e scarica un file JSON con tutto il contenuto attuale.

Conserva il file in un luogo sicuro (vedi più sotto) e ripeti l'operazione con regolarità, soprattutto dopo aver inserito o modificato trattamenti.

## Ripristinare da un backup (Importa / Ripristina)

Apri il menu **Azioni** e scegli **Importa / Ripristina**, quindi seleziona un file JSON di backup.

Prima di procedere, ropa30 mostra una finestra di conferma con il numero di trattamenti contenuti nel file e la data del backup. Il ripristino **sostituisce integralmente** tutti i dati attualmente presenti nell'applicazione: non si fonde con i dati esistenti, ma li rimpiazza. L'operazione è irreversibile.

Per confermare, clicca **Ripristina (sostituisci tutto)**; per annullare, clicca **Annulla**.

## Il backup automatico di sicurezza

Se nell'applicazione sono già presenti dei dati, prima di sovrascriverli ropa30 **scarica automaticamente un backup JSON dello stato corrente**. In questo modo, anche se ripristini per errore un file sbagliato, conservi una copia di ciò che avevi prima.

Questo backup di sicurezza viene salvato tra i download del tuo dispositivo: individualo e custodiscilo come gli altri backup.

## Custodia del file di backup

Il file di backup contiene **dati personali** e **non è cifrato**. Trattalo come un documento riservato:

- conservalo in un luogo sicuro e ad accesso controllato;
- valuta di cifrarlo o di custodirlo in un archivio protetto, soprattutto se contiene dati di contatto o altre informazioni riferibili a persone fisiche;
- evita di lasciarlo in cartelle condivise o servizi non protetti.

## Buone pratiche

- **Fai backup regolari**, in particolare dopo modifiche importanti al registro.
- **Conserva più copie** in luoghi diversi, per ridurre il rischio di perdita.
- **Verifica periodicamente** che un backup sia ripristinabile solo in un contesto di prova o su un browser/profilo separato, per evitare di sovrascrivere il registro in uso.
- Ricorda che la persistenza dei dati nel browser non sostituisce il backup: vedi anche **[Primi passi](Primi-passi)**.