<p align="center"><img src="docs/images/hero.jpg" alt="Kriti's three tools: a coffee cup repainted as a bowl of strawberries, a line sketch turned into a stone cottage, and a castle without and with a taught paper style" width="100%"></p>

<h1 align="center">Kriti</h1>

<p align="center"><b>A photo editor built on Stable Diffusion, in one notebook.</b><br>
Repaint part of a photo, turn a sketch into a picture, or draw in a style you taught it.<br>
Runs on a free Colab or Kaggle GPU, and works from your phone.</p>

<p align="center">
<a href="https://colab.research.google.com/github/loki1205/kriti-ai/blob/main/photo_editor.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a>
<a href="https://kaggle.com/kernels/welcome?src=https://github.com/loki1205/kriti-ai/blob/main/photo_editor.ipynb"><img src="https://kaggle.com/static/images/open-in-kaggle.svg" alt="Open in Kaggle"></a>
</p>

<p align="center">
<a href="#see-it-in-action">See it in action</a> ·
<a href="#quick-start">Quick start</a> ·
<a href="#how-it-works">How it works</a> ·
<a href="#teach-it-your-own-style">Teach it your own style</a> ·
<a href="#limits">Limits</a>
</p>

---

Kriti (कृति, "a creation") is a learning project: a working image editor small enough to read from top to bottom. The notebook loads the models, trains a style and starts the app, and each part says what it does and why.

## What it does

- **Repaint.** Brush over part of a photo and type what should be there. Everything away from the brushed area stays your original photo, at its original size.
- **Sketch.** Draw a few black lines and describe them. The picture follows your lines, and a slider sets how closely.
- **My style.** The notebook teaches the model a cut-paper style from 16 pictures. You then see the same prompt and seed without and with the style, side by side.
- **Watch it appear out of static.** Each result keeps six in-between pictures, so you can see the noise turn into the image.
- **Samples included.** Every tool has something to try, so you don't need any photos to start.

## See it in action

### Repaint

The coffee cup is marked, and the prompt asks for a white bowl of strawberries. The saucer and the table don't change.

<img src="docs/images/repaint.jpg" alt="Repaint tab: a marked coffee cup on the left, and a before and after slider showing a white bowl with a strawberry on the right" width="100%">

### Sketch

A simple house and tree become a stone cottage at sunset. The roof, door, windows and tree land where they were drawn.

<img src="docs/images/sketch.jpg" alt="Sketch tab: a line drawing of a house and tree, and the stone cottage picture made from it" width="100%">

### My style

"A castle on a hill" isn't one of the style pictures, so the model has to combine what it knows about castles with the style it was taught.

<img src="docs/images/style.jpg" alt="My style tab: a castle as a normal photo on the left of the slider and in cut-paper style on the right" width="100%">

These are the 16 pictures that taught the style. They are drawn by code in the notebook:

<img src="docs/images/style-set.jpg" alt="Sixteen cut-paper pictures, including a boat, mountains, a house, a cactus, a fish, a lighthouse, a rocket and a bird" width="100%">

<sub>The app screenshots are from a real run with Stable Diffusion 1.5 on a free Colab T4 GPU. The banner is put together from those results.</sub>

## Quick start

You need a free Google Colab or Kaggle account. There is nothing to install on your computer.

1. Open the notebook with one of the badges above, or upload [`photo_editor.ipynb`](photo_editor.ipynb).
2. Turn on a GPU:

   | Where | Setting |
   | --- | --- |
   | Google Colab | **Runtime → Change runtime type → T4 GPU** |
   | Kaggle | **Accelerator → GPU T4 x2**, and turn **Internet** on (needs a verified phone number) |

3. Choose **Run all**. The first run takes about 10 minutes, including downloads and style training.
4. Open the `gradio.live` link printed under the last cell, on your computer or phone.

The app runs for as long as the notebook does, and each start gives a new link. Anyone with the link can use it, so set `PASSWORD` in the last cell before sharing it.

Colab doesn't always have a free GPU. If it says no GPU is available, try later or use Kaggle.

## How it works

All three tools run the same loop: start from noise, predict the noise, remove a little, repeat. They differ in what steers it.

```mermaid
flowchart LR
    Prompt["Your prompt"] --> CLIP["CLIP<br/>text encoder"]
    CLIP --> UNet["U-Net<br/>predicts the noise"]
    Noise["Random noise<br/>(the seed)"] --> UNet
    UNet -- "remove a little, repeat" --> UNet
    UNet --> VAE["VAE<br/>turns it into pixels"] --> Picture["Picture"]
    Mask["Repaint:<br/>photo + mask"] -.-> UNet
    Lines["Sketch:<br/>ControlNet"] -.-> UNet
    Style["My style:<br/>LoRA"] -.-> UNet
```

| Tool | What steers it | Model |
| --- | --- | --- |
| Repaint | The U-Net also sees the mask and the part of the photo being kept | [stable-diffusion-inpainting](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-inpainting) |
| Sketch | A ControlNet follows the lines | [control_v11p_sd15_scribble](https://huggingface.co/lllyasviel/control_v11p_sd15_scribble) |
| My style | A small LoRA nudges the frozen U-Net | [stable-diffusion-v1-5](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5) + a LoRA trained in the notebook |

- **It fits on one free GPU** because the three pipelines share one VAE and one text encoder, in half precision.
- **The style is tiny.** Training changes about 1.6 million numbers. The U-Net has about 860 million, and they stay frozen.
- **The photo stays sharp.** Only the repainted area is pasted back, with a soft edge, so the rest never goes through the model.
- **Results can be repeated.** Each one shows its seed. Use the same seed and settings to get the same picture.

## Teach it your own style

1. In section 3 of the notebook, replace `style_pictures` with your own: a dictionary of `"what is in the picture": image`, with 512 × 512 RGB images. 15 to 20 is a good start.
2. Delete the `my_style` folder if there is one, or the notebook loads the old style and skips training.
3. Run sections 4 to 6 again. `TRAIN_STEPS` sets how long it trains (800 by default).

Only use pictures you have the right to use.

## Limits

- Stable Diffusion 1.5 is an older, small model. Faces, hands, readable text and exact counts often go wrong. Trying another seed helps.
- It works at about 512 to 640 pixels, so a large repainted area looks softer than the photo around it.
- Prompts work best in English.
- The model's safety filter is on, and sometimes blocks a harmless picture.

## Built with

[Diffusers](https://github.com/huggingface/diffusers), [PEFT](https://github.com/huggingface/peft), [Transformers](https://github.com/huggingface/transformers), [Gradio](https://github.com/gradio-app/gradio) and PyTorch. The sample coffee photo comes with [scikit-image](https://scikit-image.org).

## Licence

The code is under the [MIT licence](LICENSE). The models are downloaded when you run the notebook and have their own licences. Stable Diffusion 1.5 uses CreativeML OpenRAIL-M, which has rules on how it may be used.
