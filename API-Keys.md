# API Keys

To make anything with the cloud engines, the app needs an **API key**. The other way to start is a [local ComfyUI](Local-ComfyUI-Setup) install. Until one of those is set up, **Generate**, **Animate** and **Prompt Gen** stay greyed out.

## API keys are not the websites

**grok.com** and **chatgpt.com** are consumer websites. A SuperGrok or ChatGPT Plus plan pays for that website only. **It does not work in this app.**

An **API key** comes from a *developer* account:

- **Creating a key is free.**
- Every image and clip you make is billed to that developer account, at the provider's API prices.
- You add credit up front, so you can't overspend.

## Which key do I need?

| Key | Get it from | What it does | Needed? |
|---|---|---|---|
| **xAI** | [console.x.ai](https://console.x.ai) | Grok Imagine images and clips, including Animate on Grok | One of xAI or OpenAI |
| **OpenAI** | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) | GPT Image pictures | One of xAI or OpenAI |
| **Anthropic (Claude)** | [console.anthropic.com](https://console.anthropic.com) | Writes and polishes your prompts (Enhance, Finalize). Doesn't make pictures. | Optional |

**Either the xAI or the OpenAI key is enough to start.** With both, you can switch engines and compare. Enhance uses Claude first if you've added a key, then GPT, then xAI.

## Making a key

The steps are the same on each console:

1. Sign in, or create a developer account.
2. Open **API Keys** and click **Create** (or **Create new secret key**).
3. Add a few dollars of credit in the console's billing section.
4. **Copy the key right away.** Most consoles only show it once.

The [API keys video](https://linkzhq.com/studio/#start) on the website walks through this step by step.

## Adding the key to the app

1. Click **Settings** in the menu.
2. Paste each key into its box (**xAI / Grok key**, **OpenAI / GPT key**, **Anthropic / Claude key**).
3. Click **Save**.

The **Grok** and **GPT** dots at the bottom of the menu turn green, and Generate unlocks.

Saved keys are **never shown again**, not even to you. To change a key, paste the new one and click Save. Keys stay on your PC. See **[Privacy and Your Files](Privacy-and-Your-Files)**.

## What does it cost?

You pay the provider's own API price for each image or clip, on your own account. The app adds nothing on top. Video costs much more than still images, and longer or higher-resolution clips cost more. Check each provider's pricing page for current prices.

Anything you run on **[local ComfyUI](Local-ComfyUI-Setup)** uses your own GPU, with no per-image bill.

**Next:** [Getting Started](Getting-Started)
