---
layout: default
title: "Late November changelog: 23–30 November 2026"
date: 2026-11-30T23:59:00+00:00
---

## Late November changelog: 23–30 November 2026

This post covers changes that landed on the default branch after the [23 November update](https://network.com.de/2026/11/23/november-update.html), through the end of 30 November 2026. Unmerged work is left out.


## Nov 2026

561 updates

Nov 23

## Watch pairing, NetWhisper, and Daily Memo

New

- Add reversible Open at Login toggle to NetWhisper menu (NetWhisper #25)
- Add single flowing-wave macOS app icon without changing menu-bar status icon (NetWhisper #28)
- Create the Network iOS repository (Network iOS 9afba3d2)

Improved

- iOS: visually separate replied-to text from your new message (Starlight iOS #428)
- iOS embedded Watch: scope publicClientKey to approved Journal pairing (Starlight iOS #429)
- Watch: show pairing code locally and require iPhone entry (Starlight Watch #24)
- iOS: minimal Watch sign-in with manually entered code (Starlight iOS #430)
- iOS: make Watch code verification responsive, retry when unreachable (Starlight iOS #433)
- iOS: make Daemons pull deliberate with a moving labeled sparkle cue (Starlight iOS #432)
- iOS: replace overlapping Daemons pull capsule with ring-to-sparkle footer (Starlight iOS #434)
- Watch: restore STARLIGHT and request approval from paired iPhone without code (Starlight Watch #26)
- iOS: approve already paired Starlight Watch without six-digit codes (Starlight iOS #435)
- iOS: invert completed Daemons progress ring to filled badge with contrasting sparkle (Starlight iOS #436)
- Highlight Copied to Clipboard bubble in soft marker yellow (NetWhisper #26)
- Sync embedded Watch native Connect navigation and defer legacy queue during sign-in (Starlight iOS #438)
- Replace copied-to-clipboard capsule with soft marker-stroke highlight (NetWhisper #27)
- Animate NetWhisper dictation waveform in blue, teal and mint (NetWhisper #29)
- Use a monochrome flowing-wave icon in the NetWhisper menu bar (NetWhisper #33)
- Thicken NetWhisper menu-bar wave for better contrast (NetWhisper #34)
- Network iOS SwiftUI MVP: Discover, Detail, Library, Account (Network iOS #1)
- iOS: always show Dolphin and Bonsai local models with compatibility explanations (Starlight iOS #437)
- Make Daily Memo injections simple, relevant and useful instead of fictional (Starlight #127)

Fixed

- Watch: fix undefined publicClientKey in direct Journal sign-in (Starlight Watch #23)
- iOS embedded Watch: fix reintroduced publicClientKey sign-in compile error (Starlight iOS #431)
- Watch: fix untappable pairing controls and support queued verification (Starlight Watch #25)
- Fix unresponsive Watch Connect tap with native navigation and deferred legacy transfers (Starlight Watch #27)
- Fix auto-insert so transcript lands in focused field (NetWhisper #30)
- Fix deprecated activation fallback and ambiguous UniChar initializer (NetWhisper #31)
- fix Watch ↔ iPhone pairing: persist request, sync reply, dual-path approve (Starlight iOS #439)

Removed

- Remove occasional trailing [BLANK_AUDIO] from Whisper dictation (NetWhisper #32)

Nov 24

## Network search, Library, and Lucy coaching

New

- Add two-factor authentication management and refine membership row (Network #154).
- Add cross-product release management protocol (Network #163).
- Add Network PR verification and dependency review (Network #167).
- Add native local verification and dependency review (Network iOS #16)
- Add native local verification and dependency review (Starlight iOS #441)
- Add native local verification and dependency review (Starlight Mac #97)
- Add native local verification and dependency review (NetWhisper #41)
- Add native local verification and dependency review (Starlight Watch #29)
- Add native local verification and dependency review (Starlight Android #19)
- Add account data download and address deletion blockers (Network #182).
- Add isolated browser regression tests for account and billing flows (Network #183).

Improved

- Network iOS polish: Discover, Library, Account, Post Artifact (Network iOS #2)
- Update the Network iOS README (Network iOS 65d5864d)
- Rename app target/product to NetworkApp to avoid system Network framework collision (Network iOS #3)
- Draw-on animated Network N launch splash (Network iOS #5)
- States scroll and artifact title wrap (Network iOS #6)
- Ignore CancellationError on Account session/profile loads (Network iOS #7)
- Cap animated splash N to small centered mark (Network iOS #10)
- Distinguish canceled dictation from no speech detected and transcription failures (NetWhisper #35)
- Insert dictation into the stop-time focused field (NetWhisper #36)
- Consolidate artifact management into Library (Network #128).
- Separate Network search from shared state recommendations (Network #131).
- Refine homepage navigation search and compact state selector (Network #132).
- Document Network search content inventory (Network #133).
- Place rotating reflection prompt above homepage state box (Network #134).
- Sort search categories and simplify labels (Network #135).
- Raise homepage reflection prompt and state box (Network #136).
- Unify homepage typography and add state box dictation (Network #137).
- Unify homepage and state box typography with DM Sans (Network #138).
- Use pure white Network page background (Network #139).
- Match page and state box backgrounds to reference colors (Network #140).
- Split and expand check-in and state box prompt pools (Network #141).
- Refine state composer and responsive prompts (Network #143).
- Increase spacing between Network title and prompt (Network #145).
- Port updated Network homepage to native Discover (Network iOS #12)
- Reduce state box text size (Network #146).
- Reduce state box text size (Network iOS #13)
- Lighten the Network page background (Network #147).
- Lighten page background to match web (Network iOS #14)
- Bring artifact state dropdown chevron closer to label (Network #148).
- Redesign and harden Account Settings (Network #149).
- Enable infinite scrolling on Network Feed (Network #150).
- Use pure white page background (Network #151).
- Use pure white page background (Network iOS #15)
- Unify Network Feed row layout (Network #152).
- Simplify public profiles and focus Feed on artifacts and wires (Network #153).
- Show feedback confirmation and simplify form styling (Network #155).
- Simplify Network+ membership page and repair billing integration (Network #156).
- Automatically finish dictation after 15 seconds of silence (NetWhisper #37)
- Hide billing management for complimentary Network+ memberships (Network #158).
- Experimental live Whisper transcription and automatic text insertion (NetWhisper #38)
- Preserve Xcode fixes for AXUIElement conversions (NetWhisper #39)
- Document and gate account deletion rollout (Network #159).
- Harden paid Network+ checkout and document deployment (Network #160).
- Prepare Network web 1.1.0 release (Network #161).
- Scope Stripe lifecycle events to Network+ and prepare webhook rollout (Network #162).
- Serialize account deletion cancellation and permanent purge (Network #164).
- Simplify automatic insertion to clipboard-first HID Cmd+V (NetWhisper #40)
- Replace blanket Starlight deployments with explicit owned endpoint rollout (Starlight #128)
- Protect Network+ entitlement and document authorization audit (Network #165).
- Establish shared design tokens and platform capability matrix (Network #168).
- Define privacy-safe observability and operational alerts (Network #169).
- Bump actions/checkout from 4.2.2 to 7.0.1 (Network #170).
- Define staging environment and shared backend ownership (Network #166).
- Bump actions/setup-node from 4.4.0 to 7.1.0 (Network #171).
- Bump globals from 16.5.0 to 17.14.0 (Network #172).
- Bump lucide-react from 0.563.0 to 1.77.0 (Network #173).
- Bump eslint-plugin-react-refresh from 0.4.26 to 0.5.8 (Network #174).
- Improve Network search relevance and candidate coverage (Network #175).
- Improve feed loading, empty and failure states (Network #176).
- Improve account deletion retry and deployment readiness (Network #178).
- Separate complimentary grants from paid Network+ entitlements (Network #179).
- Improve public artifact SEO and crawler privacy (Network #180).
- Improve mobile and keyboard navigation accessibility (Network #181).
- Lucy: adaptive lucid dreaming coaching (v1) (Starlight #129)
- Bump supabase/setup-cli from 1 to 3 (Starlight #130)
- Bump actions/setup-node from 4 to 7 (Starlight #131)
- Bump actions/checkout from 4 to 7 (Starlight #132)
- Bump typescript from 5.9.3 to 7.0.2 (Starlight #133)
- Bump @vitejs/plugin-react from 5.2.0 to 6.3.0 (Starlight #134)
- Bump @tailwindcss/vite from 4.3.3 to 4.3.5 (Starlight #135)
- Enforce Network history consent and journal opt-in on server (Starlight #137)
- Measure cloud Loop and Inception costs without quotas (Starlight #139)
- Centralize versioned daemon behavioral rules (Starlight #140)
- Simplify web access to supported Starlight features (Starlight #141).
- Expose backward-compatible Starlight API v1 metadata (Starlight #142)
- Prevent overlapping scheduled Loop and memo generation (Starlight #143)
- Bump actions/checkout from 4 to 7 (Starlight Mac #98)
- Bump actions/setup-python from 5 to 7 (Starlight Mac #99)
- NET-261: Restrict local cache file permissions (Starlight Mac #100)
- NET-264: Release old GGUF context before loading another model (Starlight Mac #101)
- NET-260: Add local Sparkle artifact verification gate (Starlight Mac #102)
- NET-262: Make Private Mode model catalog cache-only (Starlight Mac #103)
- NET-267: Improve compact Mac window and sidebar sizing (Starlight Mac #104)
- NET-263: Align Starlight dictation quick-stop and Fn debounce with NetWhisper (Starlight Mac #105)
- NET-266: Add configurable composer focus shortcut (Starlight Mac #106)
- NET-268: Add compact quick-access daemon window mode (Starlight Mac #107)
- NET-265: Pause and resume model downloads and validate before installing (Starlight Mac #108)
- Bump actions/checkout from 4 to 7 (Starlight iOS #442)
- Android: account-wide Loop language preferences (Starlight Android #18)
- Bump actions/setup-java from 4 to 6 (Starlight Android #20)
- Bump android-actions/setup-android from 3 to 4 (Starlight Android #21)
- Bump androidx.navigation:navigation-compose from 2.8.4 to 2.10.2 (Starlight Android #22)
- Bump gradle/actions from 4 to 6 (Starlight Android #23)
- Bump org.jetbrains.kotlinx:kotlinx-coroutines-test from 1.9.0 to 1.11.0 (Starlight Android #24)
- Bump io.ktor:ktor-serialization-kotlinx-json from 3.0.3 to 3.6.1 (Starlight Android #25)
- Bump io.github.jan-tennert.supabase:bom from 3.1.4 to 3.9.0 (Starlight Android #26)
- NET-270: Encrypt local cache values with Android Keystore (Starlight Android #27)
- NET-271: Separate fail-closed Private Mode from cloud chat (Starlight Android #28)
- NET-273: Harden existing native Inception Player (Starlight Android #30)
- NET-274: Wire fail-closed on-device dictation (Starlight Android #31)
- NET-275: Serialize offline journal mutations and preserve retry IDs (Starlight Android #32)
- NET-276: Establish local emulator and device regression gate (Starlight Android #33)
- NET-277: Add opt-in Android biometric and device credential lock (Starlight Android #34)
- NET-278: Refine Android composer and navigation styling (Starlight Android #35)
- Lucy: persistent coaching observations and conversation-aware Loops (Starlight #144)
- Lucy research: evidence corpus, LucidBench and experimental LoRA pipeline (Starlight #146)
- Bump @supabase/supabase-js from 2.109.0 to 2.119.2 (Starlight #148)
- Bump vite from 7.3.7 to 8.3.8 (Starlight #149)
- Persist the grounded Daily Memo prompt in database migrations (Starlight #150)
- Bump actions/checkout from 4 to 7 (Network iOS #17)
- Paginate public artifact catalog and server-side search (Network iOS #18)
- Isolate native account state and reject stale responses (Network iOS #19)
- Align native state matching with Network web (Network iOS #20)
- Keep specialized daemon chats inside the Daemons library (Starlight iOS #443)
- NET-279: Encrypt transcript and journal cache with Keychain-backed AES-GCM (Starlight Mac #109)
- NET-281: Verify Sparkle release identity and Ed25519 archive signature (Starlight Mac #110)
- NET-285: Release private inference sessions under memory pressure (Starlight Mac #111)
- NET-286: Persist GGUF resume data across application restarts (Starlight Mac #112)
- NET-287: Add independent floating Quick Daemon panel (Starlight Mac #113)
- NET-288: Customize Mac daemon keyboard shortcuts (Starlight Mac #114)
- NET-280: Verify legacy encrypted cache migration with device tests (Starlight Android #36)
- NET-282: Integrate local GGUF inference in Private Mode (Starlight Android #37)
- NET-284: Detect stale journal edits and preserve conflicting content (Starlight Android #39)
- NET-289: Add reactive Inception Player guidance and session persistence (Starlight Android #40)
- iOS: Lucy settings and journal permission (Starlight iOS #444)
- Per-Daemon settings: Lucy journal permission and training controls (Starlight #151)
- iOS: opt-in Lucy dream fragment saving (Starlight iOS #445)
- Lucy: ongoing lucid dreaming practice and recall-first wake flow (Starlight #152)
- Lucy: optional second-pass dream recall (Starlight #153)

Fixed

- Fix Discover FAB, web-like search/state, MainActor session pattern (Network iOS #4)
- Fix NetworkMark imageset invalid scale filenames (Network iOS #8)
- Fix Discover state picker scroll via sheet (Network iOS #9)
- Fix account deletion confirmation timing and billing cancellation (Network #157).
- Fix conditional router hook and remove unreachable code (Network #177).
- Correct explicit deployment command and require app build (Starlight #136)

Removed

- Remove artifact type labels; show state only (Network iOS #11)
- Remove redundant Library subtitle (Network #130).
- Remove trailing periods from state box prompts (Network #142).
- Remove expired chat exports through private Storage API (Starlight #138)
- iOS: shrink composer outer frame and remove grey seam over chat (Starlight iOS #440)

Nov 25

## Network homepage and Starlight apps

New

- Add native public Feed with artifacts and Nexus wires (Network iOS #21)
- Add native universal Network search (Network iOS #22)
- Promote Network+ entitlement / grants / purge seed SQL into migrations (Network #226).
- Add Inceptions to guest More menu (Network #231).
- Add Cloudflare Pages `_headers` + CSP Report-Only (Network #235).
- NET-383: Somni offline stub + openBootstrap (Starlight iOS #474)
- NET-388: Starlight iOS Goda offline stub + openBootstrap (Starlight iOS #476)
- NET-391: Starlight iOS: Coda offline stub + openBootstrap (Starlight iOS #477)
- NET-401: Starlight iOS: Mova offline stub + openBootstrap (Starlight iOS #479)
- NET-404: Starlight iOS: Ash offline stub + openBootstrap (Starlight iOS #480)
- NET-408: Starlight iOS Mint offline stub + openBootstrap (Starlight iOS #482)
- NET-415: Starlight iOS Arriva offline stub + openBootstrap (Starlight iOS #483)
- NET-414: Starlight iOS: Ember offline stub + openBootstrap (Starlight iOS #484)
- NET-422: Starlight iOS: Vera offline stub + openBootstrap (Starlight iOS #485)
- NET-485: Starlight iOS Inky offline stub + openBootstrap (Starlight iOS #500)
- NET-464: Starlight iOS: Lex offline stub + openBootstrap (Starlight iOS #501)
- NET-449: Starlight iOS: Seal offline stub + openBootstrap (Starlight iOS #502)
- NET-480: Park offline stub + openBootstrap (Starlight iOS #503)
- NET-479: Starlight iOS: Landa offline stub + openBootstrap (Starlight iOS #504)
- NET-460: Starlight iOS Sensa offline stub + openBootstrap (Starlight iOS #505)
- NET-476: Starlight iOS: Gratia offline stub + openBootstrap (Starlight iOS #506)
- NET-484: Starlight iOS: Mira offline stub + openBootstrap (Starlight iOS #507)
- NET-481: Starlight iOS Mora offline stub + openBootstrap (Starlight iOS #508)

Improved

- NET-303: Expand iOS native verification and signed archive gate (Starlight iOS #446)
- NET-304: Encrypt iOS local journal/transcript caches and preserve failed offline writes (Starlight iOS #447)
- NET-305: Gate cached iOS UI on MFA and suspend normal chat in Private Mode (Starlight iOS #448)
- NET-307: Resource-aware local inference and privacy-safe performance evidence (Starlight iOS #450)
- iOS: Lucy export, deletion and training-memory reset controls (Starlight iOS #452)
- NET-290: Server-controlled shared journal and Inception revisions (Network #184).
- NET-309: Add fail-closed environment and local release preflight (Network #185).
- NET-310: Gate shared backend release on entitlement and authorization checks (Network #186).
- NET-311: Coalesce Stripe checkout retries and reconcile duplicate subscriptions (Network #187).
- NET-312: Extend account data export and prevent cross-session pagination (Network #188).
- NET-313: Strengthen browser quality, metadata privacy and responsive controls (Network #189).
- NET-314: Add privacy-safe checkout and account operational diagnostics (Network #190).
- Lucy: private longitudinal practice evidence and outcome-aware interventions (Starlight #154)
- NET-297: Complete local web test gate and add browser smoke checks (Starlight #155).
- NET-298: Encrypt web caches and preserve offline journal writes across account changes (Starlight #156).
- Lucy: confirmed conversational settings and personal Loop times (Starlight #158)
- NET-300: Tighten Edge Function request boundaries and redact logs (Starlight #159)
- Lucy: connect curated scientific evidence to cloud coaching (Starlight #160)
- Lucy: release preflight, privacy hardening and staging validation (Starlight #162)
- NET-302: Add privacy-safe routine diagnostics and aggregate cloud-cost coverage (Starlight #163)
- Lucy: expand LucidBench and evaluate actual model responses (Starlight #164)
- Lucy: cloud model specialization training preparation (Starlight #165)
- Lucy: atomic Loop delivery, retry recovery and cheaper cards (Starlight #166)
- Lucy: private data export, deletion and memory reset API (Starlight #167)
- Lucy: per-Network+ subscriber inference cost monitoring (Starlight #169)
- Lucy: faster replies and reduced adaptive inference calls (Starlight #170)
- NET-291: Strengthen macOS local build and test gate (Starlight Mac #115)
- NET-293: Harden Mac account isolation and encrypted cache failure handling (Starlight Mac #116)
- NET-295: Mac release signing configuration and local evidence tooling (Starlight Mac #117)
- NET-292: Repair Android native verification script (Starlight Android #41)
- NET-294: Isolate Android account ViewModels and fail closed on cache errors (Starlight Android #42)
- NET-296: Android signed bundle gate and privacy-safe device evidence (Starlight Android #43)
- Downsample and cache public artifact covers in memory (Network iOS #23)
- Improve Dynamic Type and VoiceOver across core native views (Network iOS #24)
- Handle public Network Universal Links and Starlight handoff (Network iOS #25)
- NET-315: Add portable native regression and owner-controlled signing gate (Network iOS #26)
- NET-316: Fail closed on unconfirmed sign-out and isolate verified accounts (Network iOS #27)
- NET-317: Verify acquisition and refresh entitlement on external handoff (Network iOS #28)
- NET-318: Add bounded offline public catalog and reconnect recovery (Network iOS #29)
- NET-319: Add opt-in local diagnostics and authentication accessibility (Network iOS #30)
- Linkify URLs in artifact descriptions (Network #191).
- NET-252: Refine Network homepage and curate state prompts (Network #193).
- NET-252: Restore Supabase prompt loading and raise homepage title (Network #194).
- NET-252: Simplify homepage and rotate state box suggestions (Network #195).
- NET-252: Use a single sparkle for Starlight (Network #196).
- NET-252: Restore interactive discovery links and Inceptions branding (Network #197).
- NET-252: Show three rotating state box suggestions (Network #198).
- NET-257: Port updated Network homepage to iOS (Network iOS #31)
- NET-257: Submit state suggestions immediately on iOS (Network iOS #32)
- NET-252: Show state results immediately on suggestion tap (Network #199).
- NET-252: Sage-green suggestion hover (Network #200).
- NET-257: Native state box particle transition (Network iOS #34)
- NET-252: State box sage particle transition (Network #201).
- NET-257: Fixed-size native dictation island (Network iOS #35)
- NET-252: Fixed-size light-red dictation island (Network #202).
- NET-252: Make state particle transition visible (Network #203).
- NET-252: Pale-yellow discovery hover (Network #204).
- NET-257: Pale-yellow discovery interactions (Network iOS #36)
- NET-257: Sage-green suggestion press feedback (Network iOS #33)
- NET-252: Refine authentication and header interactions (Network #206).
- NET-252: Reliable state particle transition (Network #205).
- Clarify Starlight sign-up link (Starlight #171).
- NET-252: Add breathing room between state controls (Network #207).
- NET-252: Widen header search (Network #208).
- NET-252: Tighten guest navigation spacing (Network #209).
- NET-252: Segmented Network search with category selector (Network #210).
- NET-252: Simplify homepage navigation and move Mailbox into More (Network #211).
- NET-252: Expand homepage search across the header (Network #212).
- NET-252: Balance homepage search spacing (Network #213).
- NET-252: Add outlined icons to More menus (Network #214).
- NET-252: Restore centered header with flexible search (Network #215).
- NET-252: Refine More menu grid icon (Network #216).
- NET-252: Align desktop search with state box (Network #217).
- NET-252: Tighten homepage Settings and More spacing (Network #218).
- NET-252: Consolidate guest login and signup into Account menu (Network #219).
- NET-252: Refine dictation hover and header spacing (Network #220).
- NET-252: Align expanded mobile search with header (Network #221).
- NET-252: Refine optical header alignment (Network #222).
- NET-252: Align search and state submit icons (Network #223).
- Tighten artifacts SELECT RLS: drafts owner-only (Network #225).
- Restrict nexus_load client EXECUTE grants (NET-434) (Network #227).
- Document enabling Supabase leaked-password protection (Netbase) (Network #228).
- Journal FAB: safe-area, aria-label, empty-state CTA (Network #229).
- a11y: Feed/Auth ℕ → button + Auth label htmlFor/id (Network #230).
- Reuse StarlightPreview benefit bullets on Network+ (Network #232).
- Extract shared Cloudinary signed upload helper (Network #234).
- Guest Book: “Sign in to book” + return to checkout (Network #236).
- Design-token pass: Feed + Journal + Auth onto --net-* (Network #237).
- Shared route table (path → view + authz + title) (Network #238).
- Extract auth-session domain from useAppModel (first incremental split) (Network #239).
- Document staging Supabase project provision checklist (Network #240).
- Harden Cloudinary signer A-scoped publicId ownership (Starlight #172)
- NET-322: unify nouns to Daemons / Routines (Starlight #173).
- NET-320: add Explore to Starlight web (Starlight #174).
- NET-321: App Store fallback beside starlight://chat (Starlight #175).
- NET-331: collapse More vs footer duplication (Starlight #176).
- NET-332: System theme option (Starlight #177).
- Gate ArtifactDetail after fetch for non-discoverable rows (Network iOS #37)
- Expose Forgot password on AuthGate (Network iOS #39)
- Collapse Discover state filter to Misa family chips (NET-269) (Network iOS #40)
- Pin Package.resolved and make iOS CI deterministic (Network iOS #41)
- Wire verify-native-local.sh into iOS CI (Network iOS #42)
- docs: align README Scope with Feed and universal search (Network iOS #43)
- Split DiscoverView mega-file into focused modules (Network iOS #45)
- NET-327: hide dishonest iCloud Coming soon row (Starlight iOS #453)
- NET-325: mind-app / Loop inject must change replies (Starlight iOS #454)
- NET-326: local Routine reminder notifications (Starlight iOS #455)
- NET-336: Think Smarter empty state to Private models (Starlight iOS #456)
- NET-337: one-time History/Private/Journal sync explainer (Starlight iOS #457)
- NET-338: one-time More menu pin tutorial (Starlight iOS #458)
- NET-329: Expose Quick Daemon discoverability (Starlight Mac #118)
- NET-330: Keep destination when closing Journal/Settings (Starlight Mac #119)
- NET-339: Think Smarter empty state to Private models (Starlight Mac #120)
- NET-340: One-time History/Private/Journal sync explainer (Starlight Mac #121)
- Watch: persist pairing pending state and dual-path approval ACK (Starlight Watch #28)
- Bump actions/checkout from 4 to 7 (Starlight Watch #30)
- NET-323: Settings honesty for non-writing rows (Starlight Android #44)
- NET-324: Private Mode experimental framing (Starlight Android #45)
- NET-328: rename Inceptions to Daemons, Explore label (Starlight Android #46)
- NET-333: chat chrome avatar + Private Mode entry (Starlight Android #47)
- NET-334: Quick setup onboarding label (Starlight Android #48)
- NET-335: Explore empty/error polish (Starlight Android #49)
- NET-350: Separate legacy Artificial Insights from /nexus directory (Network #241).
- NET-351: Mount Network / Community / All filter on Nexus Wire tab (Network #242).
- NET-354: Honest Nexus claim entry — hide stub Claim CTA (Network #243).
- NET-254: Hide journal post-to-Network-feed controls (Network #244).
- NET-357: Nexus directory location/kind filters as selects (Network #245).
- NET-358: Show Verified mark on desktop Nexus Nodes table (Network #246).
- NET-362: Wire detail source link uses noopener noreferrer (Network #247).
- NET-255: Hide journal Make Public controls (Network #248).
- NET-363: Nexus Wire empty state sign-in / Add Wire CTA (Network #249).
- NET-364: loadNexus selects explicit nexus columns (Network #250).
- NET-365: short Nexus intro under the kicker (Network #251).
- NET-366: Comment Mailbox nodes ≠ Nexus directory nodes (Network #253).
- NET-352: Restore journal Artificial Insights send path (Network #252).
- NET-368: loadFragments column allowlist and error toast (Network #255).
- NET-370: Feed Wire defaults to Network origin (Network #256).
- NET-371: Nexus claim waitlist for unclaimed nodes (Network #257).
- NET-254: hide journal Publish/Withdraw UI (Starlight iOS #459)
- NET-355: honest Journal sync copy for Local/iCloud (Starlight iOS #462)
- NET-255: hide journal Make Public/Private UI (Starlight iOS #460)
- NET-356: honest Feed journal to daemon caption (Starlight iOS #463)
- NET-367: Sync WatchCompanion pairing durability (first-run setup) (Starlight iOS #464)
- NET-373: route local notification taps to composer / Private / Watch (Starlight iOS #465)
- NET-374: soft-fail Apple FM prompt check (no precondition) (Starlight iOS #466)
- NET-375: re-sign Network+ evening voice memo audio URLs (Starlight iOS #467)
- NET-376: word-boundary matching for Daemon soft triggers (Starlight iOS #468)
- NET-378: composer Send uses theme accent tokens (Starlight iOS #469)
- NET-379: Network+ gate hierarchy (short headline + distinct CTA) (Starlight iOS #470)
- NET-381: empty chat optical center + soft appear (Starlight iOS #471)
- NET-382: Private Mode busy uses thinking ceremony (Starlight iOS #472)
- NET-384: Daemons library empty ceremony (Starlight iOS #473)
- NET-385: Settings Identity/Memory empty invite (Starlight iOS #475)
- NET-359: Honest Watch Journal complication + mic usage copy (Starlight Watch #31)
- NET-360: Paired session must not invent 15-minute access-token TTL (Starlight Watch #32)
- NET-361: Honest Network Journal upload status copy (Starlight Watch #33)
- NET-396: Somni stub role clarity (post-v1) (Starlight iOS #478)
- NET-419: Starlight iOS: Coda stub sync after High coach/copy (Starlight iOS #486)
- NET-425: Starlight iOS: Mova stub role clarity (post-v1) (Starlight iOS #488)
- NET-428: Starlight iOS: Ash stub role clarity vs Coda (Starlight iOS #490)
- NET-434: Starlight iOS Mint stub role clarity (not a budget app) (Starlight iOS #492)
- NET-433: Arriva stub role clarity vs Goda and Mova (Starlight iOS #493)
- NET-440: Starlight iOS: Ember stub role clarity vs Sparks (Starlight iOS #495)
- Let VoiceOver read the full journal entry (Starlight iOS #497)
- NET-446: Somni composer bedtime placeholder (Starlight iOS #498)
- NET-457: Starlight iOS: Coda stub sync pass 2 (Starlight iOS #499)

Fixed

- Fix artifact deep-link homepage flash (Network #192).
- NET-252: Fix search results category dropdown chevron (Network #224).
- Fix Library ownership badges (Purchased vs In Library) (Network iOS #38)

Removed

- NET-301: Restrict PWA caches and remove private notification previews (Starlight #161).
- Add npm run lint to verify CI; delete unused App.css (Network #233).
- Remove dead Artifact.typeLabel ("General") (Network iOS #44)
- NET-353: Revision-aware fragment update and delete (Network #254).

Nov 26

## Starlight daemons and coach paths

New

- NET-377: Starlight seed Somni sleep daemon catalog (Starlight #178)
- NET-380: Somni open bootstrap + sleep coach path (Starlight #179)
- NET-386: Starlight seed Goda focus daemon catalog (Starlight #180)
- NET-387: Starlight Goda open bootstrap + focus coach path (Starlight #181)
- NET-389: Starlight: seed Coda emotional-clear daemon catalog (Starlight #184)
- NET-390: Starlight: Coda open bootstrap + emotional-clear coach path (Starlight #188)
- NET-399: Starlight: seed Mova movement daemon catalog (Starlight #189)
- NET-400: Starlight: Mova open bootstrap + body check-in coach path (Starlight #192)
- NET-402: Starlight: seed Ash hard-feelings daemon catalog (Starlight #193)
- NET-403: Starlight: Ash open bootstrap + hard-feelings coach path (Starlight #194)
- NET-407: Starlight seed Arriva presence daemon catalog (Starlight #196)
- NET-405: Starlight seed Mint money-decisions daemon catalog (Starlight #197)
- NET-410: Starlight: seed Ember creative-spark daemon catalog (Starlight #198)
- NET-406: Starlight Mint open bootstrap + spend/save/wait coach path (Starlight #199)
- NET-413: Starlight Arriva open bootstrap + arrive-here coach path (Starlight #203)
- NET-412: Starlight: Ember open bootstrap + creative-spark coach path (Starlight #205)
- NET-420: Starlight: seed Vera social-rehearsal daemon catalog (Starlight #206)
- NET-421: Starlight: Vera open bootstrap + social-rehearsal coach path (Starlight #207)
- NET-478: Park open bootstrap + worry-park coach path (Starlight #248)
- NET-466: Starlight Inky open bootstrap + reply/archive/snooze coach path (Starlight #241)
- NET-458: Starlight Sensa open bootstrap + sensory-reset coach path (Starlight #251)
- NET-475: Starlight: Landa open bootstrap + travel-land coach path (Starlight #250)
- NET-448: Starlight: Seal open bootstrap + decision-close coach path (Starlight #247)
- NET-462: Starlight: Lex open bootstrap + study-sprint coach path (Starlight #245)
- NET-438: Starlight: Ember sticky seed + short-answer detection (Starlight #221)
- NET-445: Starlight seed Inky inbox-triage daemon catalog (Starlight #230)
- NET-459: Starlight: seed Lex study-sprint daemon catalog (Starlight #232)
- NET-470: Starlight: seed Landa travel-land daemon catalog (Starlight #236)
- NET-473: seed Park night-worry daemon catalog (Starlight #237)
- NET-469: Starlight: seed Gratia gratitude-close daemon catalog (Starlight #238)
- NET-482: Starlight: seed Mira friend-reconnect daemon catalog (Starlight #244)
- NET-447: Starlight: seed Seal decision-close daemon catalog (Starlight #246)
- NET-454: Starlight seed Sensa sensory-reset daemon catalog (Starlight #249)
- NET-474: Starlight: Gratia open bootstrap + gratitude-close coach path (Starlight #253)
- NET-472: Starlight seed Mora meal-pause daemon catalog (Starlight #254)
- NET-477: Starlight Mora open bootstrap + meal-pause coach path (Starlight #256)
- NET-483: Starlight: Mira open bootstrap + friend-reconnect coach path (Starlight #257)
- NET-461: Starlight: seed Hold boundary-hold daemon catalog (Starlight #258)
- NET-463: Starlight: Hold open bootstrap + boundary-hold coach path (Starlight #259)
- NET-453: Starlight seed Goda form-bridge Player titles (Starlight #260)
- Starlight: seed Lona loneliness companion catalog (Starlight #288)
- Starlight: Lona open bootstrap + loneliness coach path (Starlight #294)
- NET-465: Starlight iOS: Hold offline stub + openBootstrap (Starlight iOS #509)
- Starlight iOS: Lona offline stub + openBootstrap (Starlight iOS #525)
- Add Private Mode isolation regression tests (Starlight iOS #528)
- Add Watch pairing and durable delivery regression coverage (Starlight Watch #34)
- Add Android chat wire contract unit tests (Starlight Android #50)

Improved

- Explain short search queries on iOS (Network iOS #46)
- Network iOS: local AI Chat and Private Mode (Network iOS #47)
- Explain when a Network search needs a longer term (Network #258).
- Give active Network+ members a direct path into Starlight (Network #259).
- Offer the artifact catalog when a state has no matches (Network #260).
- Make state-box recommendations keyboard accessible and show their duration (Network #261).
- Improve typing and submission in the mobile state box (Network #262).
- Keep negation inside its clause when matching states (Network #263).
- NET-392: Somni calm opener + honesty placement (Starlight #182)
- NET-395: Starlight Goda explicit journal note save (Starlight #185)
- NET-393: Somni sticky session + short-answer detection (Starlight #187)
- NET-394: Somni morning subjective rest check (Starlight #190)
- NET-397: Starlight Goda timed block end cues (Starlight #191)
- NET-409: Somni decline / not-tonight edge path (Starlight #195)
- NET-411: Somni insomnia-spiral safety copy (Starlight #200)
- NET-416: Starlight: Coda explicit Journal note save (Starlight #201)
- NET-417: Starlight: Coda opener UX + Somni handoff copy (Starlight #204)
- NET-418: Starlight: Coda session detect + therapy-refusal honesty (Starlight #208)
- NET-423: Starlight: Mova sticky move + soft close (Starlight #209)
- NET-424: Starlight: Mova sit-break Loop + body-honest triggers (Starlight #211)
- NET-426: Starlight: Ash sticky sit session + quiet/short answers (Starlight #213)
- NET-430: Starlight Mint sticky spend/save/wait + short answers (Starlight #215)
- NET-427: Starlight: Ash slow reply pacing (Starlight #216)
- NET-429: Arriva sticky session + short-answer detection (Starlight #217)
- NET-489: Park sticky session + short-answer detection (Starlight #263)
- NET-493: Starlight Inky sticky reply/archive/snooze + short answers (Starlight #265)
- NET-492: Starlight Sensa sticky sense + short-answer detection (Starlight #266)
- NET-498: Starlight: Landa sticky session + short-answer detection (Starlight #267)
- NET-500: Starlight: Seal sticky name/options/pick/seal + short answers (Starlight #270)
- NET-431: Arriva Goda soft handoff after arrive (Starlight #219)
- NET-432: Starlight Mint explicit journal decision note save (Starlight #220)
- NET-435: Starlight: Vera sticky rehearsal + short-answer detection (Starlight #223)
- NET-436: Starlight: Vera explicit script journal save (Starlight #224)
- NET-437: Starlight: Vera Ash/Coda soft handoff cues (Starlight #225)
- NET-439: Starlight: Ember explicit journal draft save (Starlight #226)
- Show when a quick journal entry is waiting to sync (Starlight #227).
- NET-441: Somni stamp meta.session on replies (Starlight #228)
- NET-442: Somni goodnight / session-complete path (Starlight #229)
- NET-450: Starlight: Coda deterministic day-closed reply (Starlight #231)
- NET-443: Somni soft form-bridge coach copy (Starlight #233)
- NET-452: Starlight: Coda clear/park menu + forgive/confront detect (Starlight #234)
- NET-467: Starlight: Mova numbered open + you-pick + soft walk (Starlight #235)
- NET-444: Somni catalog copy refresh (calm + role) (Starlight #239)
- NET-455: Starlight: Coda catalog honesty refresh migration (Starlight #240)
- NET-468: Starlight: Mova close detection + guilt-free later invite (Starlight #243)
- NET-451: Starlight Goda end-cue once + continue extends (Starlight #252)
- NET-471: Starlight: Mova meta-stamped sticky session (Starlight #255)
- NET-505: Starlight: Gratia sticky thanks session + short-answer detection (Starlight #273)
- NET-506: Starlight: Mira sticky reconnect session + short answers (Starlight #274)
- NET-495: Starlight Sensa soft handoffs to Mova/Ash/Arriva (Starlight #276)
- NET-490: Park explicit journal note save (Starlight #278)
- NET-508: Starlight: Gratia soft-close Coda/Somni handoff + honesty (Starlight #279)
- NET-502: Starlight: Landa Arriva/Somni soft handoffs after land (Starlight #280)
- NET-507: Starlight: Mira Vera/Ash soft handoff cues (Starlight #281)
- NET-496: Starlight Inky explicit journal triage note save (Starlight #282)
- NET-491: Park opener polish + Somni handoff copy (Starlight #283)
- NET-501: Starlight: Seal explicit journal sealed-line save (Starlight #284)
- Mora: sticky meal session + soft close (Starlight #285)
- NET-510: Starlight: Gratia explicit Journal note save (Starlight #287)
- Hold BH-H1: sticky session + short-answer detection (Starlight #289)
- NET-499: Starlight Inky Vera soft handoff cues (Starlight #290)
- Mora: mealtime Loop + honest triggers (Starlight #291)
- NET-503: Starlight: Seal Mint/Vera soft handoff cues (Starlight #293)
- Hold BH-H2: explicit held-line journal save (Starlight #295)
- Hold BH-H3: Vera/Ash/Coda soft handoff cues (Starlight #297)
- Starlight: Lona sticky session + meta.session stamp (Starlight #298)
- Starlight: Lona soft Mira reach-out handoff (Starlight #299)
- Starlight: Lona soft Ash heavy-feelings handoff (Starlight #300)
- Starlight: Lona soft exit / session complete path (Starlight #301)
- NET-456: Starlight iOS Goda note: composer affordance (Starlight iOS #510)
- NET-497: Starlight iOS Sensa stub role clarity vs Mova/Ash/Arriva (Starlight iOS #511)
- NET-488: Starlight iOS: Lex stub role clarity vs Goda and Ember (Starlight iOS #513)
- NET-504: Starlight iOS: Landa stub role clarity vs Arriva and Somni (Starlight iOS #515)
- NET-509: Starlight iOS: Mira stub role clarity vs Vera/Ash (Starlight iOS #517)
- NET-494: Park stub sync after High coach copy (Starlight iOS #519)
- NET-511: Starlight iOS: Gratia stub sync for High coach/copy (Starlight iOS #521)
- Mora: iOS stub role clarity vs Mova and Mint (Starlight iOS #523)
- Starlight iOS: Lona composer loneliness placeholder (Starlight iOS #526)
- Refactor standard daemon open handler registry (Starlight #302)
- Validate Supabase migration filenames and version collisions (Starlight #303)
- Replace abstract daily email stories with grounded observations (Starlight #304)
- Improve state matching evidence and relevance ranking (Network #264).
- Protect clipboard contents on failed dictation writes (NetWhisper #43)
- Fail closed on malformed Network+ daemon entitlement responses (Starlight #305)

Fixed

- Restore NetAI Foundation inference and stacked feature parity on main (Network iOS #55)

Nov 28

## Daily email prompt

Improved

- Daily email: read the prompt from a single daily_email row (Starlight #306)

Nov 30

## Voice memos, check-ins, and Network iOS

Improved

- Local ↔ Network Cloud chat migration + Where your data lives sheet (Starlight iOS #530)
- Default daemon cloud chat to Grok (Starlight #308)
- Log the model error status in starlight-checkin (Starlight #310)
- Align Inceptions Browse with Starlight daemon catalog (Network #265).
- Show real check-in text in push notification bodies (Starlight #309)
- NET-532: Inception Daemon Store (iOS) (Starlight iOS #535)
- Show real check-in text in iOS local notification bodies (Starlight iOS #536)
- Network iOS polish: feed taxonomy, search/state box, Local + Settings (Network iOS #57)
- Deliver evening voice memo as text (Zoe on iOS; no record nudge) (Starlight #311)
- Settings hub: Account, Private Models, About (Network iOS #58)
- Deliver evening memos with on-device Zoe (no record nudge) (Starlight iOS #537)
- Keep Feed items visible during pull-to-refresh (Network iOS #61)
- Local chat: Starlight composer model chip, media, Private-only dark, search chrome (Network iOS #67)
- Polish Local Private Mode composer to Starlight daemon chat (Network iOS #68)
- Overlay Local Private Mode and search on chat (Network iOS #69)
- Overlay Local title and Private Mode back chevron on chat (Network iOS #70)
- Port Starlight Thinking, scroll FAB, and Private Models catalog (Network iOS #72)
- Keep Account and About nav titles inline with back chevron (Network iOS #76)
- Apply Untitled LocalChatView as Local chat authority (Network iOS #77)
- Soften Settings About and Private Models copy (Network iOS #78)
- Soften Network tab bar icon weight (Network iOS #80)
- Tab bar: home → local → earth → library → profile thumb (Network iOS #82)
- Settings hub rows flush with large title (Network iOS #83)
- Make main daemon composer a distinct white island (Starlight iOS #538)
- Settings hub icons flush with large title (Network iOS #84)
- Voice memo copy is a takeaway, not a question (Starlight #312)
- Voice memo play on tap, no transcript (Starlight iOS #539)

Fixed

- Fix ComposerView SwiftUI type-checker timeout (Starlight iOS #529)
- Fix Memory reflection: independent cron + keep first-added dates (Starlight #307)
- Fix Memory Settings timestamps, refresh, and Personalization copy (Starlight iOS #532)
- Fix Thinking three-dot animation to sequential cascade loop (Starlight iOS #533)
- Restore Interactive Artifacts play + Browse type distinction (Network #266).
- Restore Discover tiles: Artifacts | Inceptions | Starlight (Network iOS #59)
- Fix false Saved public catalog reconnect banner (Network iOS #60)
- Local Private Mode UX parity and model download fix (Network iOS #62)
- Fix LocalChatView textSelectability build errors (Network iOS #63)
- Land working Grok LocalChatView fix (scrollToLatest) (Network iOS #65)
- Fix Local tab bar icon (replace broken PrivateModeIcon) (Network iOS #66)
- Fix Private Models download progress row + Dolphin Metal GPU fallback (Network iOS #73)
- Fix Discover title stack jump on state focus (Network iOS #81)
- Fix Mac chat shell: composer, floating chrome, and sidebar on open (Starlight Mac #123)
- Fix EveningMemoSpeech AVAudioSession off main thread (Starlight iOS #540)

Removed

- Retarget Bonsai to 2B for iPhone 15 Pro Max; remove Kokoro from Settings (Starlight iOS #531)
- NET-464: Fix Inception daemon open crash and drop Breathwork from Daemons (Starlight iOS #534)
- Remove Associated Domains so personal-team signing works (Network iOS #56)
- Remove LocalChatView textSelection (Starlight Private Mode) (Network iOS #64)
- Remove crowded Discover home trio tiles (Network iOS #71)
- Tab bar icons only — remove titles (Network iOS #74)
- Local chat: strip LFM3 think tags, raise tokens, fix scroll, instant model delete (Network iOS #75)
- About: Network name, 0.1 version, drop same-account line (Network iOS #79)
- Remove Keyboard shortcuts section from Settings (Starlight Mac #122)
