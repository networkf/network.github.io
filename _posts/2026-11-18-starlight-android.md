---
layout: default
title: "Building Starlight Android: Chat, journal, and private on-device AI"
date: 2026-11-18T23:59:00+00:00
---

<b><font size="5">Building Starlight Android: Chat, journal, and private on-device AI</font></b>

Starlight Android Updated Dec 22, 2026 · 55 updates.


Meet Starlight on Android: a native home for chat, journaling, Daemons, and the Network feed, built for people who want that space in their pocket without giving up privacy. It brings the core Starlight experience to Android, then goes further with an ephemeral Private Mode and AI that can run on the device itself. This is Starlight shaped for Android — personal when you want it to be, private when you need it to be.

<b><font size="5">A native Starlight for Android</font></b>

Starlight Android is built natively with Compose, starting from an iOS-parity core. Chat supports media selection with private uploads and expiry display, connector sign-in flows, and routines and check-in settings. History mirroring to Network is durable and idempotent, with send reliability work underneath — so conversations stay intact as they move.

<b><font size="5">Journal, onboarding, and personalization</font></b>

Your Journal is yours to shape: set or edit an entry's date and time, and publish journal entries when you choose. Onboarding personalization is persisted instead of dropped, profile and personalization settings can be edited, and greeting languages are opt-in, with account-wide Loop language preferences to match.

<b><font size="5">Private Mode and on-device AI</font></b>

For moments that should stay on the device, Private Mode offers an ephemeral, fail-closed space kept separate from cloud chat, framed as experimental. Native on-device inference brings local model import and GGUF models into Private Mode, with a Think Smarter option, offline dictation, hands-free private voice interaction, and offline text-to-speech.

<b><font size="5">Daemons and Explore</font></b>

Daemons come with a player with persisted sessions, beat types, and reactive guidance. Explore brings the Network feed and Loop card navigation to Android, so discovery sits alongside your own practice. Naming was cleaned up along the way, as Inceptions became Daemons.

<b><font size="5">Privacy and account safeguards</font></b>

Privacy is built into the details: user-selected history storage is respected, Auto Backup is disabled for private Starlight data, and the local Journal stays completely on-device. Local cache values are encrypted with the Android Keystore, an opt-in biometric and device-credential lock protects the app, and account state is isolated so cache errors fail closed.

<b><font size="5">Bug fixes & improvements</font></b>

More fixes and polish across Starlight Android.

- Journal reliability
  - Offline journal changes are serialized with retry IDs preserved.
  - Stale edits are detected, and conflicting content is preserved instead of overwritten.
- Chat and Explore polish
  - Composer and navigation styling refined; chat chrome gained an avatar and a Private Mode entry.
  - Explore empty and error states polished; onboarding labeled Quick setup.
  - Settings rows that do not write anything now say so honestly.
- Build and verification
  - Android CI, journal parity regression tests, and chat contract tests added.
  - Local emulator and device regression gate, signed bundle gate, and privacy-safe device evidence.
  - Legacy encrypted cache migration verified with device tests.
- Dependencies
  - Kotlin, Compose, navigation, serialization, coroutines, and networking libraries updated.
  - Build and CI tooling updated.
