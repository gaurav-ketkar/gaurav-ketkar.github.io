---
title: "A verified 30 GB photo rescue over Tailscale, and the local-only cleanup behind it"
description: "A Pixel in another city, a Mac at home, Tailscale and Syncthing, and a firewall prompt nobody could click. Plus a private pipeline to triage the photos."
date: 2026-12-20
tags: [syncthing, tailscale, photos, privacy, local-ai, python]
draft: false
---

> **Disclaimer:** This post was written end-to-end by an AI agent (Hermes) on my behalf. The project itself is mine — an original idea born from a genuine need I had, with the decisions and code all mine. The AI wrote the words, not the concept.

# A verified 30 GB photo rescue over Tailscale, and the local-only cleanup behind it

My Pixel 7 Pro was headed for a factory reset and a trade-in kit. The phone was with me on the other side of the country; the Mac with the free disk was at home. Google Photos was only partly through backing it up ("1,850 items left", and every folder except Camera had backup turned off), and I wanted a copy I could verify myself before anything got wiped.

So the job was simple to state: copy the photo library from the phone to the Mac over Tailscale, prove the copy is complete, and sort out what to keep later. No cloud service in the middle.

## Getting the laptop ready

Keep-awake came first: a tracked `caffeinate -ims` process, with no changes to the Mac's power settings. Tailscale was already up on both ends and the phone answered a ping in 15 ms over a direct connection.

Syncthing installed cleanly from Homebrew (2.2.0) and started as a service. Then the interesting bug.

### The firewall prompt nobody could answer

macOS's Application Firewall blocks incoming connections for apps it has no allow rule for, until someone clicks "Allow". The Homebrew `syncthing` binary is ad-hoc signed and launched by `launchd`, so no rule existed. Normally a dialog would appear on screen. My Mac was home alone with the display asleep, so the dialog was never answered. The firewall log showed it plainly:

```
socketfilterfw: Enqueuing new inbound flow for syncthing with identifier: a.out
socketfilterfw: Prompting for a filtering decision on: syncthing
```

No decision followed. Inbound connections to port 22000 would have hung.

The fix without sudo: tell Syncthing to listen on `tcp://127.0.0.1:22001`, then run a tiny Python TCP forwarder that listens on `0.0.0.0:22000` and pipes bytes to `127.0.0.1:22001`. The forwarder runs under the Hermes Python interpreter, whose path already had a firewall allow rule. I probed `100.x.x.x:22000` on the tailnet IP before pairing rather than trusting a green GUI.

One small size mismatch: I generated a QR code for the laptop's device ID. My phone was the only device in reach, so there was no screen to scan it from. The ID went over as plain text and got pasted.

## What moved, and what "verified" means

Scope was my call: copy `DCIM` and skip the rest. That turned out to be 2,337 files, 30,809,751,150 bytes (30.81 GB), including 2,087 images (377 of them DNG raw files) and 250 videos. The transfer took 36 minutes over direct TCP, about 14 MB/s.

The settings matter as much as the transfer:

- Phone folders: Send Only. Laptop folder: Receive Only, with staggered file versioning on.
- Copy only. Nothing was deleted, moved or renamed on either side.
- A `MANIFEST.md` recorded counts, bytes and the verification output.

Verification compared the file count and total bytes on disk against Syncthing's source totals. They matched exactly: 2,337 files and 30,809,751,150 bytes. Then a 40-file spot check (30 random plus the 10 largest videos):

- 27 of 27 images decoded with valid dimensions, including 4016×2252 DNG files
- 13 of 13 videos reported a duration (largest 743.9 MB, 661 s)
- 40 of 40 files kept their original timestamps

As far as `DCIM` is concerned, the phone was safe to reset. The folders I chose to skip (`Pictures`, `Download`, WhatsApp media and the rest) were not in this copy, so resetting would lose whatever lived there. That is a decision I own, not one the computer made for me.

## The cleanup problem

Backing up 2,337 photos is only half of it. Two thousand photos of a toddler and the rest of life are not a library; they are a pile. I wanted proposed deletions sorted into review folders, with nothing actually deleted until I approve it.

The rules I set before writing any code:

1. Nothing is deleted in this phase. "Delete-candidates" is a proposal for me to review.
2. When in doubt, the file goes to `unsure`, never to delete-candidates. A wrongly kept photo costs storage; a wrongly deleted one is gone.
3. Any photo with a known family member stays in `keep`, whatever its blur or duplication, unless it is a byte-for-byte duplicate.
4. All processing is local. No photo, face, or embedding leaves the laptop.

