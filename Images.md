# Images

Since 0.6.0 the model reads images: **PNG, JPEG and WebP** (WebP since 0.6.1) in chat messages, several per message and per conversation. It is
**off by default**; off, nothing of it loads and text answers are byte for byte what they were.

## Turning it on

Setup asks: *Image input (PNG, JPEG and WebP in chat messages)?* (`--images on|off` for scripts). Or later:

```bash
./neo config images on
./neo restart
```

That finds or downloads the **image projector** (`mmproj-Qwen4-35B-A3B-BF16.gguf`, 0.9 GB), after asking. It comes from
the ISTA-DASLab release at the same pinned revision as the model, and its SHA-256 is checked. `./neo config images off`
turns it off again. `./neo status` and `./neo doctor` say whether it is on.

## Sending an image

OpenAI style: `image_url` parts with a base64 data URL (`data:image/png;base64,...`, or `image/jpeg`, `image/webp`).
WebP may be lossy or lossless. Transparency is ignored, as the model's own processor ignores it.

```json
{"messages": [{"role": "user", "content": [
  {"type": "text", "text": "What does this chart show?"},
  {"type": "image_url", "image_url": {"url": "data:image/png;base64,iVBORw0KGgo..."}}]}]}
```

On the Anthropic endpoint, `image` blocks with a base64 source (PNG, JPEG or WebP), or a `url` source with `image_fetch`
on; an image inside a tool result follows the result in the prompt, since the model reads images in user turns. See
[[API]].

The server fetches `http(s)` URLs only when `image_fetch` is on. It never does by default, because a server that fetches
URLs for its clients can be made to reach addresses they cannot.

## Where it runs

Since 0.11.1 the image encoder (447M parameters) runs on **the card that reads the prompt**. It takes no VRAM from the text model: its 27 layers
pass one after the other through the memory in which prompts are read, which is free at that moment. Its weights are in system memory once,
whatever the number of cards: the 0.9 GB file itself, and a transfer buffer of 32 MB. While a card encodes an image, the other conversations on it
wait, about half a second; their answers are the same to the last bit.

`./neo config image_encoder processor` (Advanced, Images, on the web page, where it applies at once) runs it on the processor as before
0.11.1: seconds instead of tenths of a second, and 1.8 GB more memory, but the card's other conversations go on meanwhile. The processor also
steps in by itself when a card cannot take an image. The results are the same but for rounding (a relative difference of 0.00003).

## Sizes

Each image is resized as the model's own processor does it, to a multiple of 32 pixels, and becomes **one token per 32x32
pixels**: a 320x240 image is 80 tokens. Larger images are scaled down, keeping their shape, to at most 480 tokens (about
700x700 pixels), so that one encodes in seconds. `image_max_tokens` changes the cap (64 to 768): fewer reads faster, more
keeps detail.

## Encode time

By image size, on a P100 and on an i9-7900X (10 cores):

| image | tokens | on the card | processor, AVX-512 |
| --- | ---: | ---: | ---: |
| 320x240 | 80 | 0.19 s | 1.7 s |
| 640x480 | 300 | 0.33 s | 4.4 s |
| 768x576 | 432 | 0.44 s | 6.8 s |
| 1024x768 | 450 (scaled) | 0.61 s | 7.1 s |
| 1920x400 | 480 (scaled) | 0.54 s | 7.7 s |

**Processors without AVX2** (Intel before 2013, such as the Xeon E5 v1 and v2) needed more than two minutes for a photo on 10 cores, and more on
fewer. With the card doing it, the processor only decodes and resizes the picture. A card on a PCIe 3.0 x8 link needs a little longer, since the
encoder's 0.9 GB cross it for every image, and so does a card with a long context, which reads prompts in small steps (0.9 s at 512 tokens a
step).

The chart shows the **processor** alone, with AVX-512 and with AVX2, as measured for 0.6.0:

![Encode time by image size, AVX-512 and AVX2](https://raw.githubusercontent.com/JahadTK/Project-Neo/main/docs/images/wiki/neo-image-encode.png)

## Against llama.cpp

The encoder was checked stage by stage against llama.cpp's, on photos, screenshots, charts and diagrams. Given the same
exact fp32 weights, the two agree to fp32 rounding: the final embeddings differ by a relative RMS of 0.0002 to 0.0027
(cosine 0.99999636 to 0.99999998). With the BF16 projector as released, llama.cpp rounds its activations to BF16, and the
cosine is 0.9996 or better.

The answers about an image are as close to llama.cpp's as the answers about text: over 11 images, 48 answer tokens each,
the KL divergence from llama.cpp is 0.006 to 0.039 nats a token (the same answer as plain text: 0.023), and it is about the
same whether the image comes from Neo's encoder or from llama.cpp's, so what difference there is comes from the text model,
not from the image.

![Images against llama.cpp](https://raw.githubusercontent.com/JahadTK/Project-Neo/v0.8.0/docs/images/wiki/neo-image-agreement.png)

## An image is read once

An image is encoded when its part of the prompt is read, and only then. A conversation that goes on, comes back after
another one, or moves to another card keeps its images where they were read. Recently encoded images are also kept for a
while (`image_cache_mb`, 256 MB), so the same picture in a new conversation is not encoded again either.

A conversation with images is stored, parked and handed between cards like any other.

## What is refused

With HTTP 400 and a message that names the image:

- GIF, animated WebP and other formats: convert them to PNG, JPEG or WebP;
- a file that is cut off or damaged;
- more than 50 megapixels, a side over 32,768 pixels, or sides more than 200 times apart;
- a file over `image_max_mb` (20 MB by default);
- images in other than user messages. (Images in a tool result are read on the Messages and Responses APIs, not in chat
  completions.)

An image that cannot be read always fails the request; it is never dropped.

## Settings

All in `neo.conf`, with `./neo config NAME VALUE` or on the [[Web page]]'s Advanced tab. See [[Configuration]].

| name | default | what | applies |
| --- | --- | --- | --- |
| `images` | `off` | image input on or off | restart |
| `image_max_tokens` | `480` | the most tokens one image becomes (64 to 768); larger images are scaled down | restart |
| `image_max_mb` | `20` | the largest image file accepted, in MB (1 to 200) | at once |
| `image_cache_mb` | `256` | memory for recently read images, in MB, so a repeated image is not read again | restart |
| `image_fetch` | `off` | `on` fetches images given as http(s) addresses; `off` accepts only images sent with the request | at once |
| `image_encoder` | `card` | where images are encoded: `card` or `processor` (0.11.1) | at once |
| `image_threads` | `auto` | processor threads for images: `auto` (one per core) or a number; on the card they only decode and resize | restart |
| `projector_file` | *(empty)* | the image projector's file, if it is not next to the model | restart |

## Seeing what it did

When a request has images, its `timings` say what happened to them:

| field | |
| --- | --- |
| `images` | the images in the request |
| `images_encoded` | encoded for this request |
| `images_cached` | taken from the recently read images |
| `images_reused` | already read earlier in the conversation |
| `image_encode_ms` | the time the encoder took |
