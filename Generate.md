# Generate

Generate makes **images or clips from a prompt**. You can also edit a picture you already have, or put several of your characters into one shot.

## The basics

| Control | What it does |
|---|---|
| **Provider** | Which engine makes it: **Grok (xAI Imagine)**, **GPT (OpenAI)** or **Local ComfyUI** |
| **Mode** | **Image** or **Video** |
| **Prompt** | What you want to see |
| **Enhance prompt** | Rewrites your idea into a full prompt written for the engine you picked |
| **Aspect / quality** | Picture shape and quality, where the engine supports them |
| **Generate** | Makes it. The result shows under **Result** and is saved to **Recent** |

Click any picture in **Recent** to open it full size. From there you can **Animate** it, **Regenerate** it, **Use Prompt** to load its prompt again, **Copy Prompt** or **Copy image**.

## Enhance

Write a rough idea and click **Enhance prompt**. It writes a detailed version for the selected engine. The status line says which model wrote it.

- **With GPT in Image mode,** Enhance looks at the character sheets you picked and writes a **full brief**: one section per character (what to keep from their sheet, exact tail count, outfit), then setting, framing, lighting, style and mood, with a checklist at the end. It also swaps the few words GPT refuses for close ones it accepts, and keeps the rest of your look as you wrote it.
- **Enhance + looks** also weaves in each chosen character's body and face looks from their written text prompt (not their clothing).
- Enhance runs on Claude if you've added a key, then GPT, then xAI.

## Adding your characters

- **My OC reference** picks a sheet from your main character's library.
- **Characters**: type a name and press **Enter** to add anyone from your libraries. Your 8 most recent characters come first.
  - A character joins with their **favourite** sheet, or the one you used last for them.
  - Click the name on their chip to switch sheets, with big previews. **×** removes them.
- Ask for them **by name** in your prompt: *"add Aria and Bex in the background"*.

**How many characters fit in one picture** depends on the engine. The counter shows the limit, and extra sheets are marked **Not sent**.

| Engine | Character images |
|---|---|
| GPT | up to 8 |
| Grok | up to 3 |
| Local ComfyUI | 1 per stack (2 when editing a picture) |

A dropped picture (see below) uses one of those slots.

**Use Text Prompt** sends each character's written description instead of their sheet image. This only applies to characters that have one; see [Characters and Reference Sheets](Characters-and-Reference-Sheets).

## Editing your own picture

In **Image** mode, give Generate a picture to edit:

- drop it on the panel, or
- paste it (Ctrl+V), or
- click the box to choose a file, or
- drag a picture from the app's own gallery or viewer.

Your picture becomes **image 1** and **keeps its own shape**, so a 4:3 picture stays 4:3. Then describe the change:

- *"change her jacket to a red raincoat"*
- *"make it night with neon signs"*
- *"add these characters at the bar"* (pick their sheets first)

Everyone already in the picture stays as they are: same face, skin, fur and markings. Clothes and pose change only if you ask. While a picture is loaded, Enhance rewrites only your edit request, not a whole new scene.

Editing works on GPT, Grok and Local ComfyUI. On ComfyUI, edits run on FLUX.2 Klein 9B; see [Local ComfyUI Setup](Local-ComfyUI-Setup).

## Video mode

Set **Mode** to **Video** to make a clip straight from a prompt.

- **Grok video:** up to 15 seconds, 1080p for text-to-video and image-to-video (720p with character references). A 15-second clip can take several minutes.
- **Local ComfyUI video:** up to 24 seconds.
- **No audio** and **No voice or speech** appear in Video mode only.

To animate a picture you already made, **[Animate](Animate)** gives you more control.

## Tips

- **Compare engines.** Generate the same prompt on Grok and GPT. They have different strengths.
- **Name the shape in the prompt** ("16:9", "2:3", "9:16"), or use the Aspect menu.
- **Clear sheets work best.** A clean reference sheet with the character's front and back views gives the most consistent results.
