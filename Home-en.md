*[Italiano](Home) · English*

# ropa30

**ropa30** is a free and open source web application for creating, updating and exporting the **record of processing activities** required by Article 30 of Regulation (EU) 2016/679 (GDPR).

It works in *local-first* mode: the data of your record stays in your browser. The server that delivers the application at [ropa30.eu](https://ropa30.eu) only provides the app files and does not receive or store the data you enter.

ropa30 is designed according to the principles of **privacy by design and by default** (Article 25 GDPR): its *local-first* architecture means that the data of the record stays on the user's device, without being collected by the application server or transmitted to third parties.

The app lets you manage both the **controller's record** and the **processor's record**, in line with the different requirements of Article 30 GDPR.

ropa30 is a tool to support the drafting and management of the record: it does not replace the legal assessment of the controller, the processor, the DPO or the privacy consultant.

Application: **[ropa30.eu](https://ropa30.eu)**

---

## Guide

- **[Introduction](Introduction)** — What the record of processing activities is and who needs it
- **[Getting started](Getting-started)** — Launch, data in the browser, initial setup
- **[Managing processing activities](Managing-processing-activities)** — Adding, editing and deleting activities
- **[Backup and restore](Backup-and-restore)** — Saving and restoring data in JSON format
- **[Exporting the record](Exporting-the-register)** — Generating the record in PDF, XLSX, ODS and Markdown
- **[FAQ](FAQ-en)** — Data security and common questions
- **[Accessibility](Accessibility)** — Standard, checks and feedback

---

## Local data and backup

ropa30 does not use accounts, cloud storage or automatic synchronisation: data is saved in the browser of the device you use.

This improves confidentiality, but requires attention: if you change browser, device or user profile, or if you clear the site data, the record may no longer be available.

For this reason it is important to create a **JSON backup** periodically.

---

## Backup and export

The **JSON backup** is used to save and restore the application data.

The **PDF, XLSX, ODS and Markdown exports** are used to produce the record in a readable, printable or externally editable format.

Backup and export therefore serve different purposes:

- the backup is used to **preserve and restore** your work;
- the export is used to **consult, share or archive** the record in a readable format.

---

## Storage persistence in the browser

On first use, the browser may ask for permission to use **persistent storage**. Granting it helps reduce the risk that data is automatically removed by the browser to free up space.

Storage persistence does not replace backups: it is always advisable to export a JSON backup regularly.

---

## Project

ropa30 is free software released under the **AGPL-3.0-or-later** licence.

© 2026 Nicola Fabiano

Source code: [codeberg.org/nicfab/ropa30](https://codeberg.org/nicfab/ropa30)
