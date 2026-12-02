# Installing

There's no installer. The beta is a single file, `LinkzGenStudio.exe`.

## What you need

- **Windows 10 or 11.** Mac and Linux aren't supported yet.
- **Microsoft Edge.** It's already on Windows. The app opens in its own Edge window.
- **An internet connection** for the cloud engines (Grok, GPT), updates and the tutorial video.

You **don't** need Python or a strong graphics card. A strong NVIDIA card only matters if you add [local ComfyUI](Local-ComfyUI-Setup).

## Download

1. Open the **[latest release](https://github.com/LinkzVR/Linkzs-Gen-Studio-Beta/releases/latest)**, or click **Download for Windows** on [linkzhq.com/studio](https://linkzhq.com/studio).
2. Download **`LinkzGenStudio.exe`**.
3. Put it anywhere you like, for example your Desktop or a `Gen Studio` folder.
4. Double-click it.

A loading screen ("Starting the studio…") shows while it starts. The studio then opens in its own window.

## "Windows protected your PC"

The beta isn't code-signed yet, so Windows SmartScreen warns about it the first time you run it. This is normal for new, unsigned apps.

1. Click **More info**.
2. Click **Run anyway**.

You only need to do this once per version.

## Checking the file (optional)

Every release lists the file's **SHA-256** in its notes. The website shows it too, in the Beta section. To check your download, open PowerShell in the folder with the EXE and run:

```powershell
Get-FileHash .\LinkzGenStudio.exe -Algorithm SHA256
```

The hash it prints should match the one in the release notes.

## Window size

A display at 1920×1080 or smaller opens the app maximized. A larger display opens a 1920×1080 window. You can resize it, and the **View size** buttons at the bottom of the menu zoom the app in or out.

## Closing the app

Close the app window and the studio shuts down a few seconds later. Nothing is left running in Task Manager.

## Uninstalling

1. Delete `LinkzGenStudio.exe`.
2. If you also want your keys, sheets and pictures gone, delete `%LOCALAPPDATA%\LinkzGenStudio`. See **[Privacy and Your Files](Privacy-and-Your-Files)**.

**Next:** [API Keys](API-Keys)
