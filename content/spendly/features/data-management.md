+++
title = "Data Management"
slug = "data-management"
weight = 6
prev = "/spendly/features/analytics-and-insights/"
next = "/spendly/features/user-interface/"
+++

Keep your records on your phone, and take them with you when you need to.

## Key capabilities

- Export your data to a single JSON file, with receipts included
- Restore from that file, after confirming that it replaces your data
- Backup and restore carry on if you leave the app
- Backups can be up to 500 MB

## Typical flow

1. Open **Settings > Import and export**.
2. Export to JSON and keep the file somewhere private. It also has the text of the bank SMS that transactions came from.
3. To restore, or to move to another phone, import the file.

## Android backup

On Android 9 and newer, Android can also include Spendly's data in your Google backup when that backup is encrypted with your screen lock, and in a transfer to a new phone.

## Notes

- Currency support is INR only.

## Screenshots

{{< screenshot src="images/spendly/data-management/export.png" caption="Export finished" alt="Import and export screen with a dialog: Export finished. 342 records saved. The file is 142 kB. There is an OK button." >}}

{{< screenshot src="images/spendly/data-management/import-progress.png" caption="Import in progress" alt="Import and export screen with a dialog: Importing your data. Reading the file, 5%, with a progress bar and a Cancel button." >}}

## Screen capture

{{< recording src="images/spendly/data-management/backup-restore.mp4" caption="Backing up and restoring (47 seconds, no sound)" label="Screen recording of exporting a backup to a JSON file and restoring from it. The steps are listed below." >}}

What the recording shows:

1. On **Import and export**, **Export to JSON** is tapped and the file is saved to Downloads.
2. A dialog says the export finished, and **OK** is tapped.
3. **Import from JSON** is tapped and the backup file is chosen.
4. Spendly asks before replacing the data on the phone, and **Replace** is tapped.
5. A dialog says the import finished, and **OK** is tapped.
