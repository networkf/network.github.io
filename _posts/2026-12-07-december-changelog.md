---
layout: default
title: "December changelog: 1–7 December 2026"
date: 2026-12-07T23:59:00+00:00
---

## December changelog: 1–7 December 2026

This post covers changes that landed on the default branch after the [late November changelog](https://network.com.de/2026/11/30/late-november-changelog.html), from 1 through 7 December 2026, across all netxork repositories. Unmerged work is left out. No pull requests merged on 6 or 7 December.

Network and Starlight web reached production with their main commits. Native apps, NetWhisper, and Starlight server changes that have no test or deployment proof are marked on main, not verified shipped.

## Dec 2026

427 updates

Dec 1

### Grok cloud path, check-ins, and the Mac apps

New

- Add Find in chat chrome bubble matching iOS (Starlight Mac #126) — on main, not verified shipped

Improved

- Shared main-daemon emoji reaction contract (Starlight #317)
- Show real check-in text only — no morning preview nudge (Starlight iOS #541) — on main, not verified shipped
- Voice memo bubble: play control only (no transcript) (Starlight iOS #543) — on main, not verified shipped
- Align EveningMemoSpeech with Grok Untitled.rtf fix (_ = Task) (Starlight iOS #544) — on main, not verified shipped
- Wire main-daemon emoji reactions (local, deterministic) (Starlight iOS #545) — on main, not verified shipped
- NET-533: Port the Network App from iOS to macOS (Network Mac #1) — on main, not verified shipped
- NET-533: Rename module to NetworkMac (Network Mac #2) — on main, not verified shipped
- NET-534: Force PRODUCT_MODULE_NAME to NetworkMac (Network Mac #3) — on main, not verified shipped
- NET-535: Mac platform compile guards for NetworkMac (Network Mac #4) — on main, not verified shipped
- NET-536: AppIcon black ℕ on pure white background (Network Mac #5) — on main, not verified shipped
- NET-538: Polish Discover state box UI (Network Mac #7) — on main, not verified shipped
- NET-542: Hide Feed filter label and unify Feed cards (Network Mac #11) — on main, not verified shipped
- NET-543: Flat Local model picker with checkmarks (Network Mac #12) — on main, not verified shipped
- NET-544: Clear Local chat under Find chrome; animated N loading (Network Mac #13) — on main, not verified shipped
- NET-545: AppIcon white fill edge-to-edge under dock mask (Network Mac #14) — on main, not verified shipped
- NET-546: Full-canvas opaque white AppIcon (no inset plate) (Network Mac #15) — on main, not verified shipped
- NET-548: Unify Feed Wire/artifact rows to shared Starlight card layout (Network Mac #17) — on main, not verified shipped
- NET-549: Clear Local Typing… when reply lands (Network Mac #18) — on main, not verified shipped
- NET-550: Wire Settings Sign in to AuthGate sheet (Network Mac #19) — on main, not verified shipped
- Bump actions/checkout from 4 to 7 (Starlight Android #51) — on main, not verified shipped
- Bump org.jetbrains.kotlin.plugin.compose from 2.0.21 to 2.4.21 (Starlight Android #52) — on main, not verified shipped
- Bump org.jetbrains.kotlinx:kotlinx-serialization-json from 1.7.3 to 1.13.0 (Starlight Android #53) — on main, not verified shipped
- Bump org.jetbrains.kotlin.android from 2.0.21 to 2.4.21 (Starlight Android #54) — on main, not verified shipped
- Reduce Private Mode header top whitespace (Starlight Mac #125) — on main, not verified shipped
- Match Mac composer island to iOS chrome (Starlight Mac #127) — on main, not verified shipped
- Dismiss hamburger Journal/Explore sheets on outside click (Starlight Mac #128) — on main, not verified shipped
- NET-529: Inceptions tab lists daemon chats only (Starlight Mac #129) — on main, not verified shipped
- Flush Private Mode header to top of Mac detail (Starlight Mac #130) — on main, not verified shipped
- Rename Private Mode to Private in Mac chrome (Starlight Mac #131) — on main, not verified shipped
- Private fills main chat window with back arrow (Starlight Mac #134) — on main, not verified shipped
- Wire main-daemon emoji reactions (local, deterministic) (Starlight Mac #135) — on main, not verified shipped
- NET-538: Private Mode title and Private Chat empty state (Starlight Mac #136) — on main, not verified shipped
- NET-539: Inception daemon chat fills main chat window (Starlight Mac #137) — on main, not verified shipped

Fixed

- Fix Grok cloud daemon path (chat / inception / checkin) (Starlight #313) — on main, not verified shipped
- Fix daily check-in Grok default + clearer model errors (Starlight #314) — on main, not verified shipped
- Unblock CI: ship esbuild and fix Node test suite (Starlight #315)
- Fix inception daemon chat 500s (stale Cerebras / Grok path) (Starlight #316) — on main, not verified shipped
- Fix evening memo Zoe TTS silent race after session-queue change (Starlight iOS #542) — on main, not verified shipped
- NET-537: Fix Local chat + Mac composer control sizing (Network Mac #6) — on main, not verified shipped
- NET-539: Fix Mac Settings sidebar layout (Network Mac #8) — on main, not verified shipped
- NET-540: Fix Search Network All filter duplicate chevron (Network Mac #9) — on main, not verified shipped
- NET-547: Fix Settings title overlap and About centering (Network Mac #16) — on main, not verified shipped
- Fix Mac chat shell still missing composer/chrome after #123 (Starlight Mac #124) — on main, not verified shipped
- Fix Mac Daemons row → chat handoff after sidebar removal (Starlight Mac #133) — on main, not verified shipped

Removed

- NET-541: Remove netxork.com marketing from Settings Account (Network Mac #10) — on main, not verified shipped
- Remove Mac NavigationSplitView sidebar (hamburger primary) (Starlight Mac #132) — on main, not verified shipped

Dec 2

### Dependency updates, Watch, and Starlight across platforms

New

- NET-610: Add Open soft-expand mind session (Starlight Watch #44) — on main, not verified shipped
- NET-611: Add Fog soft mist-lift mind session (Starlight Watch #45) — on main, not verified shipped
- NET-612: Add Scan body-sweep mind session (Starlight Watch #46) — on main, not verified shipped
- NET-613: Add Push haptic go-talk shove mind session (Starlight Watch #47) — on main, not verified shipped

Improved

- Bump @stripe/react-stripe-js from 3.11.0 to 7.1.0 (Network #268)
- Bump eslint from 9.39.2 to 10.16.0 (Network #269)
- Bump @stripe/stripe-js from 7.10.0 to 10.4.0 (Network #270)
- Bump @types/react from 19.3.0 to 19.3.3 (Starlight #318)
- Bump emoji-picker-element from 1.29.1 to 1.30.0 (Starlight #319)
- Bump vite from 8.3.8 to 8.4.0 (Starlight #320)
- In-app check-ins: one single paragraph, greeting included (Starlight #321)
- NET-568: fail-soft Lucy data state so inception chat stops 500ing (Starlight #322)
- NET-569: appear-after-read delay for main-daemon emoji reactions (Starlight #323)
- NET-571: Regenerating Identity summary from blocks (Starlight #324)
- NET-572: Contextual primary daemon emoji reactions (Starlight #325)
- NET-573: expand Personalization greeting languages SoT (Starlight #326)
- NET-574: inject Personalization style into composeSystemPrompt (Starlight #327)
- NET-575: inject Personalization into inception daemon chat (Starlight #328) — on main, not verified shipped
- NET-579: Stamp Identity/Memory block created_at and updated_at (Starlight #330)
- NET-591: inception-chat mirror for on-device other-daemon turns (Starlight #331)
- AIN-485: owned-as-active Loop enable sync (all other daemons) (Starlight #332)
- NET-596: only daemon-mode Inceptions get daily Loops (Starlight #333)
- NET-569: Delay primary daemon emoji until after read (Starlight iOS #546) — on main, not verified shipped
- NET-572: Contextual primary daemon emoji reactions (Starlight iOS #547) — on main, not verified shipped
- NET-573: expand Personalization greeting languages (Starlight iOS #548) — on main, not verified shipped
- NET-576: Apple FM injects Personalization focus/communicate (Starlight iOS #549) — on main, not verified shipped
- NET-581: Identity note timestamps and stamped writes (Starlight iOS #550) — on main, not verified shipped
- NET-582: Watch companion glance + quick reply (thin companion first) (Starlight iOS #551) — on main, not verified shipped
- NET-583: shared Personalization for all local daemon backends (Starlight iOS #552) — on main, not verified shipped
- NET-588: fail-soft cold-start splash hang on auth/MFA (Starlight iOS #554) — on main, not verified shipped
- NET-589: explicit self.auth in withTimeout closure (Starlight iOS #555) — on main, not verified shipped
- Soft-fill blank Memory stamps so Settings captions show (Starlight iOS #556) — on main, not verified shipped
- NET-590: other-daemon interactive chat via DaemonLocalInference (Starlight iOS #558) — on main, not verified shipped
- NET-592: customize other daemon name and profile pic (Starlight iOS #559) — on main, not verified shipped
- NET-593: Memory captions use real ages; no identical soft-fill (Starlight iOS #561) — on main, not verified shipped
- NET-594: opt-in main-daemon unread other-daemon nudge (Starlight iOS #562) — on main, not verified shipped
- NET-595: other-daemon loop/routine local UN notifications (Starlight iOS #563) — on main, not verified shipped
- NET-597: Name & picture quiet stats strip (Starlight iOS #564) — on main, not verified shipped
- NET-598: Memory captions for older identical stamps (Starlight iOS #565) — on main, not verified shipped
- NET-599: Identity captions without Memory soft-fill (Starlight iOS #566) — on main, not verified shipped
- NET-600: dedupe local UN notifications for same message (Starlight iOS #567) — on main, not verified shipped
- NET-609: Network Watch v1 standalone terrain map (Network Watch #1) — on main, not verified shipped
- NET-615: Control Center–style action tile page (Network Watch #2) — on main, not verified shipped
- NET-551: Ship Icon Composer AppIcon.icon (stop Dock grey plate) (Network Mac #20) — on main, not verified shipped
- NET-552: Polish Sign in sheet + outside-click dismiss (Network Mac #21) — on main, not verified shipped
- macOS: guard navigationBar toolbar in LocalChatView (Network Mac #22) — on main, not verified shipped
- NET-553: Left-align AuthGate Email/Password text entry (Network Mac #23) — on main, not verified shipped
- NET-554: Local toolbar Private + Find opaque over chat (Network Mac #24) — on main, not verified shipped
- NET-555: Local top chrome floats — no frosted wall (Network Mac #25) — on main, not verified shipped
- NET-556: Search Network sheet must dismiss on outside click (Network Mac #26) — on main, not verified shipped
- NET-557: Dismiss States list on outside click (Network Mac #27) — on main, not verified shipped
- NET-558: Mac Local chat missing scroll-to-latest arrow when not at bottom (Network Mac #28) — on main, not verified shipped
- NET-559: Mac: Private composer + and model icons low contrast (Network Mac #29) — on main, not verified shipped
- NET-561: Show Network as user-facing Mac app name (Network Mac #31) — on main, not verified shipped
- NET-563: Clear remaining LocalChatView asyncAfter Sendable warnings (Network Mac #33) — on main, not verified shipped
- NET-565: Spotlight/Launchpad/Dock show Network not NetworkMac (Network Mac #34) — on main, not verified shipped
- NET-566: Raise Local Private Mode header chrome (Network Mac #35) — on main, not verified shipped
- NET-567: About subtitle Shipping new states of mind (Network Mac #36) — on main, not verified shipped
- NET-578: Private Mode model pill under label (Network Mac #37) — on main, not verified shipped
- NET-586: Native Watch voice→journal→fragments (no WCSession journal write) (Starlight Watch #35) — on main, not verified shipped
- NET-601: Watch v1 mind presence + Angry breath-cage framework (Starlight Watch #36) — on main, not verified shipped
- NET-603: Mind Presence Start/Done safe-area + timer vs clock (Starlight Watch #38) — on main, not verified shipped
- NET-604: Angry haptic snap-out; breath-cage on Calm (Starlight Watch #39) — on main, not verified shipped
- NET-606: Keep Start/Done fully above Watch bezel (Starlight Watch #40) — on main, not verified shipped
- NET-605: Loadable Sad, Anxious, Focused mind sessions (Starlight Watch #41) — on main, not verified shipped
- NET-608: Top-align STARLIGHT; keep Begin/Start/Done above bezel (Starlight Watch #42) — on main, not verified shipped
- NET-607: Apps-style bubble map for mind states (Starlight Watch #43) — on main, not verified shipped
- NET-569: delay main-daemon emoji until after read (Starlight Mac #138) — on main, not verified shipped
- NET-570: Name & picture quiet stats strip (Starlight Mac #139) — on main, not verified shipped
- NET-571: Identity regenerating summary + notes list (Starlight Mac #140) — on main, not verified shipped
- NET-572: Contextual primary daemon emoji reactions (Starlight Mac #141) — on main, not verified shipped
- NET-573: expand Personalization greeting languages (Starlight Mac #142) — on main, not verified shipped
- NET-577: Apple FM injects Personalization focus/communicate (Starlight Mac #143) — on main, not verified shipped
- NET-580: Identity note timestamps and stamped writes (Starlight Mac #144) — on main, not verified shipped
- NET-584: shared Personalization for all local daemon backends (Starlight Mac #145) — on main, not verified shipped

Fixed

- NET-587: restore Watch Journal primary (direct fragments, undo #551) (Starlight iOS #553) — on main, not verified shipped
- Fix blank Settings Identity/Memory timestamps after #556 scrub loop (Starlight iOS #557) — on main, not verified shipped
- Fix MindAppsViewModel duplicate deinit redeclaration (Starlight iOS #560) — on main, not verified shipped
- NET-560: Fix Mac Private + States speech dictation (Network Mac #30) — on main, not verified shipped
- NET-562: Fix LocalChatView pinLatest Sendable concurrency warnings (Network Mac #32) — on main, not verified shipped
- NET-602: Fix MindPresence Xcode source paths (Starlight Watch #37) — on main, not verified shipped

Dec 3

### Database security hardening and platform polish

New

- NET-792: Add contributor role for wire pending read and posting (Network #281)
- NET-616: Add Overthinking racing-loop interrupt mind session (Starlight Watch #49) — on main, not verified shipped
- NET-618: Add Tense body-tension release mind session (Starlight Watch #50) — on main, not verified shipped
- NET-619: Add Restless can't-settle land mind session (Starlight Watch #51) — on main, not verified shipped
- NET-620: Add Reactive snap-back catch mind session (Starlight Watch #52) — on main, not verified shipped
- NET-621: Add Looping stuck-on-replay step-out mind session (Starlight Watch #53) — on main, not verified shipped
- NET-622: Add Stuck can't-start lock-unlock mind session (Starlight Watch #54) — on main, not verified shipped
- NET-623: Add Triggered set-off recalibrate mind session (Starlight Watch #55) — on main, not verified shipped
- NET-624: Add Sleep night wind-down mind session (Starlight Watch #56) — on main, not verified shipped
- NET-625: Add Dreams dream-side explore mind session (Starlight Watch #57) — on main, not verified shipped
- NET-626: Add Wake morning land mind session (Starlight Watch #58) — on main, not verified shipped
- NET-627: Add tiny SF Symbol state icons on mind bubbles (Starlight Watch #59) — on main, not verified shipped
- NET-628: Add Wired wired-but-tired unplug mind session (Starlight Watch #60) — on main, not verified shipped
- NET-629: Add Drained tired-drained refill mind session (Starlight Watch #61) — on main, not verified shipped

Improved

- NET-782: Pin empty search_path on DEFINER invite/slug triggers (Network #271)
- NET-783: Freeze profiles_public SECURITY DEFINER column contract (Network #272)
- NET-784: Revoke client EXECUTE on DEFINER trigger RPCs (Network #273)
- Refresh leaked-password protection runbook (NET-786) (Network #274)
- NET-785: Pin empty search_path on remaining INVOKER functions (Network #275)
- NET-787: Restrict pending wire_items SELECT to elevated roles (Network #276)
- NET-788: Scope message UPDATE columns to reaction-only (Network #277)
- NET-789: Consolidate overlapping journal UPDATE RLS policies (Network #278)
- NET-790 staging Supabase project apply and env steps (Network #279)
- NET-791: move auth credential actions into useAuthSession (Network #280)
- NET-793: align eslint 10 peers for npm ci (Network #282)
- Align Discover empty copy with iOS (Network #283)
- Align Library empty framing with iOS (Network #284)
- Keep greeting-prefixed daemon bubbles as one paragraph (Starlight #334)
- Daemon nudges default off; gate main + other sends (Starlight #335)
- Randomize main check-in timing; skip while unreplied (Starlight #337) — on main, not verified shipped
- Open other-daemon Loop taps on the existing mind_app_messages thread (Starlight #338)
- Daily email second paragraph is a suggestion, not a question (Starlight #339)
- Continuity and light counter-loops in throughout check-ins (Starlight #340)
- Activate Routines Daily memo (voice_checkin) delivery (Starlight #341)
- Unify check-in planner across email, in-app, and voice (Starlight #342) — on main, not verified shipped
- Light presence for throughout check-ins (Starlight #343)
- NET-753: Counter-loops that stick across the week (Starlight #344)
- NET-754: Deeper presence without obligation (Starlight #345)
- NET-755: Capture that comes back in the next beat (Starlight #346)
- NET-758: Weekly Grok pattern beat in main chat (Starlight #347)
- NET-774: Clear other-daemon persona seeds to topic defaults (Starlight #348)
- NET-777: Evening voice memo 15–35s narrative (Starlight #349)
- NET-780: Focus Memory for daily beats + weekly wider window (Starlight #350)
- NET-805: Identity + all Memory + recent turns for loops (Starlight #351)
- NET-812: Weekly Memory from substance, not a quota (Starlight #352)
- NET-811: Keep Memory first-added dates across paraphrase merges (Starlight #353)
- NET-813: per-daemon Identity + Memory; Personalization from main (Starlight #354)
- NET-816: scrub Inception labeling from Starlight web UI (Starlight #355)
- NET-617: Launch Watch companion on mind bubble map (Starlight iOS #568) — on main, not verified shipped
- iOS: Loop/nudge taps open existing other-daemon chat (Starlight iOS #570) — on main, not verified shipped
- Stop re-notifying already-delivered check-in / Loop banners (Starlight iOS #571) — on main, not verified shipped
- Hide Connectors and Watch Settings hub entries (Starlight iOS #572) — on main, not verified shipped
- Keep starlight.timezone synced when Appearance timezone is Automatic (Starlight iOS #573) — on main, not verified shipped
- NET-644: Reopen the same daemon thread after journal, save, or nudge (Starlight iOS #574) — on main, not verified shipped
- NET-748 Quiet craft polish for daily open feel (Starlight iOS #575) — on main, not verified shipped
- Warm local model when main chat opens (NET-756) (Starlight iOS #576) — on main, not verified shipped
- Long message detail view (NET-757) (Starlight iOS #577) — on main, not verified shipped
- Move emoji reactions left of message bubbles (NET-760) (Starlight iOS #578) — on main, not verified shipped
- Daemons list: last message + timestamp (NET-761) (Starlight iOS #579) — on main, not verified shipped
- Daemons + opens Daemon Store directly (NET-762) (Starlight iOS #580) — on main, not verified shipped
- Routines Weekly Pattern section (NET-759) (Starlight iOS #581) — on main, not verified shipped
- Daemon Store shows full inception daemon catalog (NET-765) (Starlight iOS #583) — on main, not verified shipped
- NET-767: Overwrite stable daemon avatar paths (Starlight iOS #585) — on main, not verified shipped
- NET-771: Inception Thinking… uses message body font (Starlight iOS #586) — on main, not verified shipped
- NET-764: Daemons list separators full width (Starlight iOS #587) — on main, not verified shipped
- NET-768: Default Journal then Daemons front pins (Starlight iOS #588) — on main, not verified shipped
- NET-769: Other-daemon settings use renamed display name (Starlight iOS #589) — on main, not verified shipped
- NET-770: Other daemons default to topic title, no stock avatar (Starlight iOS #590) — on main, not verified shipped
- NET-778: Wider evening voice-memo bubble with pause and speaking bars (Starlight iOS #592) — on main, not verified shipped
- NET-779: Compact waveform progress for evening voice-memo bubble (Starlight iOS #593) — on main, not verified shipped
- NET-800: Inception Delivered→Read and Typing lead-in parity (Starlight iOS #594) — on main, not verified shipped
- NET-802: Inception keyboard re-pin and composer focus parity (Starlight iOS #595) — on main, not verified shipped
- NET-806: Inception Spark card and spatial avatar parity (Starlight iOS #596) — on main, not verified shipped
- NET-808: Persist Inception reactions and daemon auto-tapbacks (Starlight iOS #597) — on main, not verified shipped
- NET-814: Scrub user-facing Inception labels from Daemons UI (Starlight iOS #598) — on main, not verified shipped
- Avoid opening System Settings behind Accessibility permission prompt (NetWhisper #42) — on main, not verified shipped
- NET-639: set WKWatchOnly for watch-only install (Network Watch #4) — on main, not verified shipped
- NET-640: real terrain-style map (not hybrid) (Network Watch #5) — on main, not verified shipped
- NET-641: Network N mark as Watch AppIcon (Network Watch #6) — on main, not verified shipped
- NET-642: pitched relief map + document no MapKit topo (Network Watch #7) — on main, not verified shipped
- NET-643: Watch home AppIcon N mark (no green) (Network Watch #8) — on main, not verified shipped
- Watch app icon N mark (Network Watch #9) — on main, not verified shipped
- NET-614: Pan mind bubble map like Watch Apps home (Starlight Watch #48) — on main, not verified shipped
- NET-630: Denser mind bubble map, Starlight overlay, long-press rearrange (Starlight Watch #62) — on main, not verified shipped
- NET-631: Full-bleed edge-to-edge mind bubble map (no letterboxing) (Starlight Watch #63) — on main, not verified shipped
- NET-632: watchOS-safe list reorder (no editMode) (Starlight Watch #64) — on main, not verified shipped
- NET-635: Alpha-sort pager, top-left list toggle, no STARLIGHT (Starlight Watch #66) — on main, not verified shipped
- NET-636: Full-screen mind session player (drop 84pt ring cap) (Starlight Watch #67) — on main, not verified shipped
- NET-638: Longer Angry snap-out with dense successive haptics (Starlight Watch #69) — on main, not verified shipped
- Split DiscoverView into search, chips, dictation, list chrome (NET-794) (Network iOS #85) — on main, not verified shipped
- NET-752: Mac Loop tap opens existing other-daemon chat (Starlight Mac #147) — on main, not verified shipped
- NET-796: Mac evening voice-memo waveform chrome (Starlight Mac #148) — on main, not verified shipped
- NET-797: pin emoji reactions left of bubble (Starlight Mac #149) — on main, not verified shipped
- NET-798: hide Connectors from Settings hub (Starlight Mac #150) — on main, not verified shipped
- NET-799: Routines Weekly Pattern toggle (Starlight Mac #151) — on main, not verified shipped
- NET-801: Routines Daily memo toggle and schedule (Starlight Mac #152) — on main, not verified shipped
- NET-803: long messages open detail on tap (Starlight Mac #154) — on main, not verified shipped
- NET-804: Sync device timezone when Appearance Automatic is on (Starlight Mac #155) — on main, not verified shipped
- NET-809: Daemons list last message + full-bleed separators (Starlight Mac #156) — on main, not verified shipped
- NET-810: Inception Thinking… uses message body font (Starlight Mac #157) — on main, not verified shipped
- NET-815: Scrub Inception(s) labeling from Mac UI (Starlight Mac #158) — on main, not verified shipped
- NET-817: Find-in-chat highlight + reply quote chrome (Starlight Mac #159) — on main, not verified shipped
- NET-818: Private hands-free fail-closed polish (Starlight Mac #160) — on main, not verified shipped

Fixed

- NET-763: Fix TimezoneAutoSync compile errors (Starlight iOS #582) — on main, not verified shipped
- Fix Swift concurrency and List modifier errors (Starlight iOS #591) — on main, not verified shipped
- NET-633: Restore one-by-one swipe mind session pager (Starlight Watch #65) — on main, not verified shipped

Removed

- Drop other-daemon Loop card title preface (Starlight #336)
- Drop other-daemon Loop card sparkle/title/chevron preface (Starlight iOS #569) — on main, not verified shipped
- NET-634: remove WKWatchOnly for standalone Watch install (Network Watch #3) — on main, not verified shipped
- NET-637: Drop list/X; swipe-right dismiss; center player (Starlight Watch #68) — on main, not verified shipped
- Drop other-daemon Loop card sparkle/title/chevron preface (Starlight Mac #146) — on main, not verified shipped

Dec 4

### Starlight and iOS at scale: catalog, search, and disclaimers

New

- Add Network+ section to Account Settings (Starlight iOS #599) — on main, not verified shipped
- NET-914: Add PrivacyInfo.xcprivacy for iOS + Watch (Starlight iOS #621) — on main, not verified shipped
- NET-958: Seed Daemons display names before first paint (Starlight iOS #660) — on main, not verified shipped
- NET-984: Add dynamic status rail to daemon chats (Starlight iOS #681) — on main, not verified shipped
- NET-996: Add Account settings Disclaimer entry (Starlight iOS #695) — on main, not verified shipped
- NET-894: Add weekly script-check Actions workflow (Network Mac #38) — on main, not verified shipped

Improved

- Align catalog loading labels with iOS (Network #286)
- Align universal search empty and retry copy with iOS (Network #287)
- NET-852: Wire feed paper headlines (Network #288)
- NET-966: Inceptions Disclaimer page at /disclaimer (Network #290)
- NET-970: Rewrite /disclaimer as general Network page (Network #291)
- NET-819: Baselining practice-shell schema (daemon_settings + shared loop ledger) (Starlight #356)
- NET-820: Edge practice-shell runtime (slots, settings, phase machine) (Starlight #357)
- NET-822: Somni practice-shell domain pack (Starlight #359)
- NET-823: Breathwork practice-shell domain pack (Starlight #360)
- NET-827: Mint practice-shell domain pack (Starlight #361)
- NET-825: Arriva practice-shell domain pack (Starlight #362)
- NET-826: Goda practice-shell domain pack (Starlight #363)
- NET-832: Mova practice-shell domain pack (Starlight #364)
- NET-829: Ember practice-shell domain pack (Starlight #365)
- NET-831: Coda practice-shell domain pack (Starlight #366)
- NET-828: Vera practice-shell domain pack (Starlight #367)
- NET-833: Ash practice-shell domain pack (Starlight #368)
- NET-835: Inky practice-shell domain pack (Starlight #369)
- NET-836: Lex practice-shell domain pack (Starlight #370)
- NET-839: Park practice-shell domain pack (Starlight #371)
- NET-840: Landa practice-shell domain pack (Starlight #372)
- NET-837: Hold practice-shell domain pack (Starlight #373)
- NET-841: Gratia practice-shell domain pack (Starlight #374)
- NET-838: Seal practice-shell domain pack (Starlight #375)
- NET-842: Sensa practice-shell domain pack (Starlight #376)
- NET-843: Mira practice-shell domain pack (Starlight #377)
- NET-844: Mora practice-shell domain pack (Starlight #378)
- NET-845: Lona practice-shell domain pack (Starlight #379)
- NET-846: Deduplicate daemonRuntime imports (Starlight #380)
- NET-847: Inception mirror Network history consent (Starlight #381)
- NET-848: web daemon /play chat read-only (Starlight #382)
- NET-849/NET-850: Identity living doc, daemon Memory, Daemons label (Starlight #383)
- NET-859 Leta practice-shell domain pack (Starlight #384)
- NET-861: Tilt practice-shell domain pack (Starlight #385)
- Pact practice-shell domain pack (NET-866) (Starlight #386)
- NET-860 Flint practice-shell anger daemon (Starlight #387)
- NET-867: Gather practice-shell domain pack (Starlight #388)
- NET-862: Mend practice-shell domain pack (Starlight #389)
- NET-865: Sort practice-shell domain pack (cognitive overwhelm) (Starlight #390)
- NET-871: Edge practice-shell domain pack (Starlight #391)
- NET-868: Bridge practice-shell social first-step pack (Starlight #392)
- NET-869 Anchor practice-shell values-check daemon (Starlight #393)
- NET-873: Spark curiosity practice-shell daemon (Starlight #394)
- NET-864: Nudge practice-shell domain pack (Starlight #395)
- NET-872: Brace practice-shell domain pack (Starlight #396)
- NET-857: Longevity daemon seed + practice-shell pack (Starlight #399)
- NET-877: Quell envy/comparison practice-shell domain pack (Starlight #400)
- NET-878: Shore grief/loss practice-shell domain pack (Starlight #401)
- Cursor/net 880 reel replay practice shell 9c0f (Starlight #402)
- NET-881: Pledge practice-shell domain pack (Starlight #403)
- NET-882: Equanimity practice-shell daemon (Starlight #404)
- NET-883: Ledger practice-shell daemon (Starlight #405)
- NET-885: Echo practice-shell domain pack (Starlight #406)
- NET-884: Hinge hard-ask practice-shell daemon (Starlight #407)
- NET-886: Beacon practice-shell domain pack (one true priority) (Starlight #408)
- NET-887: Veil privacy practice-shell daemon (Starlight #409)
- NET-889: Threshold practice-shell domain pack (Starlight #410)
- NET-888: Latch worry-loop practice-shell domain pack (Starlight #411)
- NET-890: Marrow under-surface practice-shell daemon (Starlight #412)
- Daily email: don't skip on unanswered in-app; reject question prompts (Starlight #413)
- NET-937: stop gating daemon Loops on unread-nudge flags (Starlight #415)
- NET-949: Loop-scoped journal scans; no interactive bind (Starlight #416)
- NET-979: raise daily memo spoken band to ~30–45s (Starlight #417)
- NET-856: Downloadable ONNX Kokoro under Private Models → Voices (Starlight iOS #600) — on main, not verified shipped
- NET-891: Consolidate per-PR script checks into weekly workflow (Starlight iOS #602) — on main, not verified shipped
- NET-900: Voices copy — prefer Kokoro without Zoe callout (Starlight iOS #606) — on main, not verified shipped
- NET-902: Kokoro voice dropdown + preview (keep Apple Premium) (Starlight iOS #608) — on main, not verified shipped
- NET-903: Optional Speak on longer daemon messages (Starlight iOS #609) — on main, not verified shipped
- NET-904: polish Kokoro voice picker + full English catalog (Starlight iOS #610) — on main, not verified shipped
- NET-905: launch with animated mark from first frame (Starlight iOS #611) — on main, not verified shipped
- NET-906: Speak on long daemon bubbles (main + other) (Starlight iOS #612) — on main, not verified shipped
- NET-907: Menu → Inceptions shell (Starlight iOS #613) — on main, not verified shipped
- NET-908: per-language Kokoro voice pickers (Starlight iOS #614) — on main, not verified shipped
- NET-909: thinking/Typing… font matches bubble text (Starlight iOS #615) — on main, not verified shipped
- NET-911: Focus settle pack + Inception journey player (Starlight iOS #617) — on main, not verified shipped
- NET-912: Inception delivery + Memory slots + routine stub (Starlight iOS #619) — on main, not verified shipped
- NET-913: InceptionDelivery ChatMessage arg order (meta before createdAt) (Starlight iOS #620) — on main, not verified shipped
- NET-915: earlier first Speak + player polish (Starlight iOS #622) — on main, not verified shipped
- NET-916: other-daemon custom name + profile pic don’t persist (Starlight iOS #623) — on main, not verified shipped
- NET-917: Match other-daemon back button to Menu circular control (Starlight iOS #624) — on main, not verified shipped
- NET-918: move Explore feed timestamp to bottom right (Starlight iOS #625) — on main, not verified shipped
- NET-919: sort Account additional languages alphabetically (Starlight iOS #626) — on main, not verified shipped
- NET-920: Inceptions store v1 — catalog Get/Purchase + library (Starlight iOS #627) — on main, not verified shipped
- NET-923: slow Focus Settle procedural visual for meditative pacing (Starlight iOS #630) — on main, not verified shipped
- NET-924: Revert CircularDismissButton to transparent chevron (Starlight iOS #631) — on main, not verified shipped
- NET-925: Hide iOS 26 toolbar glass on transparent dismiss chrome (Starlight iOS #632) — on main, not verified shipped
- NET-927: Inceptions Store — Network billing, free confirm, search, detail (Starlight iOS #633) — on main, not verified shipped
- NET-926: Bake Xcode Validate Settings into Starlight + Watch (Starlight iOS #634) — on main, not verified shipped
- NET-928: move Inceptions gear explainer into Settings (Starlight iOS #635) — on main, not verified shipped
- NET-929: InceptionStoreListing Hashable for navigationDestination (Starlight iOS #636) — on main, not verified shipped
- NET-930: Bake remaining Xcode Validate Settings (Starlight iOS #637) — on main, not verified shipped
- NET-932: Rename MindApps → Daemons for Daemons product UI (Starlight iOS #639) — on main, not verified shipped
- NET-939: other-daemon chat ready offline for local turns (Starlight iOS #640) — on main, not verified shipped
- NET-938: Transparent circular back/+ chrome, Daemons off-white, Store custom names (Starlight iOS #641) — on main, not verified shipped
- NET-940: Hold all Inception journey spins at opening calmer pace (Starlight iOS #642) — on main, not verified shipped
- NET-942: start animated launch logo immediately on appear (Starlight iOS #644) — on main, not verified shipped
- NET-944: Soften frosted circular chrome + dark ring (Starlight iOS #646) — on main, not verified shipped
- NET-946: Taller Daemons rows, no between-row lines (Starlight iOS #648) — on main, not verified shipped
- NET-947: Daemon Store detail before Install + topical placeholders (Starlight iOS #649) — on main, not verified shipped
- NET-948: Memory captions from real stamps only (Starlight iOS #650) — on main, not verified shipped
- NET-950: Stop Xcode Validate Settings Inherit Team prompt (Starlight iOS #651) — on main, not verified shipped
- NET-949: Main daemon owns Journal chat bind (Starlight iOS #652) — on main, not verified shipped
- NET-952: Soft haptic on Daemons release-to-open (Starlight iOS #654) — on main, not verified shipped
- NET-951: Journal UI shows All only (Starlight iOS #655) — on main, not verified shipped
- NET-954: Identity Settings as living document (Starlight iOS #656) — on main, not verified shipped
- NET-955: Kokoro gender map default; Apple optional (Starlight iOS #657) — on main, not verified shipped
- NET-956: Inceptions Settings keep-awake, count, feeds (Starlight iOS #658) — on main, not verified shipped
- NET-959: Settings → Daemons tab + alphabetical hub (Starlight iOS #661) — on main, not verified shipped
- NET-960: Settings → Daemons hub uses sparkle icon (Starlight iOS #662) — on main, not verified shipped
- NET-962: Progressive soft haptics on Daemons pull (Starlight iOS #663) — on main, not verified shipped
- NET-963: Other Daemon iOS notifications default ON + clear gate (Starlight iOS #664) — on main, not verified shipped
- NET-964: Two thinking-animation variants before Typing… (Starlight iOS #665) — on main, not verified shipped
- NET-965: Inceptions store/detail copy polish + Disclaimer links (Starlight iOS #667) — on main, not verified shipped
- NET-967: Account order Network Account → Network+ → Languages (Starlight iOS #668) — on main, not verified shipped
- NET-968: Polish Private Models Selection and voice copy (Starlight iOS #669) — on main, not verified shipped
- NET-969: Identity scaffold for focus/communicate; Personalization nav Save (Starlight iOS #670) — on main, not verified shipped
- NET-971: Inceptions Settings library/customize/keep-awake copy polish (Starlight iOS #671) — on main, not verified shipped
- NET-972: Routines Save top-right + remove bottom explainer (Starlight iOS #672) — on main, not verified shipped
- NET-974: Journal feed copy — Fed to daemon + Loops (Starlight iOS #673) — on main, not verified shipped
- NET-975: Compact Private Models Voices subtitle (Starlight iOS #674) — on main, not verified shipped
- NET-976: Lowercase daemons and routines in Network+ copy (Starlight iOS #675) — on main, not verified shipped
- NET-977: Simplify Journal sync explainer copy (Starlight iOS #676) — on main, not verified shipped
- NET-978: Name & picture age + message count more visual (Starlight iOS #677) — on main, not verified shipped
- NET-973: Routines Every day / Weekdays / Choose days (Starlight iOS #678) — on main, not verified shipped
- NET-983: Clear Other Daemon “Thinking…” on offline/error (Starlight iOS #680) — on main, not verified shipped
- NET-985: Make menu row chevrons slightly stronger (Starlight iOS #682) — on main, not verified shipped
- NET-986: Pinned quick-access bubbles get per-pin colors (Starlight iOS #683) — on main, not verified shipped
- NET-987: Use configured daemon name in resume nudge + soften copy (Starlight iOS #684) — on main, not verified shipped
- NET-989: Make selected additional languages easier to see (Starlight iOS #686) — on main, not verified shipped
- NET-990: Make Apple voices download path explicit (Starlight iOS #687) — on main, not verified shipped
- NET-991: Show Network+ Active status in green (Starlight iOS #688) — on main, not verified shipped
- NET-992: Keep language selection in Personalization (Starlight iOS #689) — on main, not verified shipped
- NET-993: Tighten Personalization call-you length limit (Starlight iOS #690) — on main, not verified shipped
- NET-981: polish private mode voice orb flow (Starlight iOS #691) — on main, not verified shipped
- NET-942: shorten returning-user splash gate and defer startup warm work (Starlight iOS #692) — on main, not verified shipped
- NET-995: Let Appearance choose Pin 1 and Pin 2 colors separately (Starlight iOS #694) — on main, not verified shipped
- NET-998: Disable Routines Save until changes exist (Starlight iOS #697) — on main, not verified shipped
- NET-999: Journal edit Save dirty-gate (empty still blocked) (Starlight iOS #698) — on main, not verified shipped
- NET-1000: Journal optional note colors + filter-by-color (Starlight iOS #699) — on main, not verified shipped
- NET-1001: Rename user-facing Journal to Notes (Starlight iOS #700) — on main, not verified shipped
- NET-1002: one-line pin helper copy (Starlight iOS #701) — on main, not verified shipped
- NET-1003: Account dirty-gated top-right Save (Starlight iOS #702) — on main, not verified shipped
- NET-992: Account System Language, Sign out, login blurb (Starlight iOS #703) — on main, not verified shipped
- NET-995: First/Second Pin palette + glyph contrast (Starlight iOS #704) — on main, not verified shipped
- NET-986: Notes color in More menu; filter in-use only (Starlight iOS #705) — on main, not verified shipped
- NET-874 Watch mind card harden and punchier Angry (Starlight Watch #70) — on main, not verified shipped
- NET-875 Watch mind time-aware browse order (Starlight Watch #71) — on main, not verified shipped
- NET-893: Consolidate per-PR script checks into weekly workflow (Starlight Watch #72) — on main, not verified shipped
- NET-895: weekly portable verify; keep Xcode build on PR (Network iOS #86) — on main, not verified shipped
- NET-935: Android Daemons vs Inceptions naming map (Starlight Android #55) — on main, not verified shipped
- NET-855: Mac Identity living doc + daemon Memory (Starlight Mac #161) — on main, not verified shipped
- NET-892: Consolidate per-PR script checks into weekly workflow (Starlight Mac #162) — on main, not verified shipped
- NET-935: Routines UX parity on Mac settings (Starlight Mac #164) — on main, not verified shipped
- NET-936: Private Models copy parity on Mac settings (Starlight Mac #165) — on main, not verified shipped
- NET-937: Identity and Personalization parity on Mac settings (Starlight Mac #166) — on main, not verified shipped
- NET-938: Inceptions disclaimer copy parity on Mac (Starlight Mac #167) — on main, not verified shipped

Fixed

- NET-933: rename web Daemons surface; fix Inceptions Player copy (Starlight #414)
- NET-896: Fix Missing package product Supabase / SwiftLlama / KokoroONNX (Starlight iOS #603) — on main, not verified shipped
- NET-898: Fix Kokoro MainActor isolation for Voices settings (Starlight iOS #604) — on main, not verified shipped
- NET-899: Fix Kokoro install after download (ZIP data descriptor) (Starlight iOS #605) — on main, not verified shipped
- NET-910: Fix AVAudioSession Hang Risk (async activate/deactivate) (Starlight iOS #616) — on main, not verified shipped
- NET-921: fix AVAudioTime.isValid compile error (Starlight iOS #628) — on main, not verified shipped
- NET-922: restore other-daemon Name & picture on header tap (Starlight iOS #629) — on main, not verified shipped
- NET-931: Restore circular outlined back chevron + Daemons hairline (Starlight iOS #638) — on main, not verified shipped
- NET-943: Restore frosted translucent circular back/+ chrome (Starlight iOS #645) — on main, not verified shipped
- NET-957: Restore local morning UN + other-daemon display names (Starlight iOS #659) — on main, not verified shipped
- NET-994: fix private voice orb compile regression (Starlight iOS #693) — on main, not verified shipped
- NET-934: rename Mac Daemons surface; fix Inceptions Player copy (Starlight Mac #163) — on main, not verified shipped

Removed

- NET-901: Drop Bonsai hard ≥8 GB RAM download gate (Starlight iOS #607) — on main, not verified shipped
- NET-941: Drop source icon on Nexus Wire detail (Starlight iOS #643) — on main, not verified shipped
- NET-953: Remove hairline under Daemons nav chrome (Starlight iOS #653) — on main, not verified shipped
- NET-982: Remove Inceptions Store message above Disclaimer (Starlight iOS #679) — on main, not verified shipped
- NET-988: Remove redundant inline Personalization save (Starlight iOS #685) — on main, not verified shipped
- NET-997: Remove Other daemon notifications from Daemons settings (Starlight iOS #696) — on main, not verified shipped

Dec 5

### iOS settings and voices

Improved

- NET-997: Include German Siri Voice 3 in Apple voice list (Starlight iOS #708) — on main, not verified shipped
- NET-996: Notes sync timestamp shows date not just time (Starlight iOS #709) — on main, not verified shipped
- NET-994: Harden Notes in-use color filter (keep list color bar) (Starlight iOS #710) — on main, not verified shipped
- NET-993: Account label colors + Display Name / Chat History title case (Starlight iOS #711) — on main, not verified shipped
- NET-740: Steady/Calm Breath cage Inception (Starlight iOS #712) — on main, not verified shipped
- NET-991: Account remove Network+ Status/Active one-liner (Starlight iOS #713) — on main, not verified shipped

Fixed

- NET-990: Fix Apple voices download path to Read & Speak (Starlight iOS #707) — on main, not verified shipped

Removed

- NET-998: Remove Inceptions settings bottom Disclaimer (Starlight iOS #706) — on main, not verified shipped
