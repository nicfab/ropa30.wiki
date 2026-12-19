*[Italiano](Esportare-il-registro) · English*

# Exporting the record

## Document export and JSON backup: the difference

The **export** produces the record as a readable and shareable document (PDF, XLSX, ODS or Markdown), suitable for consultation, printing, retention and presentation.

This is different from the **JSON backup**, which is used instead to save and restore the data inside ropa30 (see **[Backup and restore](Backup-and-restore)**). In short: the backup preserves and restores your work; the export makes it readable externally.

## How to export

The export concerns the **active record** at that moment: first select **Controller's record** or **Processor's record**, depending on which one you want to generate.

Then open the **Actions** menu, choose **Export record** and select the format. The document is generated and downloaded to the device.

To obtain both records, run the export twice, once for each record.

If a filter by organisational unit or by obligation to record is active in the list, the export includes only the filtered activities and the document is headed as an extract, stating the filter applied. The text search in the list, instead, does not limit the export.

## The formats: PDF, XLSX, ODS and Markdown

ropa30 offers four formats, with different uses:

- **PDF** — for printing, retention and submission. It is the most suitable format when the record must be provided, for example in the event of a request by the supervisory authority (Article 30(4)).
- **XLSX** — for processing with Microsoft Excel.
- **ODS** — for LibreOffice and other programs compatible with the OpenDocument format.
- **Markdown** — a structured plain-text document, readable with any editor and convertible to Word or PDF. It includes a completeness check against Article 30 and an integrity fingerprint (see below).

The XLSX and ODS formats are useful when the data needs to be reworked in a spreadsheet; PDF is preferable when the record is to be consulted or kept as a formatted document; Markdown when an open and verifiable format is needed, to be kept, compared between successive versions or converted with other tools.

## What the export contains

The document header shows the identifying details of the organisation that keeps the record (name, legal form, tax code, VAT number, address and contacts) and, if provided, the details of the **representative in the Union** (Article 27) and of the **data protection officer (DPO)**, as well as the generation date.

The processing activities included in the record are then listed, each with all the completed sections (identification, purposes, legal bases, categories of data subjects and of data, recipients, transfers, retention, security measures, automated processing, impact assessment and notes, obligation to record). The header indicates whether it is the controller's record (Article 30(1)) or the processor's record (Article 30(2)); for the processor, the field *Controllers on whose behalf the processor acts* is also reported.

## The Markdown document

### Structure

The document opens with a block of **metadata** in YAML format, read by tools such as Pandoc and by static site generators: title, organisation, date, language and a `ropa30` block with the technical data of the document (version of the data specification and of the document format, type of record, scope, date and time of generation, ropa30 version, summary of the completeness check, integrity fingerprint). The `ropa30` block is described by a public schema of the ropa30 data specification ([`document-metadata.schema.json`](https://codeberg.org/nicfab/ropa30/src/branch/main/public/schema/v1/document-metadata.schema.json)); each entry comes with a label in the language of the document.

It is followed by:

1. **Document control** — scope (full record or extract), number of activities, language, date and time of generation, ropa30 version;
2. the **details of the controller** or processor;
3. the **Summary of activities** — a table with the essential data of each activity and the result of the completeness check; the name of each activity links to its section, so the table also serves as an index;
4. the **Completeness check** (see below);
5. the **processing activities**, each with numbered sections (1.1, 1.2 and so on) as in the detail view;
6. finally, the tool used to generate the document and a notice.

The text entered in the fields is reported as it is: symbols that have a meaning in Markdown (for example `#`, `*`, `|` or square brackets) are neutralised and do not alter the structure of the document. The document contains no HTML.

### Completeness check

The check compares each activity, and the details of the organisation keeping the record, with the contents required by Article 30, according to the mapping in the ropa30 data specification:

- **To be completed** — a content required by Article 30 is empty (for example, in the controller's record, the purposes or the categories of recipients), or an entry is incomplete (for example a transfer without a country of destination, or a joint controller without contact details);
- **To be checked** — a content required by Article 30 "where possible" is empty (time limits for erasure, general description of the security measures), or the safeguard of a transfer is still to be verified.

The absence of contents required only "where applicable", such as joint controllers or transfers to third countries, is not reported. Template texts still to be replaced, shown in square brackets (for example "[Insert the name of the provider]"), are treated as not filled in. Each item reported states the provision of Article 30 it refers to. The document also states the missing translations in the language of the export.

The check is indicative: it reports what is missing with respect to the structure of Article 30, but does not assess whether the contents are correct, which remains the responsibility of the controller or processor.

### Integrity fingerprint

The metadata block contains the SHA-256 fingerprint of the text that follows the metadata. It makes it possible to verify that the content of the document has not been changed after the export. On macOS or Linux, from the terminal:

```
awk 'f; /^---$/ && ++n == 2 { f = 1 }' document.md | shasum -a 256
```

The result must match the `improntaSha256` value in the metadata (on Linux, `sha256sum` can also be used). The fingerprint attests the integrity of the text, not the identity of who produced it: it is not an electronic signature.

With the same data, two exports differ only in the date and time of generation: successive versions of the record can therefore be compared with common text comparison tools.

### Opening and converting the document

The file is plain text in UTF-8: it can be read with any editor and is rendered with headings, lists and tables by Codeberg, GitHub, Obsidian and editors that support Markdown.

To convert it to Word you can use [Pandoc](https://pandoc.org), specifying the GitHub Flavored Markdown format, so that the links of the index work:

```
pandoc -f gfm -s document.md -o document.docx
```

For PDF, Pandoc relies on a typesetting engine to be installed separately (for example LaTeX, Typst or WeasyPrint). If you use Pandoc's own Markdown format, specify `-f markdown+gfm_auto_identifiers`.

## Language of the export

The document is generated in the language active in the interface. If you have enabled both languages of the record, set the desired language from the **Language** selector before exporting.

The headings and labels of the document follow the selected language; the content you entered remains instead in the language in which you wrote it, since ropa30 does not automatically translate it.

## Keeping the exported document safe

Like the backup, the exported document may also contain **personal data** and confidential organisational information. Keep it and share it with due care, limiting access to those who actually need it.

Remember that the export in PDF, XLSX, ODS or Markdown cannot be used to restore the data inside ropa30: for that, the **JSON backup** is required.
