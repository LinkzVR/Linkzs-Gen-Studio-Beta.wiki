# Troubleshooting and FAQ

## Getting started

**Do I need a beta code?**
No. Since **0.9B.15** the beta is open to everyone, with no code and no time limit. If an older build asks for a code, [update](Updates) or download the latest build.

**Windows says "Windows protected your PC".**
Normal for a new, unsigned app. Click **More info**, then **Run anyway**. You can [check the file's SHA-256](Installing#checking-the-file-optional).

**Generate, Animate and Prompt Gen are greyed out.**
No key is saved yet. Add an xAI or OpenAI key in **Settings** and click **Save** (see [API Keys](API-Keys)), or set up [local ComfyUI](Local-ComfyUI-Setup).

**My ChatGPT Plus / SuperGrok plan doesn't work.**
Those plans pay for the websites only. The app needs a developer **API key**; see [API Keys](API-Keys).

**Does it work on Mac or Linux?**
Not yet. Windows 10 and 11 only.

**Do I need a strong graphics card?**
Not with an API key: the work runs in the cloud. A strong NVIDIA card only matters for [local ComfyUI](Local-ComfyUI-Setup).

## Generating

**What does it cost?**
Cloud images and clips are billed per use on your own xAI or OpenAI account, at their API prices. Local ComfyUI uses your own GPU, with no per-image bill.

**A generation failed or was refused.**
Each provider has its own content rules. Read the message in the Result panel. Try rewording, or click **Enhance prompt**: for GPT it swaps the words GPT refuses for ones it accepts. Also check you have credit left on that provider's console.

**My character doesn't look right.**
- Use a clear sheet with front and back views (see [what makes a good sheet](Characters-and-Reference-Sheets#what-makes-a-good-sheet)).
- Pick the right sheet for the outfit you want.
- Name important details in the prompt ("two tails", "spots on her arms").
- Try the other engine. GPT holds more characters (up to 8) than Grok (3).

**Some characters are marked "Not sent".**
The engine's limit was reached. See [Generate → Adding your characters](Generate#adding-your-characters).

**A video takes a long time.**
Long, high-resolution clips can take several minutes, especially on Grok. A 6-second 720p clip usually takes about 30 seconds.

## The app

**The Getting Started Tutorial says "The video couldn't load".**
The video plays from linkzhq.com, so the tutorial window needs an internet connection. You can also [watch it on the website](https://linkzhq.com/studio/#getting-started).

**The app never offers an update.**
See [Updates → If the check fails](Updates#if-the-check-fails).

**The app is still in Task Manager after I close it.**
Builds from 0.9B.7 on close a few seconds after the window does. On an older build, update.

**Where are my pictures?**
In the **Media Library**, and on disk in `%LOCALAPPDATA%\LinkzGenStudio`. See [Privacy and Your Files](Privacy-and-Your-Files).

**Why are Easy Director, Advanced Director and Director Review greyed out?**
The Director, which turns a song into a full music video, is still locked in the beta while it settles. It's coming later.

## Reporting a bug

Message **linkz.vr** on Discord with:

- a **screenshot**,
- roughly **what you clicked**,
- your **version** (in the app's header), and
- if you can, `%LOCALAPPDATA%\LinkzGenStudio\logs\launcher.log`.

**Never share your API keys or your `.env` file.**
