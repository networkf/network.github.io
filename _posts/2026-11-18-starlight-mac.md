---
layout: default
title: "Building Starlight Mac: your daemon, private and native on the desktop"
date: 2026-11-18T23:59:00+00:00
---

<b><font size="5">Building Starlight Mac: your daemon, private and native on the desktop</font></b>

Starlight Mac Updated Dec 22, 2026 · 166 updates.



Starlight Mac is a native macOS app that gives your daemon a home on the desktop. Daemon chat, a Journal, Routines, and Explore live together in one place, with private, on-device conversation at the core. It is where that conversation lives while you work.

<b><font size="5">Your daemon, at home on the Mac</font></b>

Starlight Mac was built for parity with iOS from the start: the same chat canvas and composer, daemon chats synced through Network, a two-column Journal, Routines cards, Explore, and a list of the daemons you own. It has its own icon and animated splash, email-and-password sign-in, and self-updates through Sparkle. Onboarding personalization and Meet Daemon came over too; returning users skip onboarding.

<b><font size="5">Private by default, on-device where it counts</font></b>

Private chat is a first-class surface, with a flat model menu, Enter to send, and its own voice orb. Dictation runs on-device, including a hands-free voice loop and local Whisper dictation in the daemon composer. Local models can be downloaded, paused, and resumed across restarts, and old models are released under memory pressure. Chat history defaults to Local, local data persists atomically, and the transcript and journal cache are encrypted with a Keychain-backed key.

<b><font size="5">A conversation that feels alive</font></b>

Daemon conversations carry the details that make them feel present: contextual emoji reactions that appear after you read, a delayed read-and-typing stage for on-device replies, find-in-chat with highlighting and reply quotes, Think Smarter on the message menu, per-message deletion, and long messages that open in detail on tap. Evening voice memos have waveform chrome, Loop cards open the existing daemon chat, and the Daemons list shows each daemon's last message.

<b><font size="5">Identity and memory that keep growing</font></b>

Identity and Memory are living documents, with a regenerating summary, a notes list, and real timestamps on every note. Personalization reaches all local daemon backends, greeting languages have expanded, and Name & picture gained a quiet stats strip. Routines settings are here too, with toggles and schedules for the Daily memo and the Weekly Pattern.

<b><font size="5">Built for the desktop</font></b>

A floating Quick Daemon panel and a compact quick-access window mode put your daemon one shortcut away, with customizable daemon shortcuts, a configurable composer focus shortcut, and compact window and sidebar sizing. Navigation has since simplified to a hamburger menu as the primary way around, replacing the split-view sidebar — and the language settled too: Inceptions became Daemons, Private Mode became Private.

<b><font size="5">Bug fixes & improvements</font></b>

- Sign-in and account
  - Keychain prompt fixed; account isolation hardened; sign-in simplified to single Email and Password fields.
- Chat and composer
  - Composer, canvas, floating chrome, and scroll-to-latest fixes; daemon no-reply after send fixed; animated GIF and WebP avatars keep their original timing.
- Journal and sync
  - Offline queue protected from concurrent-flush data loss; entries can be re-dated; filter pills show live counts; journal color syncs through Network.
- Release and security
  - Sparkle identity and archive signatures verified; placeholder signing config fails closed; local cache permissions restricted.
