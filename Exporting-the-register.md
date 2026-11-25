*[Italiano](Esportare-il-registro) · English*

# Exporting the register

## Document export and JSON backup: the difference

The **export** produces the register as a readable and shareable document (PDF, XLSX or ODS), suitable for consultation, printing and presentation.

This is different from the **JSON backup**, which is used instead to save and restore the data inside ropa30 (see **[Backup and restore](Backup-and-restore)**). In short: the backup preserves and restores your work; the export makes it readable externally.

## How to export

The export concerns the **active register** at that moment: first select **Controller register** or **Processor register**, depending on which one you want to generate.

Then open the **Actions** menu, choose **Export register** and select the format. The document is generated and downloaded to the device.

To obtain both registers, run the export twice, once for each register.

If a filter by organisational unit or by obligation to record is active in the list, the export includes only the filtered activities and the document is headed as an extract, stating the filter applied.

## The formats: PDF, XLSX, ODS

ropa30 offers three formats, with different uses:

- **PDF** — for printing, retention and submission. It is the most suitable format when the register must be provided, for example in the event of a request by the supervisory authority (Article 30(4)).
- **XLSX** — for processing with Microsoft Excel.
- **ODS** — for LibreOffice and other programs compatible with the OpenDocument format.

The XLSX and ODS formats are useful when the data needs to be reworked in a spreadsheet; PDF is preferable when the register is to be consulted or kept as a document.

## What the export contains

The document header shows the identifying details of the organisation that keeps the register (name, legal form, tax code, VAT number, address and contacts) and, if provided, the details of the **representative in the Union** (Article 27) and of the **Data Protection Officer (DPO)**, as well as the generation date.

The processing activities included in the register are then listed, each with all the completed sections (identification, purposes, legal bases, categories of data subjects and of data, recipients, transfers, retention, security measures, automated processing, impact assessment and notes, obligation to record). The header indicates whether it is the controller register (Article 30(1)) or the processor register (Article 30(2)); for the processor, the field *Controllers on whose behalf the processor acts* is also reported.

## Language of the export

The document is generated in the language active in the interface. If you have enabled both register languages, set the desired language from the **Language** selector before exporting.

The headings and labels of the document follow the selected language; the content you entered remains instead in the language in which you wrote it, since ropa30 does not automatically translate it.

## Keeping the exported document safe

Like the backup, the exported document may also contain **personal data** and confidential organisational information. Keep it and share it with due care, limiting access to those who actually need it.

Remember that the export in PDF, XLSX or ODS cannot be used to restore the data inside ropa30: for that, the **JSON backup** is required.
