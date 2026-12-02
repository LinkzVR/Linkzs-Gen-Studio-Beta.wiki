# Animate

Animate turns **one finished picture into a short clip**. Your picture is **frame one**, so the clip keeps your composition, characters and lighting, and only moves what you describe.

## Getting a picture into Animate

- Open a picture from **Recent** or the **Media Library** and click **Animate**, or
- drop, paste or choose a picture on the Animate page.

## Engine

| Engine | Needs | Length | Notes |
|---|---|---|---|
| **Grok Imagine** | an xAI key | up to 15 s | Your picture is the first frame; Grok moves only what the action describes. The clip keeps the picture's shape. |
| **Local ComfyUI (MiniMax)** | [local ComfyUI](Local-ComfyUI-Setup) with MiniMax | up to 24 s | Face, style, lighting, background and camera stay for the whole clip. |

The app starts on **Local ComfyUI** if it finds one, otherwise on **Grok**, and remembers what you pick. The **Explicit anatomy** option is only available on Local ComfyUI.

## Making a clip

1. Pick the **Engine**.
2. Describe the **action**: what moves, in order, and how the camera moves. For example: *"she turns toward the window and smiles as the rain picks up; slow push-in"*.
3. Click **Finalize Prompt**. It rewrites your action into a motion prompt for the engine you picked, with the action in time order, one camera move and the end pose.
4. Set the **length** and **video quality**.
5. Click **Generate**.

A 6-second 720p Grok clip usually takes about 30 seconds. Longer and higher-quality clips take longer and cost more. Finished clips show under **Recent videos** and in the **Media Library**.

## Tips

- **Describe motion, not the picture.** The picture already sets the scene. Say what changes.
- **One camera move per clip** works best ("slow push-in", "pan left").
- **Quoted speech and sign text are kept**, for example `says "see you tomorrow"`.
- Want no sound on a Grok clip? Tick **No audio**.
