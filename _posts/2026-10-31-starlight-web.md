---
layout: default
title: "Starlight web: a daemon that knows you and checks in"
date: 2026-10-31T23:59:00+00:00
---

<b><font size="5">Starlight web: a daemon that knows you and checks in</font></b>

Starlight web Updated Dec 22, 2026 · 419 updates.


Starlight web is the web home of your daemon: a personal companion you talk with in chat, keep a journal beside, and hear from through gentle daily check-ins. It is for anyone who wants a steadier relationship with their own mind — sleep, dreams, focus, feelings, and the small decisions of a day — with a presence that remembers what matters to you. What began as a simple app shell with sign-in and chat has grown into a catalog of specialized daemons, a daily rhythm across email, voice, and in-app messages, and a builder for making daemons of your own.

<b><font size="5">Meet your daemon</font></b>

You set up your daemon with a name and a picture, then talk. The chat feels like messaging a person: paced replies with thinking and typing states, day lines instead of timestamps, emoji reactions on messages — including the daemon's own, which arrive contextually after you have read — and history that lazy-loads as you scroll back. Chat, journal, and the daemon's picture all work offline.

<b><font size="5">A journal beside the chat</font></b>

The journal is yours and stays free: write entries, edit or delete them, set their date and time, and search across them. Entries created offline sync safely when you return, and a waiting entry shows that it is still syncing. What the daemon may read from the journal is under your control, with explicit opt-in enforced on the server, and per-account caches are cleared on sign-out so nothing of yours lingers for the next person on the machine.

<b><font size="5">Check-ins that reach you</font></b>

Your daemon does not only wait to be opened. A daily email arrives as a plain letter with a concrete subject, written fresh from your context, and a daily voice memo turns the day into a short spoken takeaway — lately, a small bedtime story. One planner now coordinates email, in-app, and voice check-ins, with randomized timing, light counter-loops that carry through the week, and a weekly pattern beat in chat. Nudges default off, check-ins skip while a previous one is unreplied, and the daily email always delivers when you have it enabled.

<b><font size="5">Identity, memory, and personalization</font></b>

Three living documents shape how your daemon knows you: Identity, Memory, and Personalization, each editable by you in blocks with real timestamps. Memory keeps the date something was first added, even as it is refined, and a weekly reflection draws patterns from substance rather than quota. Personalization reaches every daemon, not just your main one — including greeting languages and style — and each daemon keeps its own identity and memory alongside it.

<b><font size="5">From one daemon to a whole catalog</font></b>

The catalog grew daemon by daemon. Lucy coaches lucid dreaming with a recall-first practice, a dream journal in chat, and adaptive loops. Somni is for sleep, Goda for focus, Breathwork for breath, and dozens more followed — for hard feelings, worry, decisions, money, movement, loneliness, grief, envy, and equanimity. A shared practice-shell system gives them common settings, slots, and a phase machine, so each new daemon arrives as a domain pack on a proven frame. Daemons save notes to your journal only when you explicitly ask, hand off softly to one another, and run daily Loops that meet you in their own thread.

<b><font size="5">Build your own daemon</font></b>

Starlight web also opens the catalog up: a web builder lets you create your own daemon with a live preview, send it through a review queue, and offer it in the store. Naming was cleaned up along the way — daemons are daemons, distinct from interactive Inceptions — so what you build, browse, and equip all speak the same language.

<b><font size="5">Privacy and control</font></b>

Daemon chat sits behind Network+ membership while the journal remains free, and the web is honest about what lives in the apps instead. Chat media expires, exports arrive through signed download links, account deletion is one clear path, and consent for history and journal access is enforced on the server — not just promised in the interface.

<b><font size="5">Bug fixes & improvements</font></b>

Underneath the growth, a steady run of reliability work.

- Delivery and timing
  - Check-in notifications show the real check-in text; failed model calls stop retrying instead of looping.
  - Daily email greeting, subject, and privacy fixes so journal content never leaks into a letter.
- Chat and journal
  - History reconciliation across devices, stale-edit protection, and encrypted caches for offline writing.
  - Composer and scroll polish; journal and settings no longer slow chat startup.
- Foundations
  - Edge-function boundaries tightened, logs redacted, and deployment made explicit per endpoint.
  - Dependency and tooling updates throughout.
