# Unfence downloads

Installers for the Unfence desktop app (Windows 10 and 11, 64-bit). Get the latest from the
[Releases](../../releases/latest) page, or from the Unfence website.

This repository holds downloads only.

**Windows will warn you.** The installer is not code-signed yet, so Windows SmartScreen may say "Windows protected your PC".
Choose **More info**, then **Run anyway**. Each release lists the file's SHA-256 so you can check you got the real file:

```powershell
Get-FileHash .\Unfence-Setup.exe -Algorithm SHA256
```

Your chats and settings are kept in your own user folder (`%APPDATA%\Unfence`), so installing a newer version, or removing the app, does not delete them.
