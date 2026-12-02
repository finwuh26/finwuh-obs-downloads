# Finwuh OBS creator setup

Finwuh lets your producer operate your existing OBS from their browser. Install the connector on the Windows PC that runs OBS.

## 1. Download the installer

Open [Finwuh OBS Downloads](https://obs.finwuh.tech/downloads). Choose **3.0.4 Preview 2** if it is listed. If the page lists Preview 1 and your producer sent you Preview 2 privately, use the file from your producer. Preview 2 is an unsigned prerelease for Windows 10 or 11 x64. Use standard OBS Studio 33 x64 for native video and audio. Start your first setup while off air.

Preview 2 SHA-256

`71f5ece62d316c75cfd713fb8d46af157d5f3078c11e56b4d4e5ed0e71df1d08`

You can check the file with PowerShell `Get-FileHash -Algorithm SHA256 "C:\path\to\Finwuh-OBS-Setup-3.0.4-Preview.2-x64.exe"`. Keep your Windows security settings enabled.

## 2. Install and verify the plugins

1. Stop streaming and recording. Exit OBS and the Finwuh tray if they are open.
2. Run setup. Tick **Install OBS 33 native plugins (Program, Track 1 Audio and Studio Preview)** if you want live video or audio monitoring. Leave it clear for remote controls only.
3. Approve the Windows administrator prompt for plugin installation. Wait for setup to say both native plugin files were verified. If it reports incomplete setup, close OBS and choose **Retry**.
4. Reopen OBS. Open **Help → Log Files → View Current Log** and look for `bams-native-program.dll` and `bams-native-preview.dll` in the loaded modules. If you use portable OBS, speak to your producer about plugin setup before continuing.

## 3. Pair OBS with your workspace

1. In OBS, open **Tools → WebSocket Server Settings**. Enable the WebSocket server and authentication. Keep the default port **4455** unless you already use a different one.
2. Open **Finwuh Settings** from the Windows tray. Paste your producer's private pairing invitation and type the OBS WebSocket password into Finwuh Settings on your own PC. Use **Pair and connect**.
3. Keep the invitation and OBS password private. Your producer signs in with Twitch on the website and opens the workspace. They use the browser on their own PC.

## 4. Run the off-air check together

- Ask your producer to switch between two test scenes and confirm that OBS follows.
- In Finwuh Settings, enable native monitoring if you want to share video. Ask your producer to click **Watch** and confirm that Program is moving.
- Turn on **Studio Mode** in OBS and put a different scene in Preview. Ask your producer to check the Preview pane separately.
- Enable Track 1 sharing only if you want your producer to hear it. Ask them to select **Listen** and confirm audio and sync. OBS output Track 1 can carry your live mix.

If the plugins fail to load or a feed is blank, send your producer the exact setup message. For a playback issue, leave **Watch** on and use **Copy native media diagnostics** in Finwuh Settings. The installer log is at `%LOCALAPPDATA%\Finwuh Remote OBS\setup.log`. Leave out passwords, pairing invitations and private overlay URLs.
