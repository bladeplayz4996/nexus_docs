# NEXUS 8.2 — implemented features

This is a cumulative upgrade of the original MongoDB project, preserving unrelated commands and existing settings. The dashboard registry, API validation and runtime share configuration. The following describes actual delivered scope, not blanket acceptance of the full original specification.

| Domain | Delivered behavior |
|---|---|
| Moderation | Ban/softban/unban/tempban, kick, timeout, warns/history, case IDs, notes, appeals/reports, nickname and filtered purge, warning escalation, punishment notifications, slowmode, channel lock, owner emergency lockdown, bounded case evidence (Discord attachments, 1 MB each, private authorized API retrieval). |
| Protection | Account age/avatar gates, honeypot, audit anti-nuke, join waves, spam/flood/duplicate/caps/emoji/mention/invite/domain checks, administrator-defined RE2 rules with channel/role exclusions and actions, configured emergency lockdown on join threshold. |
| Welcome | Join/leave/DM/boost/ban messages and embeds, avatar-aware welcome PNG templates, title/subtitle/font/color/layout, bot/human/delayed roles, optional math verification. |
| Roles | Persistent/temporary and reaction roles, multi-role button/select panels, prerequisites, blacklists, exclusive selection and limits, multiple XP rewards and safe-role validation. |
| Leveling | Text/voice XP, bonuses, exclusions/ranges/cooldowns, admin adjustments, UTC weekly/monthly scores, original rank card, role tiers, stack/non-stack and prestige. |
| Economy | Nexus wallet/bank, atomic transfers, daily/weekly/monthly/work, chat and voice rewards, streaks, category-based shops, purchase/refund history and safely attributed role delivery. Companions with Pet Coins, food, play, rooms, sitters, training and unified loot boxes. Archived fishing and hunting records are retained but no longer playable. Legacy auctions can only settle outstanding escrow. |
| Social | Curated jokes/riddles/facts/friendly actions, reputation, birthdays, opt-in social permissions and mutual virtual bonds. |
| Games | Original tic-tac-toe, Connect Four, RPS and puzzles; hangman, scramble, number/math/trivia, higher/lower, memory, typing speed and daily puzzle; 2048, turn-based Snake, solo Battleship and timed reaction challenge. Persistent records and scores, timeouts and limits. Trivia has 40 curated questions, shuffled A–D buttons, explanations and replay. Word Guess, RPS and Truth or Dare have interactive rounds; arcade and puzzle updates use status-rich embeds and revision-safe score transactions. |
| Tickets | Original basic ticket workflow plus configurable multiple ticket panels/categories, buttons/select, custom question modal, staff roles, limits, claim/priority/participants, latest 100-message transcript, close/reopen, customer rating, inactivity closure and queue. |
| Automation | Join/leave/boost actions, custom responders and templates, exact/contains/prefix/suffix/wildcard/safe RE2 triggers, channel/role filters, cooldowns, scheduled and recurring UTC delivery. |
| Community | Giveaways with entry requirements and rerolls, polls/forms/suggestions, starboard, statistics, temporary voice room controls, counting, AFK, bookmarks, reminders, Discord information and avatar/banner, timestamps and unit conversion. |
| External utilities | Optional live public dictionary, weather, Steam, GitHub and translation calls; local timezone utility. Provider errors return honest failures rather than invented data. |
| Logs | Cases/audits, event filters and per-event log destinations, metadata retention and searchable dashboard records; configurable evidence retention. |
| Dashboard | OAuth2, authorized guild selection, live searchable channel/role/emoji resources, role colors/types, multi-select, refresh and missing-resource indicators, theme, embed/message preview, versioned save/reset, central template/image library and real data tables. |
| Commands | 100 top-level slash commands, 2 context menus, help autocomplete, nested command restriction/cooldown configuration, opt-in text commands including supported pet actions. |
| Presence | Owner-only persistent rotating activity/status, original SVG and PNG avatar/banner/emblem/card assets. Portal-only profile configuration documented. |
| Deployment | Root npm build/start, production UI/REST/gateway/worker integrated, MongoDB replica set, dependency lock, health/readiness and hosting examples. |


## v4.0 upgrades

