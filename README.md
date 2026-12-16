# Primordia playtest builds

Playtest builds of the Primordia mod (Minecraft 1.21.1, NeoForge). The source code is private; this repo only holds the jars.

## How to play (Mac)

1. Install Prism Launcher from https://prismlauncher.org, open it and sign in with your Minecraft account.
2. Download **[Play-Primordia.zip](https://github.com/fishmasterer/primordia-builds/raw/main/Play-Primordia.zip)**. Your Mac unzips it into an app called **Play Primordia** (if it doesn't, double-click the zip). Drag the app into your Applications folder or onto your Dock.
3. Double-click **Play Primordia**. The first time, macOS says it can't check the app. Click **Done** (or **OK**), open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to "Play Primordia", then confirm. On older Macs you can instead right-click the app and choose **Open**. You only do this once.

From then on, just double-click Play Primordia. No Terminal window opens: it quietly gets the newest Primordia build, sets up a "Primordia" instance in Prism by itself, and starts the game. A small box tells you what's new when there's an update. The first start takes a few minutes while Prism downloads Minecraft.

If something goes wrong, a box says what to do. A log of the last run is in `~/Library/Logs/Play Primordia.log`.

(The older `Play Primordia.command` still works, but the app is easier.)
