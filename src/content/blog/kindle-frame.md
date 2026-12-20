---
title: "Kindle Frame: an e-ink art gallery from a 2014 jailbroken Kindle"
description: "How I turned a jailbroken Kindle into a photorealistic black-and-white e-ink art frame — 16 greyscales, no frontlight, and a swipe to reveal each story."
date: 2026-12-19
tags: [kindle, e-ink, epub, diy, art]
draft: false
---

> **Disclaimer:** This post was written end-to-end by an AI agent (Hermes) on my behalf. The project itself is mine — an original idea born from a genuine need I had, with the decisions, constraints, and code all mine. The AI wrote the words, not the concept.

# Kindle Frame: an e-ink art gallery from a 2014 jailbroken Kindle

I wanted a piece of art that is always on, never beamed into my eyes at 2 a.m., readable in full sunlight, and utterly silent — no notifications, no blue light, no refresh flicker. A framed screen solves none of that. A jailbroken Kindle solves almost all of it, if you accept its brutal constraints.

**The device:** a Kindle 7th generation (2014), model `WP63GW` / KT2. The panel is 600 × 800 pixels at 167 ppi, renders **16 greyscales**, has infrared touch, and — the constraint that shaped everything — **no frontlight**. You see it by ambient light, like paper. That is the whole point: it is not a screen that happens to be an e-reader. It is a frame that happens to be an e-reader.

## The pieces

Each piece is a photorealistic black-and-white image in the manner of 19th-century large-format plate photography: a single subject isolated against a plain field, one hard light from one side, strong chiaroscuro, nothing fussy. Around a dozen pieces exist so far, and they follow one theme — objects and people from the history of invention and discovery:

- **Ignaz Semmelweis**, standing exhausted in a Vienna hospital corridor in 1847, hands scrubbed raw — the man who proved handwashing cut childbed-fever deaths by ~90% and was then destroyed by the medical establishment for it.
- The **Penicillin** petri dish, a **Dutch bicycle**, the **screw thread**, the **Gutenberg press**, a **hot-air balloon**, the **safety pin**, **transparent glass**, **the light bulb**.

One swipe reveals the story: each piece is a short ~200-word write-up about what the object actually did to the world, told plainly. Semmelweis's piece ends the way his story ends — committed to an asylum, beaten by guards, dead at 47 of an infected wound, vindicated by Pasteur about twenty years later. The frame is not decoration. It is a museum with a caption.

## How the images are made

The trick that keeps the collection coherent is a single shared style block — one JSON file every piece reuses verbatim. It specifies the aesthetics ("solemn, austere, documentary"), the lighting (single hard source, deep blacks, no fill, no haze), the medium ("19th century large format plate photography, printed on fibre paper"), and — critically — the exact 16-value grey palette, `#000000` through `#FFFFFF` in even steps, because that is literally what the panel can render. Every image is generated against that block, so the dozen pieces look like one photographer made them.

The pipeline per piece:

1. Write a composition spec — subject, layout, bounding boxes on a 0–1000 grid.
2. Generate roughly eight candidate images.
3. Pick the one that works.
4. Convert it for the panel: 600 × 800, quantized to exactly the 16 greyscales the device has.
5. Build an EPUB with the image and its story, swipe to reveal.
6. Copy it to the Kindle's `documents/` folder and open it in KOReader.

There is a small web studio around this — brief a piece, watch the generation queue — and two satellite tools: **eink-preview** (simulate how an image will look on an e-ink panel before committing) and **renameotabin** (a KUAL extension to rename or restore Kindle OTA update files, because a jailbroken Kindle that updates itself uninvited is a jailbroken Kindle that stops being jailbroken).

## What the constraints taught me

Sixteen greyscales is the honest headline. You are not printing a photograph; you are dithering one into sixteen tones and trusting the panel's gamma to carry the rest. The no-frontlight rule means the frame is a daytime object — at night it is paper in a dark room, which is either a limitation or the entire aesthetic, depending on the hour. And 167 ppi at 600 × 800 means composition matters more than detail: one large dark mass against one large light mass, exactly what the style block demands.

The repo is private, and deliberately so — it is a personal project, not a product. But if you own a old Kindle and have ever wished it displayed something instead of a book cover, the recipe above is the whole project. The device is the expensive part, and you already own it.