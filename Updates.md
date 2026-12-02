# Updates

The app updates itself.

## How it works

1. Each time it starts, the app checks this repository for a newer beta.
2. If there is one, a **banner** appears in the app.
3. Click **Install and restart**. The app downloads the new EXE, **checks its SHA-256**, replaces itself and restarts.

Your keys, sheets and pictures aren't touched; they live in a separate folder (see [Privacy and Your Files](Privacy-and-Your-Files)). The app only ever offers a **newer** beta, never an older one.

## If the check fails

If the app can't check for updates, it says so ("Couldn't check for updates: …") and offers **Check again**. The reason is also written to `%LOCALAPPDATA%\LinkzGenStudio\logs\launcher.log`.

**On a build older than 0.9B.11?** Those could fail silently on some new PCs. Download the latest EXE once from the **[latest release](https://github.com/LinkzVR/Linkzs-Gen-Studio-Beta/releases/latest)** and replace your old one. From then on the app updates itself.

## Updating by hand

You can also download the latest `LinkzGenStudio.exe` from the [releases page](https://github.com/LinkzVR/Linkzs-Gen-Studio-Beta/releases/latest) and replace your old EXE. Close the app first.

## Which version am I on?

The version shows in the app's header, for example **v0.9B.15**. See **[Release History](Release-History)** for what changed.
