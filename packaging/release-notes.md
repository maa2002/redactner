RedactNER finds and removes personal information, such as names, contact details and ID numbers, from Word (`.docx`) documents. Everything runs on your own computer, and documents are never uploaded.

## Install

1. Download `RedactNER-<version>-windows-x64.zip` below and extract it.
2. Open `RedactNER.exe` in the extracted folder.

It needs 64-bit Windows with the Microsoft Edge WebView2 Runtime, which Windows 11 already includes. Python, a graphics card and an internet connection are not needed.

The program is not code-signed, so Windows SmartScreen may warn when it first starts. Choose **More info**, then **Run anyway**.

## Check the Download

- **Checksum.** In PowerShell, `Get-FileHash RedactNER-<version>-windows-x64.zip` should show the same value as the `.sha256` file.
- **Origin.** `gh attestation verify RedactNER-<version>-windows-x64.zip --repo maa2002/redactner` confirms that GitHub Actions built the zip from this repository's code.

## Before You Share a Redacted File

Automated redaction lowers the risk but cannot promise to find every identifier, so review each redacted document before you share it.
