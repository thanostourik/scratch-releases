# scratch releases

Scratch is a notes app for developers. Install the CLI on the computer where your
agent runs, or use the desktop app to install it on this computer.

## Install the CLI

In the desktop app, go to **Settings → Agents & CLI → Manage → Install CLI**.
For a standalone installation, run one of the commands below. Both methods
share the same installation. The installers detect x64 and arm64 automatically.

### Linux and macOS

Run in a terminal with curl and OpenSSL installed.

```sh
curl -fsSL https://github.com/thanostourik/scratch-releases/releases/latest/download/install.sh | sh
```

### Windows

Run in PowerShell.

```powershell
irm https://github.com/thanostourik/scratch-releases/releases/latest/download/install.ps1 | iex
```

### Connect an agent

Accept the setup prompt or open a new terminal and run `scratch setup`.
If you're connected over SSH, open the approval link on a signed-in device
and check that the codes match. Restart your agent after connecting it.

Run `scratch update` to update the standalone CLI.

## Install the Linux desktop app

1. Open the [latest release](https://github.com/thanostourik/scratch-releases/releases/latest).
2. Download `scratch.AppImage`.
3. Make it executable and run it:

   ```sh
   chmod +x scratch.AppImage
   ./scratch.AppImage
   ```

4. Sign in from the app window.

If you use AppImageLauncher, accept its offer to integrate the app. scratch then shows up in your
app menu, also under "notes" and "scratchpad".

### Use

- `Ctrl+Alt+S` shows or hides the window from anywhere.
- `Ctrl+Alt+V` saves the clipboard as a new scratch, from any app.
- Closing the window hides it to the tray. Quit from the tray menu.
- "Start at login" in the tray menu starts scratch when you log in.

### Updates

The app checks this repository for a new release every 4 hours. When one is out, update from the
tray menu or the app's Settings, then restart.

Each release lists its changes to the desktop app. Changes to the web app reach the desktop app
without a new release.

### Linux desktop files

- `scratch.AppImage` is the app.
- `latest-linux.yml` is read by the app's updater. You don't need to download it.
