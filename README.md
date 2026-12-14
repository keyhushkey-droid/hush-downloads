# Hush downloads

Installers for the Hush desktop app (Windows and Mac). Get them from the **Releases** page,
or from the Download button on hushkey.netlify.app.

The app opens hushkey.netlify.app in its own window, so it always has the newest features.

## First launch (the app isn't code-signed yet)
- **Windows:** "Windows protected your PC" → **More info** → **Run anyway**.
- **Mac:** System Settings → Privacy & Security → **Open Anyway**.

## How this repo works
The installers are stored in `parts/` in pieces (GitHub limits single files to 100 MB).
On every push, the **Publish installers** workflow joins them, checks them, and publishes the release.
