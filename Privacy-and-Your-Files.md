# Privacy and Your Files

## Where everything is kept

Everything stays **on your PC**, in:

```
%LOCALAPPDATA%\LinkzGenStudio
```

Paste that into the File Explorer address bar to open it. It holds:

- your **API keys** (in a local `.env` file),
- your **character libraries** and reference sheets,
- your **pictures and clips**,
- **logs** (`logs\launcher.log`, `logs\server.log`), and
- the app window's private Edge profile (`edge-profile`).

Replacing or updating the EXE doesn't touch this folder.

## Your keys

- Keys are saved only on your PC. Once saved, they're **never shown again**, not even in Settings.
- They're sent only to the provider they belong to (xAI, OpenAI, Anthropic, Hugging Face, CivitAI).

## What gets sent where

When you generate, **your prompt and the sheets you attached go only to the engine you picked for that job**. Anything you run on **Local ComfyUI** stays on your PC.

Cloud providers handle your requests under their own terms and policies.

## The app window and your browser

The app opens in its **own Microsoft Edge window** with a separate profile. Since **0.9B.12**, sync is off for that window, so it doesn't copy your Microsoft account's passwords, autofill, bookmarks or history.

**Ran a build older than 0.9B.12?** Edge may have synced your account data into the app's profile. To remove it:

1. Close the app.
2. Delete `%LOCALAPPDATA%\LinkzGenStudio\edge-profile`.

You only lose the welcome screen state and your zoom level.

## Removing everything

Delete `LinkzGenStudio.exe` and the `%LOCALAPPDATA%\LinkzGenStudio` folder. **This deletes your sheets, pictures and clips too.** Copy out anything you want to keep first.
