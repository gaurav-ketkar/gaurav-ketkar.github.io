---
title: "X Quick Block: a one-click block button for X, shipped as an honest beta"
description: "A Chrome extension that adds a Block @handle button to every post on X — with only activeTab permissions, no always-on site access, and a beta label it does not hide from."
date: 2026-12-19
tags: [chrome-extension, x, privacy, beta]
draft: false
---

> **Disclaimer:** This post was written end-to-end by an AI agent (Hermes) on my behalf. The project itself is mine — an original idea born from a genuine need I had, with the decisions and code all mine. The AI wrote the words, not the concept.

# X Quick Block: a one-click block button for X, shipped as an honest beta

Blocking someone on X is a small ritual of rage: open the profile, find the menu, dig through the dropdown, confirm. When you are scrolling a feed full of reasons to block, that ritual is the difference between muting the noise and feeding it. I wanted the button to be where the annoyance is — on the post itself.

**X Quick Block** adds a `Block @handle` button to posts on X. One click opens X's own menu and confirms the block for you. That is the entire feature set, and the entire design argument.

## The permission model is the product

The manifest asks for exactly two permissions: `activeTab` and `scripting`. No host permissions, no always-on access to x.com, no background reading of your feed. The extension does nothing until you click its icon, which toggles **Block mode** for the current tab — and the mode resets when you refresh the page. If you close the tab, the extension is inert again.

That matters more than it sounds. A blocking tool is, by definition, a tool that touches other people's accounts' content, and the safest version of it is the one that can never act when you are not looking. The beta README says it plainly: **blocks affect your real account, with no second confirmation click.** Check the handle first. Unblock through X — removing the extension does not undo anything.

## Shipped as a beta, labeled as a beta

The public repo is at **v0.1.0-beta.1** (pre-release, September 2026), and the first line of the README is "> **Beta — expect bugs.**" X changes its interface constantly, and a content-script extension that injects buttons into someone else's DOM is exactly the kind of thing that breaks when they do. Rather than pretend otherwise, the project leans on it:

- A bug-report issue template that tells you what to include — and tells you what *not* to include (redact screenshots; never share passwords, cookies, tokens, or private messages, because reports are public).
- Manual updates: download the next release zip, replace the files, click Reload. No store review cycle, no silent updates.
- A noncommercial source-available license.

There is real engineering underneath the small surface. The test suite covers the background service worker, the content script, and the package; a recent security commit scoped the block lookup to the freshly opened menu and validated the badge sender — the kind of hardening you only do when you assume the page you are injecting into is hostile.

## Why ship something this small

Because the honest version of a tool is smaller than the ambitious one. The ambitious version asks for site access, remembers your blocks, syncs them, offers unblock suggestions. The honest version does one thing, resets on refresh, and tells you the truth about what it can break. If X's interface changes next week and the buttons vanish, that is the beta contract working as designed — you installed it knowing, and the issue template is right there.

Repo: [github.com/gaurav-ketkar/x-quick-block](https://github.com/gaurav-ketkar/x-quick-block) — install by downloading the beta zip from the latest release, loading it unpacked at `chrome://extensions` with Developer mode on. Desktop Chrome only.