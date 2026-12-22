---
layout: default
title: "Building Network iOS: small groups, shared journeys"
date: 2026-11-23T23:59:00+00:00
---

<b><font size="5">Building Network iOS: small groups, shared journeys</font></b>

Network iOS Updated Dec 22, 2026 · 224 updates.


Network iOS is the iPhone app for Network, the community around exploring the mind. It is built for people who want to do that exploring together: find a small group, join it, and talk with the people in it. The app began as a native window onto Network's catalog and grew into something more social — Home, Nodes, Inbox, and Settings.

<b><font size="5">From catalog to community</font></b>

The first version was a browser: Discover for artifacts by state, a public Feed of artifacts and wires, a Library of what you owned, universal search, and account pages, all ported from the web homepage to native screens. That catalog still informs the app, but the center of gravity moved — from looking at things to meeting people.

<b><font size="5">Nodes: small groups with a start</font></b>

The heart of the app is the node: a small group space with seats and a start time, which you join with an invite code or by being added. You can create a node, schedule its start for later, and share it; Home lists the nodes you can enter. Nodes grew out of journeys — timed group conversations with durations, history controls, and auto-delete — and the app's language followed, from journey settings to node settings.

<b><font size="5">An inbox that feels like messaging</font></b>

Conversations live in an Inbox modeled on familiar messaging: a compose flow for new conversations, unread dots, delivered and read receipts, sender names and timestamps in group threads, and search below the compose button. Push alerts name the sender, group, or node, so you know who is talking before you open the app. Safety is built in rather than bolted on: member profiles carry Block and Report, blocked users live under Settings Safety, and hosts can remove people from their groups.

<b><font size="5">An experiment with local AI, then a decision</font></b>

For a stretch the app also carried local AI: on-device chat with downloadable models, private-mode conversations, and local agents matched to Starlight's daemons. That work sharpened the app's chat and model handling — and then it was taken out. Local intelligence belongs to Starlight; Network iOS is for people. The dock settled into its current shape: Home, Nodes, Inbox, Settings.

<b><font size="5">Sign-in, safety, and the details</font></b>

The app now asks you to sign in, with a centered sign-in screen, simplified sign-up, and terms agreed at signup. Underneath, account state is isolated per verified account, sign-out fails closed when unconfirmed, and the public catalog works offline with reconnect recovery. Dynamic Type and VoiceOver support run through the core views, and universal links hand off cleanly between Network and Starlight.

<b><font size="5">Bug fixes & improvements</font></b>

Steady polish across the app's short life so far.

- Home and nodes
  - Dock and tab icons settled; node creation, sharing, and scheduling refined screen by screen.
  - Quiet refresh behavior and a fixed dock position.
- Inbox and threads
  - Thread layout matched to reference designs; read receipts shown only after someone else opens the message.
  - Live thread refresh and clearer journey ending banners.
- Account and catalog
  - Sign-in copy simplified; forgot-password shown only when needed.
  - Cover caching, search explanations for short queries, and library ownership badges corrected.