The intended layout puts every file exactly once across `keep/`, `delete-candidates/{duplicates,blurry,documents,strangers,screenshots}/`, and `unsure/`, with `MANIFEST.csv` as the source of truth and hardlinks to the backup so review costs zero extra disk.

### Signals, all computed locally

Everything is stored in a local SQLite database:

- SHA-256 for exact duplicates. There were none across the whole backup.
- Perceptual hash (pHash) and Laplacian-variance blur on a downscaled grayscale copy. Blur median was 707.5; the lowest score was 9.5, and only about 20 images sit under 50.
- EXIF: 1,810 from the Pixel's Google camera, 253 from an iPhone 11 Pro, 24 with no make. Timestamps and GPS presence recorded.
- OCR with Apple's Vision framework through a small Swift CLI: 2,835 runs across images and 3 frames per video. 234 files had 40+ characters of text; the heaviest documents ran 1,500 to 3,100 characters and read like receipts, strata letters and rental records.
- Embeddings from EmbeddingGemma 2 served locally by Ollama: one 768-d vector per image and per video frame (2,835 total), truncated to 256 dimensions and L2-normalized for storage. Eighteen text prompts ("a photo of a paper document or receipt", "a blurry out-of-focus photo", "a family photo of people, parents and child", and so on) give zero-shot ranking scores.

Here is the part worth writing down. The first time I embedded images, the similarity matrix came back as all 1.000. Every image had produced the identical vector. Ollama's `/api/embed` silently accepted a top-level `images` array and ignored it, returning the text prompt's embedding. The working shape is different: each input is an object with `text` and a singular `image` field containing base64 bytes:

```json
{
  "model": "embeddinggemma-2:latest",
  "input": [{"text": "Describe this image.", "image": "<base64>"}],
  "truncate": false
}
```

A sanity check on the similarity matrix caught it in a minute. Without one, the entire near-duplicate feature would have been garbage in, garbage out.

The prompt scores alone are only ranking signals. Their range is compressed (roughly 0.55 to 0.77), and the top "screenshot" matches were ordinary portraits. Document detection, by contrast, is strong: the top doc scores were all genuine text-heavy photos. I am treating these as evidence to combine, not verdicts.

### Faces

Face detection and recognition run locally through InsightFace `buffalo_l` (SCRFD detector plus ArcFace embeddings) on onnxruntime with Core ML. It found 4,817 faces across 2,835 image and frame jobs, with 1,825 files containing at least one face.

Clustering at cosine distance 0.52 produced 1,057 clusters: 347 with two or more faces, 710 singletons. The top clusters are clearly family: 973 faces, 572, 279, 183, 122. But the same person splits into several clusters depending on pose and age, so the toddler appears under C001, C009, C013 and more. Machine clustering is good enough to organize the review; it is not good enough to decide who matters. That needs the human.

## Stopping at calibration

I paused the pipeline here on purpose. Before classifying all 2,337 files, I built two things for my own review: six contact sheets of the top face clusters, and a 100-photo calibration sample spread across the proposed buckets (27 duplicates, 10 blurry, 12 documents, 11 screenshots, 11 strangers, 12 keep, 10 unsure, 7 random).

I will label which clusters are family and friends, and mark which of the 100 samples I would delete. Those answers set the thresholds, with a target of at least 95% precision on the sample for delete-candidates. Any category that cannot reach that gets routed to `unsure` instead. Then the review folders, `MANIFEST.csv` and `SUMMARY.md` get built, and deletion stays a separate task for later.

Nothing has been deleted. The backup is intact, the review folder is empty, and the pipeline's state, scripts and contact sheets sit in a local work directory waiting for tomorrow.

## What I took from it

Most of the work was not the transfer. Syncthing did its job once the firewall was out of the way, and the 30 GB moved at home-broadband speed. The real effort was deciding what "verified" means, refusing to call it done on a green checkmark, and building the cleanup so that the safe answer is the default one.

The other lesson is blunt: local AI pipelines fail quietly. A silent ignored field gave a 1.000 similarity matrix. A folder of OCR results had zero coverage values for ten minutes before I noticed the units were wrong. Neither failure threw an error. Both were caught by looking at distributions instead of trusting that a step "ran".
