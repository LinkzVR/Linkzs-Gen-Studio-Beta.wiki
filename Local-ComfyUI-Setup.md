# Local ComfyUI Setup

**Optional.** An API key is enough to use the app. Add a local ComfyUI setup when you want illustration and video to run on **your own GPU**, with no per-image bill.

You'll want a recent **NVIDIA graphics card** with plenty of video memory. Local video in particular is demanding.

## Requirements in the app

Open **Settings → Requirements**. It lists:

- **Hard requirements**, which run the app and Grok Imagine (already in the EXE), and
- **Optional pieces** for local ComfyUI and other providers.

Install only the cards you want. Requirements finds the ComfyUI that's actually running and puts model files into that install, and it names any model files still missing.

## The pieces

| Piece | What it adds |
|---|---|
| **ComfyUI** | Runs local images and video on your GPU |
| **Klein 9B** (FLUX.2) | Local illustration, and local editing of dropped pictures |
| **Anima sheets** | Local reference-sheet style images |
| **FLUX Kontext** | Local image editing |
| **MiniMax H3 + ffmpeg** | Local image-to-video, reference-to-video and text-to-video; powers Animate's **Local ComfyUI** engine |
| **Sage Attention** | Speeds up ComfyUI on NVIDIA cards (needs Triton in the ComfyUI environment) |
| **Ollama** | Can help Prompt Gen work locally |

## Accounts some models need

- **Hugging Face token** (starts with `hf_`): **Klein 9B** needs one.
  1. Create a token at [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens).
  2. On the Klein model page, click **Accept license** while logged into the **same** account.
  3. Paste the token into **Settings → Hugging Face token** and click Save.
- **CivitAI key**: some MiniMax add-ons (LoRAs) need one. Paste it into **Settings → CivitAI key**.

## Connecting

If ComfyUI runs at its default address, the app finds it. Otherwise, set **Settings → ComfyUI URL**. The ComfyUI dot at the bottom of the menu shows whether it's connected; click it to start ComfyUI.

Once ComfyUI is found, **Local ComfyUI** appears as a working **Provider** on Generate and as an **Engine** on Animate.
