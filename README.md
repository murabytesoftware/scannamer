# ScanNamer

Rename scanned invoices, receipts and statements from their content - automatically, offline, on your own PC.

Drop in a folder of files named `scan_001.pdf` or `download (3).pdf` and ScanNamer reads each document, detects the vendor, date, document number and amount, previews a clean filename like `2026-04-18_Acme-Office-Supplies-LLC_Invoice_INV-1048_128.40USD.pdf`, and renames everything in one click. Full undo included.

- Works on searchable and scanned PDFs, plus JPG/PNG/TIFF images
- 100% offline: OCR runs locally, no uploads, no account
- Preview every name before anything changes, edit any row, undo after
- Filename template with tokens: {date} {vendor} {type} {number} {amount}

## Download

Get `ScanNamer-x.y.z-win-x64.zip` from the latest release, unzip anywhere, and run `ScanNamer.exe`.

## Requirements

Windows 10 or 11, 64-bit. English OCR in this version.

## Privacy

Your documents never leave your computer. ScanNamer contains no telemetry and no network calls.
