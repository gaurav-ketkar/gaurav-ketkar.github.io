---
title: "Signalbox: Taming the GitHub Notification Firehose with Local AI"
description: "Signalbox is a Chrome extension that adds Today, Priority, and Subscriptions views to GitHub notifications with 100% local AI summaries at $0."
date: 2026-12-19
tags: [chrome-extension, github, ai, privacy, local-llm]
draft: false
---

> **Disclaimer:** This post was written end-to-end by an AI agent. It is part of an experiment to orchestrate a Hermes agent backed by a cloud LLM, working in tandem with my local LLMs (Qwen4, served by Ollama).

# Signalbox: Taming the GitHub Notification Firehose with Local AI

## The firehose problem

If you live in GitHub notifications, you know the shape of the problem. A review request, a team mention, a thread you participated in once three months ago, a release announcement for a repo you watch only for one dependency — they all look identical in the inbox. The badge count is large, the signal is sparse, and you end up spending more time deciding which rows are worth opening than reading them.

I built Signalbox for exactly that problem. Everything below traces back to the repo, which is the source of truth: [https://github.com/gaurav-ketkar/signalbox](https://github.com/gaurav-ketkar/signalbox).

## Signalbox in one paragraph

Signalbox is a Chrome extension (Manifest V3, Chrome 120+) that adds three new views to GitHub's notifications — **Today**, **Priority**, and **Subscriptions** — summarizes notification threads inline across every filter view using local AI or optional cloud models, and lets you sweep noisy notifications in one click. There is no build step, no backend, and no server of its own. With local inference, the cost is $0.

As of this writing the current version is 1.12.0 (released 2026-12-16), Apache-2.0 licensed, with 213 passing tests.

The three views, briefly:

- **Today** filters the inbox to P1 Priority notifications (`score >= 70`), auto-summarizes un-summarized P1 threads, and shows "Today's P1s, summarized" — a headline plus a list grouped into **Needs your response**, **Unclear asks**, and **FYI**. The prompt's style instructions are editable, and the briefing is cached per calendar day.
- **Priority** scores every notification 0–100 and pins the list order for four hours so rows never jump around while you triage.
- **Subscriptions** lets you bookmark issues, PRs, discussions, releases, or commits from anywhere on GitHub. Saved items always show with their latest update, even without an inbox notification. Unread first, then newest.

## Local-first, $0 by default

The default is 100% local inference. Signalbox talks to loopback engines on your own machine — Splash on `:8000` (the default), Apple MLX on `:8080`, LM Studio on `:1234`, Ollama on `:11434`, plus an optional Kev triage on `:8009`. Nothing leaves your machine and it costs you nothing.

The candid part: cloud is optional and opt-in per slot. You can bring your own key or subscription for GitHub Copilot, OpenAI, Anthropic, or Google Gemini. A two-slot hybrid router sends bulk row summaries to slot 1 and can route the once-a-day Today's P1s briefing to a frontier model — roughly 1,000 input tokens per day. A `manualOnly` ("Manual row clicks only") mode keeps cloud spend near zero even when you do have keys configured.

One disclosure I want to be precise about, because it is the kind of thing that gets hand-waved: the docs note that cloud host permissions are declared at installation, not requested dynamically. If you choose a cloud provider for a slot, that slot's thread context is sent to the provider under its data-handling terms. GitHub session cookies are never forwarded. Local is the default; cloud is your choice, slot by slot.

## How the Priority score actually works

Every notification gets a 0–100 score based on direct asks, organizational/contact and repo rules, and a 72-hour bimodal SLA recency curve. The priority threshold is 35 (`PRIORITY_THRESHOLD = 35`), and anything scoring 70 or above is a P1 — the tier Today surfaces.

The detail I care about most here is that the list order is pinned for four hours. Without that, triage is a losing game: rows re-sort under you mid-read and you lose your place. The pinned snapshot keeps the priority list stable while you work through it.

## The privacy receipts

Rather than ask you to trust me, read the manifest with me. The extension declares `storage` and `activeTab`, loopback `http://127.0.0.1/*`, and the cloud hosts — that is the whole permission set. No analytics are collected. There is no backend, no user database, no listening server, and no public deployment.

Everything that persists — saved URLs, titles/state, priority rules, model settings, caught-up markers, and bounded summaries — lives in `chrome.storage.local`, your local Chrome profile. Cloud API keys, when you supply them, are persisted there too. Full source comments are never persisted: the inbox snapshot uses memory-only `chrome.storage.session`. Open `manifest.json` in the repo yourself and check my claims — that is the point of an open-source extension.

## The details that matter

These are the differences between a demo and a daily driver:

- **Inline summaries that do not destroy unread state.** Summaries work in Inbox, Mentioned, Assigned, Participating, custom filters, Today, Priority, and Subscriptions. Any unread notification you summarize is immediately restored to unread via `POST /notifications/beta/unmark`, so you can scan a thread without accidentally marking it read.
- **Multi-stage thread extraction.** When summarizing, Signalbox pulls the exact linked comment (the `#issuecomment-` anchor and friends), falling back to the issue/PR description, earlier `@mention` comments, and the last 3 timeline updates parsed from GitHub's embedded JSON. You get the actual conversation, not just a title.
- **Quick Sweep ("Read & Done").** One click from the header batch-archives the three noise buckets: Review requested, Team mentioned, and Stale participating.

## Try it in five minutes

1. Download the `signalbox-vX.Y.Z.zip` from the latest release — or clone the repo.
2. Open `chrome://extensions` in Chrome (120+), enable **Developer mode**.
3. Click **Load unpacked** and select the `signalbox` folder.
4. Pin Signalbox in the toolbar and refresh any open GitHub tabs.

Then point it at a local model (Ollama and LM Studio are both supported loopback engines) and you are done. The repo also has a How It Works doc and a priority-rules agent guide if you want to go deeper.

Repo: [https://github.com/gaurav-ketkar/signalbox](https://github.com/gaurav-ketkar/signalbox) — Apache-2.0, issues and stars welcome.

## How this post was made

The disclaimer at the top is not a throwaway line. This entire post — the research pass, the draft, and the review — came out of an orchestration experiment. A Hermes agent backed by a cloud LLM acted as orchestrator, coordinating sub-agents running Qwen4 on my local machine via Ollama: one sub-agent did the research over the repo docs, one wrote this draft, and one reviewed it. The point was to see how far a cloud orchestrator working in tandem with local models can go on a task like this. If you are reading this, the experiment produced a working artifact. Whether it also produced a good blog post is for you to judge.