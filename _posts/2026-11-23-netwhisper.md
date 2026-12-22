---
layout: default
title: "Building NetWhisper: Offline dictation, anywhere on your Mac"
date: 2026-11-23T23:59:00+00:00
---

<b><font size="5">Building NetWhisper: Offline dictation, anywhere on your Mac</font></b>

NetWhisper Updated Dec 22, 2026 · 42 updates.


Meet NetWhisper, offline dictation for macOS that works wherever you type. Press the shortcut, speak, and your words land in the field you were already in — no switching apps to transcribe, and no network needed for the dictation itself. It is for anyone who thinks faster out loud than at the keyboard, and wants speaking to feel as simple as typing.

<b><font size="5">Offline dictation, anywhere on the Mac</font></b>

NetWhisper is system-wide: speak, and the transcript goes where you are typing. Output modes, model status, and the microphone waveform keep you oriented while you talk, and dictation always copies to the clipboard and attempts insertion, so your words are never stranded. An Open at Login toggle in the menu keeps it ready when you are.

<b><font size="5">Getting the text into the focused field</font></b>

Automatic insertion is where NetWhisper earned its polish. It grew through many approaches — clipboard paste, a complete Command-V key sequence, direct Unicode typing, the destination app's Paste menu, and verified fallbacks — before settling on a clipboard-first design. Transcripts land in the field focused when dictation stops, and clipboard contents are protected if a dictation write fails.

<b><font size="5">Shortcut and permissions</font></b>

The Fn shortcut is made to be reliable, with interception and monitoring fixes, restored dictation shortcuts, and a Keyboard Settings menu item. Accessibility and microphone permission flows are reworked so prompts appear cleanly, without System Settings, the Character Viewer, or the Emoji viewer opening behind them.

<b><font size="5">The pill, the waveform, and the icon</font></b>

While you speak, a small pill-shaped heads-up display shows a microphone waveform that stays visible at small size and animates in blue, teal, and mint. A Copied to Clipboard confirmation appears as a soft marker highlight, and a flowing-wave app icon — with a monochrome, thickened version for the menu bar — gives NetWhisper its face.

<b><font size="5">Smarter dictation behavior</font></b>

NetWhisper also tries experimental live transcription and automatic insertion, finishes dictation on its own after 15 seconds of silence, and distinguishes canceled dictation from no speech detected and from transcription failures. Occasional trailing blank-audio markers are removed from transcripts, so what lands is what you said.

<b><font size="5">Bug fixes & improvements</font></b>

More fixes and polish across NetWhisper.

- Dictation reliability
  - Recording state, insertion order, and automatic paste fixes.
  - Accessibility status and notification handling fixed.
- Permissions and prompts
  - Microphone access menu added; permission prompt flows cleaned up.
  - Accessibility label kept static during permission checks.
- Build and verification
  - Compilation fixes, deprecated API cleanup, and native local verification with dependency review.