| Module | Implemented changes |
|---|---|
| Dashboard | Independent named collection records with edit, duplicate, delete and enable controls for applicable collections; searchable color-coded live role/channel/category/emoji selectors with selection chips, explicit resource refresh, icons and contrast updates; no individual settings import/export buttons. |
| Templates and images | Guild-scoped named messages, embeds, link buttons and reusable image attachments; live embed previews, selection by name, linked updates and deleted-template fallback; upload/rename/delete/reuse optimized PNG/JPEG/WebP files, max 30 per guild. |
| Welcome | One navigation module with channel/DM/image/autorole tabs; independent leave/ban delivery and optional images; image geometry, avatar style, text size, alignment, overlay and shadow; ban DM attempted before supported bot ban commands. |
| Message builder | Immediate or persistent scheduled bot/owned webhook sends; username/avatar overrides, timezone-aware daily/weekly/monthly recurrence, history, pause/resume/cancel, edit and duplicate. |
| Actions | Independent event rules, channel/text/role conditions; ordered sends, DMs, role changes, timeouts and persisted delays; immutable job snapshots, safe role checks, event deduplication and audit. |
| Tickets | Independent panel category/staff/limits, question fields, button/select interface, open/close messages, naming, inactivity, transcript DM/private log, claim/unclaim/transfer/rename/lock/unlock/reopen and existing prior functions. |
| Giveaways | Independent scheduled campaigns, eligibility checks (roles, account/server age, retained messages, level), weighted entries, custom templates, multiple winners, pause/resume/end/cancel/reroll, history and winner DM. |
| Leveling | Dedicated subsections; custom rank PNG, shared image library, role and channel multipliers, mute/deaf/AFK voice exclusion, qualifying same-level reward roles, existing period leaderboards. |
| Analytics | Real retained message, join, leave, moderation and sampled voice-minutes data; active members, member/channel breakdowns, hourly/daily series and custom range filters. No synthetic statistics. |
| Counters | Independent voice-counter channels; optional creation and category, member/human/bot/online/role/boost/channel/role counts, name token, bounded refresh interval and status. |
| Role panels | Multi-role options, custom labels/descriptions/styles/emoji, button/menu/reaction interfaces, exclusive or multi selection, temporary entitlement expiry, republish edits in place. Only safe unprivileged self-assign roles. |
| Moderation | Moderator roles/immunity/channel restrictions, image-only policy, point presets, atomic warning threshold reservation and warning expiry/forgiveness/editing, case records, configured notification behavior. |
| Protection | Independent honeypot panels using published revision, immunity, alert/warn/timeout/kick/ban, optional deletion and case/log channel. |
| Logs | Event-specific independent bot/webhook rules, message templates, exemptions and delivery status. |
| Subscriptions | Independent YouTube, Twitch, Reddit and owner-allowlisted RSS records, channel, title filter, message/template, role, polling interval, durable cursor and provider status. |
| Responses | Common slash replies use themed rich embeds; curated dad jokes, puns, truths, dares, quotes and never-have-I-ever additions. Existing specialized game/component interfaces remain. |

## Boundaries of this implementation

This is a substantial additive upgrade, not a claim of literal fulfillment of every requirement in the 22-section brief. The existing working features remain in source; live Discord behavior requires an actual test guild. Templates support link buttons, not arbitrary user-defined interactive button actions. Card positions are editable through numeric controls and previews, not a freeform drag canvas or uploaded fonts. The image library is shared; separately named full card-layout presets are not implemented. Ticket departments are independent panels, not several distinct departments inside one selector; transcript export covers the latest 100 messages. Giveaway eligibility is checked at entry, not fully revalidated at drawing time; prize claim deadlines are not implemented. Some logs are grouped event types, not every possible audit-log subtype. Feed polling captures the latest eligible item and does not backfill all missed posts; YouTube feed does not explicitly distinguish Shorts/livestreams. Online/human/bot/role counters report unavailable when cache/intent prerequisites are missing. Voice activity is sampled, not an exact historical duration. Discord operations cannot be atomic with MongoDB: unknown/executing results require administrative review instead of blind retries. Some specialized replies retain original content/components. Provider integrations, authenticated end-to-end dashboard interaction and Discord API permission effects were not live-tested with credentials. 

