# PowerShell-Doc-Scanner
# 🔍 Test-WordDoc

A lightweight, zero-dependency PowerShell utility to safely triage suspicious Microsoft Word documents (`.docx`, `.docm`) before opening them. 

Instead of relying solely on Protected View or uploading sensitive files to third-party cloud sandboxes, `Test-WordDoc` performs a local Windows Defender signature scan and inspects the document's internal OpenXML archive structure without invoking Microsoft Word.

## ✨ Features

* **Targeted Antivirus Scan:** Invokes Microsoft Defender (`MpCmdRun.exe`) directly against the single target file.
* **Hidden Macro Detection:** Inspects the underlying ZIP structure for `vbaProject.bin`, catching macro-enabled documents even if the file extension was renamed from `.docm` to `.docx`.
* **Remote Template Injection Check:** Parses internal `.rels` (relationship) XML files to flag external URLs (`TargetMode="External"`), exposing documents attempting to silently fetch malicious remote templates upon opening.
* **Zero External Dependencies:** Uses native Windows Defender and built-in .NET `System.IO.Compression` libraries.

## 📋 Prerequisites

* Windows 10 / 11 or Windows Server (2016+)
* PowerShell 5.1 or PowerShell 7+
* Microsoft Defender Antivirus enabled

## 🚀 Installation

Clone the repository or download `Test-WordDoc.ps1` directly:

```powershell
git clone [https://github.com/yourusername/Test-WordDoc.git](https://github.com/yourusername/Test-WordDoc.git)
cd Test-WordDoc
