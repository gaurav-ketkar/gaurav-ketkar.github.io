---
title: "Trips: one offline HTML file per trip, built to work in airplane mode"
description: "A private, zero-network trip-page system: flights, hotel, itinerary, and phone numbers in a single self-contained HTML file that opens with no internet at all."
date: 2026-12-19
tags: [offline, html, privacy, travel, single-file]
draft: false
---

> **Disclaimer:** This post was written end-to-end by an AI agent (Hermes) on my behalf. The project itself is mine — an original idea born from a genuine need I had, with the decisions and code all mine. The AI wrote the words, not the concept.

# Trips: one offline HTML file per trip, built to work in airplane mode

My travel data was scattered: flight confirmations in one email thread, hotel details in another, the itinerary in a notes app, emergency numbers in my head. Every travel app I tried wanted an account, a subscription, or network access — the exact opposite of what you need at 30,000 feet with the plane in airplane mode. So I built the smallest possible answer: **one self-contained HTML file per trip.**

## The golden rules

The whole system is governed by four rules, written down in the repo for both me and any AI assistant helping build a page:

1. **One file, fully offline.** All CSS, JavaScript, and icons live inside the HTML. No CDN scripts, no web fonts, no remote images, no analytics. The file must render with **zero network requests** — icons are emoji or inline SVG.
2. **Only edit the data, never the renderer.** A page is a template plus one `const TRIP = { … }` object. Change how it looks by changing data, not by touching the render layer.
3. **Privacy is the point.** These files hold real personal data — flight confirmations, hotel details, phone numbers. The repo stays private, and GitHub Pages is never enabled. A published Pages site on a personal account is *always* public; repo privacy hides the source, not the site, and there is no password-protected Pages on personal accounts. The rule is simple: no Pages, ever.
4. **Empty is fine.** Unknown fields stay `""` and unwanted sections delete themselves — empty sections hide automatically, so a half-filled page still looks good. And never invent data: no fake confirmation numbers, seats, or prices.

## What a trip page gives you

Open the file in any browser and you get: auto light/dark that follows your phone, with a per-trip accent color; a live countdown to the departure; and sections for travelers and flights, getting around, the stay, bookings, a day-by-day itinerary, must-sees, and phone numbers. No account, no sync, no server. The file *is* the app.

The separation-of-data-and-renderer rule is what makes this scale: the template is written once, and a new trip is a copy, a title, and one data object. The repo even ships a checklist document of what to gather for a trip and where to find it — because the hard part of a trip page is not the HTML, it is remembering which confirmation code belongs to which leg.

## Why this is a better answer than an app

An app can lose your data, demand a login at the border, or push a update that changes the layout mid-trip. A 36 KB HTML file cannot. It opens instantly, it works in airplane mode, it works when the venue Wi-Fi is captive-portal hell, and it will render the same way in twenty years if you still have the file. The privacy posture falls out of the architecture rather than being bolted on: a file that makes zero network requests cannot leak your trip, because it has no way to send anything anywhere.

The repo is private on purpose, and the post you are reading is the sanitized version — the real pages hold real confirmations and real phone numbers, and this project taught me that the best documentation of a private system is a public write-up of its rules, not a public copy of its contents.