## Prior release operational boundaries (still applicable where unchanged)
- Live Discord gateway, OAuth, resource retrieval and permission-sensitive event delivery need a configured test application and guild. Third-party services and platform hosting are not verified live here.
- Lockdown changes the selected channels' @everyone SendMessages overwrite; it preserves prior values and does not override all custom role permission rules. Guard windows are process-local; no full automatic nuke recovery or external malware reputation feed.
- Evidence is bounded and expires per policy; moderation appeals are not an automatic reversible punishment workflow. Full dashboard punishment execution, moderator analytics and comprehensive incident recovery are not included.
- Welcome cards use supplied templates rather than arbitrary uploads/overlays; math verification is not a CAPTCHA service.
- Voice XP is minute-sampled; global/seasonal rankings, arbitrary custom rank-background uploads and advanced progression analytics are outside the delivered scope.
- Economy has no real currency, cash-out, investment market, automatic paid role fulfillment, simultaneous multi-item swaps or complex quest/achievement trees.
- Social does not include a comprehensive licensed GIF library or full friend graph. Games have bounded modes; no real-time multiplayer Battleship, quiz battles or multiplayer word games. Timed reaction includes network delay.
- Ticket forms have one custom question; there is no elaborate multi-question form designer, assignment transfer SLA, full analytics or complete blacklist workflow. Closed channels remain available to staff according to their Discord permissions. Ambiguous failed permission operations are marked needs_review.
- Regex is RE2 only (no backreferences/lookaround); scheduled recurrence is UTC, not locale/DST aware. No arbitrary scripts, complex action graph or complete reaction-triggered automation.
- Logs retain metadata rather than a complete message-content archive. Poll/survey and events lack full lifecycle analytics. Slash aliases are fixed, not dynamically registered; prefix adapter is limited.
- Single-active-instance runtime, no claim of full sharding, sustained load, penetration or exhaustive browser accessibility tests. MongoDB replica set required for atomic operations. See TESTING_REPORT.md.

## v4.1 response presentation
Rich system responses are applied across the directly audited bot send/edit paths and common command helper. Saved custom templates remain unchanged. Compact rank card and old layout are selectable, with a shared actual PNG preview. The latest rank command sends only the PNG attachment. All-time, weekly and monthly XP leaderboards render a dark top-ten image inside one minimal embed. Period rankings use lifetime level and period XP separately; missing avatars use initials. See RICH_RESPONSE_AUDIT.md.

## Moderation, heat, protection and invite tracking (latest update)

### Moderation and warnings
The Moderation workspace combines related settings and histories using tabs rather than separate navigation items. Add multiple named warning types, each with its own point value, reason, active switch and expiration (0 inherits the global expiry setting). Staff may give a warning from the dashboard or use /warn with a member, a reason or preset, and an optional custom point value. Existing cases remain intact. Configure independent point thresholds and actions (including notification, timeout, kick, ban, role addition/removal) and inspect recorded action results. Expired or forgiven cases do not contribute to active points. Enable Warning Points to execute automatic threshold actions.

### Heat System
Enable Protection & Verification → Heat System and the relevant existing content/adaptive/custom filters. Each detected violation has a configurable heat percentage; a weight of 0 excludes that factor. For example, with a threshold of 100, a blocked-word hit adding 45 and a duplicate-message hit adding 60 before cooling can create one warning and retain 5 heat. Between messages, heat cools by the configured percentage points per minute. Configure how many warning points a crossing creates, message deletion below threshold, role/channel exemptions and optional logs. Heat replaces the immediate actions of these filters while enabled; raid and other unrelated protections are independent. One violating message creates at most one warning, with bounded carry-over. A message is deduplicated and the heat record and warning case commit together in MongoDB. This requires a replica set (including Atlas). Inactive heat records and incident deduplication records have 30-day retention. No raw message content is stored in persistent heat records.

### Raid defense and verification
Configure join-wave limits, hold time, action duration, trusted roles and optional quarantine role. Verification supports minimum account age, a simple arithmetic challenge, durable retry limits and a pending role removed after successful verification. For access gating, set the Discord channel permission overwrites yourself; the bot cannot infer the desired security policy. These are not a guarantee against sophisticated raids or an external CAPTCHA service.

### Invite Tracker
Enable the tracker and allow it to take an initial invite snapshot. The module compares invite-use counters on joins and attributes only an unambiguous observed single increment. Tracks inviter, code/source, join time, departure time, bot/new-account/rejoin indicators, valid active counts and optional security logs. /invites shows public aggregate counts; dashboard history is guild-authorized and paginated. Invite codes can be labeled by staff, e.g. a distinct campaign code shared on WhatsApp or email. The labels are not detected platform referrers. Discord does not expose private referral platforms, reliable alternate-account identity, or voluntary leave reasons. Ambiguous/missing counter data is marked unknown, and available matching kick/ban audit events are distinguished from unknown departures. Historical joins before enablement, missed events during downtime and unavailable invite permissions limit attribution. Departed records are retained for the configured duration; active records remain until a departure is observed. “Valid active” is an observed estimate, not proof of current membership or genuine identity.

### Required access
For member and invite tracking enable Server Members Intent in the Discord Developer Portal and MEMBERS_INTENT=true. Content detection needs Message Content Intent and MESSAGE_CONTENT_INTENT=true. Invite snapshots require Manage Server; invite event visibility requires appropriate channel access and Manage Channels; kick/ban audit evidence requires View Audit Log. Quarantine/verification require Manage Roles and manageable roles. Punishments additionally require their Discord permissions and hierarchy. New modules default to disabled.

