*[Italiano](Backup-e-ripristino) · English*

# Backup and restore

## What the backup is for

Since ropa30 keeps data in the browser on the device you use, the **backup** is the tool that lets you secure your record. A backup is a file in **JSON** format containing the entire content of the application: controller details, any representative in the Union and DPO, settings of the record and all the processing activities of both records.

The backup is used to preserve your work, to move it to another device or browser and to restore it in the event of loss of the local data.

Unlike the exports (PDF, XLSX, ODS, Markdown), which produce the record in a readable format, the JSON backup is designed to be **reloaded into ropa30**.

## Creating a backup (Full backup)

Open the **Actions** menu and choose **Full backup**: ropa30 generates and downloads a JSON file with all the current content.

Keep the file in a safe place (see below) and repeat the operation regularly, especially after adding or editing activities.

## Restoring from a backup (Import / Restore)

Open the **Actions** menu and choose **Import / Restore**, then select a JSON backup file.

Before proceeding, ropa30 shows a confirmation window with the number of activities contained in the file and the date of the backup. The restore **completely replaces** all the data currently present in the application: it does not merge with the existing data, but replaces it. The operation is irreversible.

To confirm, click **Restore (replace everything)**; to cancel, click **Cancel**.

## The automatic safety backup

If data is already present in the application, before overwriting it ropa30 **automatically downloads a JSON backup of the current state**. In this way, even if you restore the wrong file by mistake, you keep a copy of what you had before.

This safety backup is saved in your device's downloads folder: locate it and keep it with your other backups.

## Keeping the backup file safe

The backup file contains **personal data** and **is not encrypted**. Treat it as a confidential document:

- keep it in a safe place with controlled access;
- consider encrypting it or storing it in a protected archive, especially if it contains contact details or other information relating to natural persons;
- avoid leaving it in shared folders or unprotected services.

## Good practices

- **Make regular backups**, in particular after important changes to the record.
- **Keep multiple copies** in different places, to reduce the risk of loss.
- **Periodically check** that a backup can be restored, only in a test context or on a separate browser/profile, to avoid overwriting the record in use.
- Remember that storage persistence in the browser does not replace the backup: see also **[Getting started](Getting-started)**.
