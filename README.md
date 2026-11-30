# Finwuh Remote OBS

Control a creator’s existing OBS Studio session from your browser. The Windows connector runs on the creator’s OBS PC. Producers sign in to their invited workspace at [obs.finwuh.tech](https://obs.finwuh.tech).

## Download for Windows

Open [GitHub Releases](../../releases) and select **Finwuh Remote OBS 3.0.4 Preview 1**. Under **Assets**, download `Finwuh-Remote-OBS-Setup-v3.0.4-Preview.1-x64.exe`.

This unsigned preview targets **Windows 10 and 11 x64**. The optional native plugins target **OBS Studio 33 x64**. Use **OBS Studio 33.0.1** for initial testing. Windows installer behaviour and live native playback are still awaiting off-air validation.

## Creator setup

1. In OBS, open **Tools → WebSocket Server Settings**. Enable the server and authentication.
2. If you want native media, finish streaming or recording and close OBS before running setup. Close the Finwuh tray if you’re upgrading an existing installation.
3. Run the installer on the OBS PC. Tick **Install OBS 33 native plugins** and accept the Windows administrator prompt to install both plugins. Leave the box clear for a controls-only install.
4. Reopen OBS. Open **Finwuh Remote OBS** from the Windows tray and pair it using your workspace invitation and local OBS WebSocket password. Enable native monitoring and share the feeds your producer needs.

The unified installer includes **Program Capture with Track 1 audio** and **independent Studio Preview**. Preview requires OBS Studio Mode. Standalone plugin packages are available on the [Finwuh Downloads page](https://obs.finwuh.tech/downloads).

## Producer setup

Sign in at [obs.finwuh.tech](https://obs.finwuh.tech), open your invited workspace, and connect to OBS. Use **Watch** for the feeds the creator has shared.

## Verify the installer

Run this in PowerShell from the folder containing the installer. Check the hash before running the unsigned preview.

```powershell
Get-FileHash -Algorithm SHA256 .\Finwuh-Remote-OBS-Setup-v3.0.4-Preview.1-x64.exe
```

Expected SHA-256

```text
ca26d01be0254d2e9e39cf17a8edc579fc58155c62b30b9b605af1e3bff851df
```