## v5.0.0 website & Discord profile
- Approved NEXUS emblem and artwork; compact collapsible navigation; visible version and operator-configured public legal/support links.
- Server directory sorts manageable installed servers first and then installable servers, followed by restricted servers. Dashboard administration uses current owner/Administrator permissions, manager access and explicit owner-managed staff grants; installation can also be granted by Manage Server. If the gateway is unavailable, installation state is not asserted. Discord validates install permissions when using the invite.
- Server custom profile supports independent keep/custom/reset for nickname, guild avatar, guild banner and About Me. Select and upload static images through the existing private guild image library; avatar is cropped to 512×512, banner 960×340. Changes are saved to MongoDB using existing config revisions and operation queue, and applied via Discord's official current-guild-member edit endpoint. The status reflects the worker result, not just the saved draft. Live preview reloads the actual avatar, banner and nickname; draft bio display does not claim to read a live bio.
- Existing nickname-only profiles are mapped to the custom nickname action. New profiles default to keeping all current fields. New fields never silently remove a previously configured avatar/banner.
- Nitro cosmetics such as purchased decorations, profile effects and profile theme colors are not available through the official bot edit endpoint. No Nitro subscription is needed for supported bot fields. Name styling is an optional experimental bot REST feature (see below); no self-bot calls.
- Variable suggestions appear on message content, embed titles/descriptions/fields/author/footer/URL/button text, selected templated names and card titles, and rotating presence. Variables come from the actual runtime catalog; event context determines whether a value is populated.

Official profile API reference: [Discord Modify Current Member](https://discord.com/developers/docs/resources/guild#modify-current-member) and [discord.js GuildMemberEditMeOptions](https://discord.js.org/docs/packages/discord.js/14.26.2/GuildMemberEditMeOptions%3AInterface). Discord personal-account Nitro cosmetics are described in [Discord Custom Profiles](https://support.discord.com/hc/en-us/articles/4403147417623-Custom-Profiles); these are not exposed by the bot profile endpoint.

## v5.1.0 message logging & Tic-Tac-Toe
- Message create/delete logs show actual text when opted in; message edit logs show separate Before edit and After edit sections, including attachment counts and a message link when available. Private-channel checks apply to bot/webhook and custom/legacy routes; uncached content is explicitly unavailable.
- /tictactoe now posts a public, opponent-only Accept/Decline challenge. An accepted match uses a persistent, turn-aware board; declined/expired challenges never start the game.


## v5.2.0 Dashboard Access and logging
- Native owner/Administrator access, standard manager access requiring all three Discord management permissions, and independent role-based grants/denials stored in MongoDB.
- Live staff role picker, module-by-module allow/deny/inherit controls, owner-only backups, audit/history, access policy, critical security and recovery, audit records and server-side permission enforcement.
- Event logs include contextual state changes rather than relying on IDs, with explicitly opted-in private bulk-delete samples and existing per-route exemptions.

## v6.0 dashboard and community features

- Grouped settings, accessible switch controls, professional configuration deployment states, member-message tabs and unified image management.
- Card placement, boost cards and server-tag cards, advanced text-block layout, native separators and side/bottom link buttons.
- Server tag eligibility from real Discord identity with persisted role entitlements, safe role validation and member-triggered refresh.
- Server-local command triggers with role/channel checks, persisted cooldowns and reusable messages.
- Categorized help directory, user-filtered purge, bot/human filtered purge, actor-aware footer, custom event and legacy log templates.

## 8.0 gameplay and logging

See [GAMEPLAY.md](GAMEPLAY.md) for exact code-managed mechanics, reward defaults, shop behavior, logging delivery and migration information.

### Reference-based logging refinements

Fine-grained server property, webhook and integration events, detailed channel snapshots and member cards, actor footer avatars, chronological old/new values, optional asset thumbnails, private message evidence overflow attachments, and shared previews/test delivery. The shared configurable-record listing is no longer restricted to the latest 100 records.

## 8.1 display name styling

Custom Profile supports optional fonts, six name effects and one/two colors with approximate preview. This uses community-documented name-style fields on the bot’s own guild-member endpoint. They are not part of the guaranteed public Discord bot API; a rejected or unconfirmed result is surfaced as deployment failure. No Nitro subscription or NEXUS paywall is used.

### 8.2 name-style catalog

All twelve current font choices and eight effects, original interactive preview tiles, and one/two custom colors depending on the effect. Discord support remains experimental; no live bot credentials were used.
