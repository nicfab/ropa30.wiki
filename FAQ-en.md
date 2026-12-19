*[Italiano](FAQ) · English*

# Frequently asked questions (FAQ)

## Where is my data stored?

The data is saved **in your browser**, through the browser's local storage, and not on a ropa30 server.

If you change browser, user profile or device, or if you clear the site data, you may not find the record again. For this reason it is necessary to create periodic **JSON backups** (see **[Backup and restore](Backup-and-restore)**).

## Does ropa30 send my data to a server?

No. The app is delivered by the server, but the data you enter in the record stays in your browser: the server provides the application files and does not receive or store the content of the record.

Technical access to the site may generate ordinary web server logs, but these do not contain the data of the record entered in the app.

## Do I need to create an account?

No. ropa30 does not require an account, login or registration. It is a choice consistent with the *local-first* approach: data stays in the browser and is not synchronised to the cloud.

## What happens if I change browser or device?

Data is not moved automatically, because it stays in the browser where you entered it and there is no synchronisation between devices.

To transfer the record, create a **JSON backup** in the source browser and restore it in the destination browser (see **[Backup and restore](Backup-and-restore)**).

## What happens if I clear the browser data?

If you clear the site data or the browsing data, the record saved locally may be deleted. In that case you will only be able to recover it if you have a **JSON backup**.

## Is the data encrypted?

The data saved in the browser **is not encrypted** by ropa30: protection depends on the device, the operating system, the user profile and the security measures adopted (disk encryption, passwords, access management, account protection).

The **JSON backup is also not encrypted**: it should be kept as a confidential document and, if necessary, protected with external encryption tools.

## Can I use ropa30 offline?

Yes. After the first load with a connection, ropa30 also works offline: the app files are kept by the browser and the application remains usable without a network. Your data, in any case, is already saved locally in the browser.

It remains good practice to keep an up-to-date **JSON backup**, regardless of online or offline use.

## In which languages can I keep the record?

The record can be managed in **Italian**, in **English** or in **both** languages. The interface language and the language of the record are distinct concepts (see **[Getting started](Getting-started)**).

Enabling both languages **does not automatically translate** the content: it allows you to complete the fields in each language.

## What is the difference between backup and export?

The **JSON backup** is used to save and restore the data inside ropa30. The **exports** in PDF, XLSX, ODS and Markdown are used instead to produce a document or a spreadsheet that can be consulted externally.

Exports do not replace the backup: to restore the data in the app, the JSON backup is required (see **[Backup and restore](Backup-and-restore)** and **[Exporting the record](Exporting-the-register)**).

## Can I use ropa30 for more than one organisation?

ropa30 manages **one main configuration at a time**: an organisation with its own controller's record and, if necessary, the processor's record.

To manage several distinct organisations, the simplest solution is to use **separate JSON backups**, one for each organisation (for example `backup-organisation-a.json`, `backup-organisation-b.json`), and restore the backup for the organisation you want to work on each time. Alternatively, you can use separate browsers or profiles.

Remember that the restore **replaces** all the data present in the app: before switching from one organisation to another, create a backup of the current state.

## Do I have to keep the record if the organisation is small?

It depends on the processing. Article 30(5) exempts smaller organisations from the record, but not for all processing activities: see **[Introduction](Introduction)**. For each processing activity, ropa30 indicates whether recording is mandatory (see **[Managing processing activities](Managing-processing-activities)**).

## Does ropa30 make me GDPR compliant?

No. ropa30 is a **support tool** for drafting and managing the record of processing activities. GDPR compliance depends on the accuracy of the information entered, on the legal assessments of the controller or processor, on the organisational and technical measures adopted and on the actual management of the processing activities.

ropa30 helps to structure the record according to Article 30 GDPR, but does not replace the DPO, the privacy consultant or the organisation's legal assessment.

## How do I report a problem or contribute?

ropa30 is free software released under the AGPL-3.0-or-later licence. You can view the code, report issues and contribute from the project repository: [codeberg.org/nicfab/ropa30](https://codeberg.org/nicfab/ropa30).
