---
layout: default
title: "Building Starlight iOS: a personal daemon for your mind"
date: 2026-11-03T23:59:00+00:00
---

<b><font size="5">Building Starlight iOS: a personal daemon for your mind</font></b>

Starlight iOS Updated Dec 22, 2026 · 793 updates.


Starlight iOS is Network's personal mind app for iPhone: a daemon you talk with, a journal that stays yours, and a library of specialized daemons for particular moments of the day. It is built for people who want an AI companion that knows their context and helps them reflect — not another feed to scroll. It began as a first native slice of daemon chat and grew, update by update, into the app described here.

<b><font size="5">Your daemon, in conversation</font></b>

At the center is your main daemon: you name it, give it a picture, and talk with it in a chat that feels like messaging a person — dictation in the composer, thinking states, delivered and read receipts, and emoji reactions that arrive after you have read a reply. Check-ins and loops appear in the same conversation, so the daemon can reach out as well as answer. Swiping up from the main chat reveals the wider Daemons library.

<b><font size="5">A journal that remembers with you</font></b>

Starlight carries a full journal: entries you write, edit, search, color, and date, with filters across private and public entries. Identity and Memory live in Settings as documents with real timestamps, and personalization reaches the daemon's replies — the app is designed so what you record shapes how it responds. The journal works offline with a sync queue, and backup options span local storage, iCloud, and Network cloud, with the journal private and local by default.

<b><font size="5">Private, on-device intelligence</font></b>

Private Mode is a separate, ephemeral chat that runs on the phone itself, starting with Apple's on-device Foundation Models and growing to downloadable local models — including models you find and install yourself, matched to what your iPhone can run. A hands-free voice orb listens, thinks, and speaks back, with downloadable neural voices alongside Apple's. Private chats stay local: their message actions are deliberately narrower, and speech recognition fails closed to on-device only.

<b><font size="5">Daemons for particular moments</font></b>

Beyond the main daemon, Starlight grew a store and library of specialized daemons — earlier called Inceptions — each a focused guide you open like a chat: a morning start, a bedtime wind-down, a body scan, a midday reset, a pause after tension, a walk, a power nap with a wake chime. You browse the catalog, read a detail page, install the ones you want, and rename or re-picture them; some run offline once installed. The library is where Starlight's range lives, while the main daemon remains the one who knows you.

<b><font size="5">Routines that keep a rhythm</font></b>

Routines give the daemon a schedule: daily check-ins, a daily memo, morning and evening beats, and a weekly pattern view, each with its own timing and notification behavior. Other daemons can nudge you too, under switches you control. Push alerts are titled with the speaking daemon, so a notification reads like a message from someone, not a system event.

<b><font size="5">On your wrist</font></b>

A Watch companion grew alongside the phone app: voice memos captured on the wrist sync into the journal, with transcription routed to journal or daemon, plus a glance view and quick replies. Pairing and sign-in approval happen in Settings on the phone, and queued memos transfer when the journal refreshes.

<b><font size="5">Bug fixes & improvements</font></b>

A long tail of fixes and polish across the whole app.

- Chat and composer
  - Scroll-to-latest, keyboard, and bubble-wrapping fixes; clearer thinking and offline states.
  - History reloads keep remapped daemon turns; clearing chat history clears every daemon chat.
- Journal and sync
  - Offline queue reliability, idempotent creates, and honest sync copy for local, iCloud, and Network cloud.
  - iCloud journal restore after reinstall, including entry colors.
- Private models and voices
  - Download progress, large-download completion, and model-picker fixes; clearer compatibility explanations.
  - Voice picker limited to downloaded voices, with previews.
- Account and settings
  - Sign-in and sign-up simplification, first-login model and notification steps, and settings dialogs anchored to their section.
  - Accessibility passes, including VoiceOver reading full journal entries.
