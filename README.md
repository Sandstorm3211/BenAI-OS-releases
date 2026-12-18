# Agent Brain downloads

Agent Brain is a desktop workspace where your team and your AI agents work from the same notes. Made by [Ben AI](https://benai.co).

This repository holds the installers only. Every link below always points at the newest release.

## Download

| Computer | Download |
|---|---|
| **Mac with Apple silicon** (M1 and later) | [Agent-Brain-mac.dmg](https://github.com/Sandstorm3211/BenAI-OS-releases/releases/latest/download/Agent-Brain-mac.dmg) |
| **Mac with Intel** | The `x64.dmg` file on the [latest release page](https://github.com/Sandstorm3211/BenAI-OS-releases/releases/latest) |
| **Windows** | [Agent-Brain-windows-setup.exe](https://github.com/Sandstorm3211/BenAI-OS-releases/releases/latest/download/Agent-Brain-windows-setup.exe) |
| **Linux** | [AppImage](https://github.com/Sandstorm3211/BenAI-OS-releases/releases/latest/download/Agent-Brain-linux.AppImage) · [.deb](https://github.com/Sandstorm3211/BenAI-OS-releases/releases/latest/download/Agent-Brain-linux.deb) · [.rpm](https://github.com/Sandstorm3211/BenAI-OS-releases/releases/latest/download/Agent-Brain-linux.rpm) |

Not sure which Mac you have? Open the Apple menu, choose **About This Mac**, and look at **Chip**. "Apple M1" or later means Apple silicon.

## Install

### Mac

1. Open the `.dmg` and drag **Agent Brain** into **Applications**.
2. Open it from Applications.

The Mac app is signed and notarized by Apple, so it opens without a security warning.

**Updating from an older version?** The first time you open it, your Mac may ask whether Agent Brain can use items in your keychain. Type your Mac login password and click **Always Allow** on each prompt. This happens once.

### Windows

The Windows installer isn't code-signed yet, so a browser download shows a blue "Windows protected your PC" screen. Two ways round it:

**No warning:** paste this into PowerShell. It downloads the latest installer and starts it.

```powershell
irm https://github.com/Sandstorm3211/BenAI-OS-releases/releases/latest/download/Agent-Brain-windows-setup.exe -OutFile $env:TEMP\AgentBrainSetup.exe; Start-Process $env:TEMP\AgentBrainSetup.exe
```

**From the browser:** on the blue screen, click **More info**, then **Run anyway**.

The installer sets Agent Brain up for your user only, so it doesn't need admin rights.

### Linux

- **AppImage:** make it executable (`chmod +x Agent-Brain-linux.AppImage`) and run it.
- **.deb:** `sudo apt install ./Agent-Brain-linux.deb`
- **.rpm:** `sudo dnf install ./Agent-Brain-linux.rpm`

## Updates

Agent Brain updates itself. When a new version is out, the app downloads it, installs it and restarts itself. You can check your version, or check for an update, under **Account Settings → About**.

## Connect Claude

Open **Vault Settings → MCP** in the app and create a token. The app shows the command to connect Claude Code. On Windows PowerShell, paste it as one line and remove the `\` at the line break.

## Help

Visit [benaios.com](https://benaios.com).
