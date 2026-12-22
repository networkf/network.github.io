---
layout: default
title: "Daemon catalog, Watch sessions & Network on Mac"
date: 2026-12-07T23:59:00+00:00
---

<b><font size="5">Daemon catalog, Watch sessions & Network on Mac</font></b>

Network Updated Dec 7, 2026 · 427 updates.

This post covers 1–7 December 2026, after the [late November changelog](https://network.com.de/2026/11/30/late-november-changelog.html). Unmerged work is left out.

## A much larger daemon catalog

Starlight gained a practice-shell system — shared settings, slots, and a phase machine — and dozens of new daemon domain packs built on it, from Somni and Breathwork to grief, envy, worry, and equanimity daemons. On iOS, an Inceptions store arrived with catalog browsing, search, detail pages, and a library, and the Daemons list now shows the full catalog.

## Mind sessions on the Watch

Starlight Watch got a mind-state bubble map you can pan and rearrange, plus a long run of new short sessions — Open, Fog, Scan, Push, Overthinking, Tense, Sleep, Dreams, Wake, and more — each with its own haptics and full-screen player. Voice notes on the Watch now flow into the journal. Network Watch started as a standalone terrain map with a control-tile page.

## Network comes to the Mac

The Network app was ported from iOS to macOS as Network Mac, with its own icon, Discover and Feed, local chat, search, settings, and sign-in. Starlight Mac kept pace with iOS: Private chat, find-in-chat, emoji reactions, voice-memo waveforms, and settings parity.

## Check-ins, identity, and personalization

Daemon check-ins were reworked across email, in-app, and voice — one planner, randomized timing, counter-loops, a weekly pattern beat, and an evening voice memo. Identity and Memory became living documents with real timestamps, Personalization now reaches every daemon, and main-daemon emoji reactions became contextual, appearing after you read.

## Voices on iOS

Kokoro voices became downloadable under Private Models, with per-language pickers, previews, and a Speak option on longer daemon messages, alongside the existing Apple voices. The private-mode voice orb got a polish pass.

## Network web hardening

Mostly internal work: database security was tightened across row-level policies, function permissions, and pending-wire visibility, a contributor role was added for wire posting, and a general Disclaimer page went live.

## Bug fixes & improvements

More fixes and polish across Network and Starlight this week.

- Network
  - Dependency and tooling updates, including Stripe and linting.
  - Discover empty-state copy aligned with iOS.
- Starlight web
  - Loop enablement, memory, and identity fixes across daemons.
  - Daily email wording: the second paragraph is now a suggestion, not a question.
- Starlight iOS
  - Check-in notifications show the real check-in text, with no preview nudge.
  - Chat chrome, composer focus, thinking animations, and account settings polish.
  - Naming cleaned up: MindApps are Daemons in the product UI.
- Starlight Mac and Network Mac
  - Composer, sidebar, and chat handoff fixes; long messages open in detail on tap.
  - Sign-in sheet, search filters, and icon polish on Network Mac.
- Watch
  - Session screens kept clear of the bezel; bubble map goes full-bleed.
  - Network Watch icon and standalone install fixes.
- Android and NetWhisper
  - Build tooling updates on Android; a permission-prompt fix in NetWhisper.
