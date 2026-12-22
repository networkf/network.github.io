---
layout: default
title: "Building Starlight Watch: Your voice, journal, and mind sessions on your wrist"
date: 2026-11-22T23:59:00+00:00
---

<b><font size="5">Building Starlight Watch: Your voice, journal, and mind sessions on your wrist</font></b>

Starlight Watch Updated Dec 22, 2026 · 72 updates.


Meet Starlight Watch: a voice-first companion for your wrist, built around your named daemon. Speak a thought and it lands in your journal; feel your state shift and a short mind session is one tap away. It is for anyone who thinks out loud, journals in fragments, or wants to settle, focus, or reset in the moment.

<b><font size="5">Speak, and it's kept</font></b>

Starlight Watch starts with a voice memo. A Private Mode orb centers a minimal, orb-only home screen in gold, cream, and ink, with a dual-mic home, your daemon and its avatar, and a star that turns into a waveform as you record. Status copy stays honest about what is queued and what has landed — in the app, on the complication, and in the upload status.

Much of the work went into making sure nothing you said gets lost. Queued memo transfers retry on their own — when the app comes to the foreground, when the journal refreshes on iPhone — and stuck journal and daemon audio recovers automatically. Dictation can also go standalone, straight from the gold orb into the Network Journal, and voice notes flow natively into journal fragments without depending on the phone to write them.

<b><font size="5">Paired without the fiddling</font></b>

Signing in on a watch is awkward, so Starlight Watch pairs by approval from your paired iPhone instead of asking you to type a code on the Watch. The pending state survives interruptions, acknowledgements arrive over two paths, and session handling never claims a token lifetime it does not have.

<b><font size="5">A session for the state you're in</font></b>

The other half of Starlight Watch is a library of short mind sessions, each loadable on its own with its own haptics. It grew from a mind-presence framework and an Angry session built around a breath cage and a haptic snap-out — one that grew longer and denser over time. Sad, Anxious, and Focused followed, then Open, Fog, Scan, and Push, and a wider set for harder moments: Overthinking, Tense, Restless, Reactive, Looping, Stuck, and Triggered. Sleep, Dreams, and Wake cover the edges of the day, and Wired and Drained cover running on empty.

<b><font size="5">Find it on the bubble map</font></b>

Sessions live on an Apps-style bubble map of mind states that you can pan like the Watch home screen. The map is dense and full-bleed, edge to edge with no letterboxing, with small state icons on the bubbles and long-press rearranging to make it yours. Browsing order is time-aware, so what surfaces first depends on when you look. A one-by-one swipe pager sits alongside the map, and sessions play full-screen and centered, with a swipe-right to dismiss and controls kept clear of the bezel.

<b><font size="5">Bug fixes & improvements</font></b>

- Icons and build
  - The gold Starlight launcher icon at every required size, with catalog and sandbox issues fixed; Swift 6 isolation and capture issues in the phone bridge and memo queue resolved.
  - The complication got its own bundle identifier, and per-change script checks were consolidated into one weekly workflow.
- Reliability
  - Native local verification, dependency review, and regression coverage for pairing and durable delivery.
  - Unresponsive Connect taps, untappable pairing controls, and a broken sign-in reference fixed; Start and Done controls kept fully above the bezel.
