# NEXUS — Complete Release History

**Current public release: 8.2**

From its original multipurpose bot foundation to a deeply customizable community management platform, NEXUS has grown through a series of major releases and focused improvements. This consolidated history uses a consistent major.minor public version scheme. Related historical patches are grouped into meaningful milestones; it describes delivered changes, not a roadmap.

---

## 8.2 — Complete Name Style Catalog

- Expanded experimental name styles to twelve current fonts and eight effects, with Prism and Gummy, and original responsive preview tiles. Guild requests retain the community-documented two-color maximum. No premium gating.

## 8.1 — Display Name Styling

- Added free, optional server-specific bot display name fonts, effects, colors and live draft preview. Experimental API fields are sent through the existing bot-authenticated guild profile route; success requires a matching response or readback. Keep leaves existing styles untouched; Reset requests removal.
- Profile decorations, nameplates and full profile effects are separate features and remain unsupported. Existing avatar, banner, bio and nickname behavior is preserved.

## 8.0 — Command, Community & Companion Upgrade

- Reorganized dashboard navigation into messaging, commands, support, engagement, roles, moderation, feeds, economy, utilities and administration. Added member search from live Discord resources, category filtering and save status in the command manager.
- Added grouped command paths for moderation, roles, notes, reasons, ignore rules, announcements, stats, AFK, birthdays, factions, giveaways, reminders, temporary voice, tickets, media searches, text, image/animal collections, emoji/sticker management, tags and triggers.
- Refreshed help with category select, compact system embeds without repeated timestamps/footer, contextual reward and command cooldown descriptions, and interactive colour challenges.
- Retired fishing and hunting commands, active gameplay services and fishing rewards. Preserved historical database records and old economy balances.
- Redesigned pets: adoption, ownership, feeding, play, walk, rooms, daily care, training, sitters, Pet Coins, food inventory and loot boxes. Added durable replay receipts.
- Added fictional vault/crime/beg/dig activities, reward streak view and administrator-enabled Nexus Coin games. Wallet accounting and transactions remain on MongoDB replica-set transaction boundaries. No real-money purchases, prizes or redemption.
- Expanded animal species, optional social GIFs, image categories, media search, categorized memes, original fan-inspired cards, text transforms and xkcd. External content uses timeout, cached responses, filtering and local fallback where practical.
- Preserved Anti-Nuke, Anti-Raid, Heat, owner-only security, logging, template variables, mention fix and existing Discord profile customization. Anti-Nuke now supports a detection window and additional trusted roles/users. Private moderator notes no longer broadcast their reasons through ordinary moderation notifications.
- Registration retains useful legacy command capabilities via grouped invocations while respecting Discord's 100 root limit. Older command restrictions are checked where moved; see COMMANDS.md.
- Fixed an invalid shop-specific filter on the slash command management page. Added migration marker without deleting old data.


## 7.0 — Gameplay, Economy & Dashboard Overhaul

- Replaced the old fishing mechanic with a timed, persisted fishing experience, fourteen species, six rarity tiers, separate Fish Coins, sale confirmations and three ten-level equipment upgrade paths.
- Expanded pets with original local portraits, varieties, active companion selection, compatible food, hunger and energy, interactive hunting and four loot-box tiers.
- Added Nexus Coin rewards for eligible chat and voice activity, daily and activity streaks, with independently configurable caps and exclusions.
- Added shop categories, stock and availability controls, purchase limits, inventory, consumables, permanent perks, role delivery reservations and original-price refunds.
- Removed the active adventure, crafting, recipe, profession, and standalone hunt systems. Preserved historical records. Outstanding auction escrow remains recoverable without creating new auctions.
- Replaced the redundant /nexus command group with standalone groups and migrated existing restriction paths.
- Expanded logging with economy events, global channel/delivery selection, per-event overrides and test delivery.
- Refined original NEXUS audit cards using supplied screenshots as functional references: compact metadata, saved names/IDs and channel snapshot information, full before/after details, status colors, target thumbnails and verified moderator attribution.
- Added individually routable server description/features/vanity/banner/icon changes, webhook create/update/delete/avatar, integration/application and member username events; existing broad routes remain compatible.
- Removed the silent 100-record collection ceiling, explicit 100-shop/trigger record ceilings and 50-log-source cap; archived exhausted shop purchase lots so lifetime purchase count no longer blocks buying.
- Retained Discord permission, privacy and payload constraints and intentional economy balancing. Oversize default audit evidence is delivered in a text attachment if the bot has Attach Files permission.
- Removed repetitive card-level reset controls and improved light-theme colors.
- Added safe MongoDB migration snapshots, gameplay tests, documentation and original gameplay balancing catalogs.

### 7.0 — Mention and ordinal hotfix

- Fixed explicit user mentions in message templates, including classical embeds and Components V2, without enabling mass mentions.
- Added server member count with English ordinal suffixes (`{server.member_count.ordinal}`) and a compatible underscore alias.
- Added regression tests for mention safety, welcome delivery, and ordinal suffix exceptions.

## 1.0 — The Foundation

- Introduced NEXUS as an all-in-one Discord community bot with an integrated web dashboard.
- Added essential moderation: bans, kicks, timeouts, warnings, message cleanup and moderation cases.
- Introduced configurable welcome and farewell messages, autoroles, reaction roles, and support tickets.
- Added server-specific leveling, ranks, leaderboards, wallet and bank balances, shops, inventories and rewards.
- Introduced entertainment, social interactions, basic games, utility commands, giveaways and reminders.
- Added command permissions, cooldowns, server settings, Discord authentication and server selection.
- Adopted MongoDB as the sole persistent database, keeping each server's settings and member records separate.
- Introduced persistent scheduled tasks, an audit trail, and an integrated dashboard and bot deployment.

## 2.0 — Community Management Expansion

- Expanded adaptive AutoMod, join-wave detection, moderation policies, temporary punishments, staff notes and user moderation history.
- Added filtered message cleanup, configurable punishment notifications and moderation evidence support.
- Introduced delayed human autoroles, separate bot autoroles and richer welcome customization.
- Expanded text and voice experience, role/channel bonuses, ignored roles/channels, advancement messages and rank images.
- Added weekly and monthly XP leaderboards, new economy activities, item trading with consent, reputation and social content.
- Introduced additional puzzles, game scores, support ticket claims, priority levels and private transcript delivery.
- Expanded wildcard automation, resource pickers, command settings, themes and reusable server configuration.
- Added persistent, application-owner-controlled rotating bot presence and original NEXUS visual assets.
- Improved configuration synchronization, validation, caching, health checks and recovery.

## 2.4 — Interactive Systems & Advanced Economy

- Added persistent 2048, turn-based Snake, solo Battleship, typing challenges and timed reaction games.
- Expanded ticket panels with category selection, forms, ticket limits, participant controls, reopening, feedback and inactivity closure.
- Added multi-role buttons and menus with prerequisites, limits and exclusive selection.
- Introduced professions, recipes, crafting, pets, daily quests and item auctions with bid escrow, outbid credits and safe settlement.
- Improved role reward tiers, prestige, math verification and opt-in social relationships.
- Added counting channels, temporary voice room ownership, giveaway eligibility requirements and rerolls.
- Expanded moderation evidence, utility lookups, context-menu actions, help autocomplete and privacy controls.
- Introduced independently configured security filters, safe regular expressions, emergency lockdown and retained event metadata.

## 2.5 — Hosting & Reliability

- Improved production dashboard build compatibility and integrated bot/dashboard startup.
- Improved reverse-proxy handling and rate-limit reliability for hosted deployments.
- Retained existing server configurations, MongoDB records and member progress during upgrades.

## 3.0 — The Customization Release

### Dashboard & Message Studio
- Redesigned module navigation, contrast, forms, icons and searchable live Discord role, channel, category and emoji selectors.
- Introduced centralized named message templates and reusable image uploads with previews, editing and reuse.
- Added independent configurations for compatible modules, with create, edit, duplicate and delete controls.
- Consolidated welcome messages, DMs, cards and autoroles into a unified welcome workspace.
- Expanded custom message delivery through the bot or an owned webhook, including scheduled and recurring announcements, delivery history, pause/resume and cancellation.
- Added event-driven action chains with conditions, delays, messages, DMs and safe role changes.

### Server management
- Expanded moderation with warning points, reason presets, expiry, forgiveness, thresholds and case records.
- Added configurable honeypot panels, punishment actions, immunity rules, security alerts and incident tracking.
- Expanded event-specific logging, notification templates and bot/webhook routing.
- Introduced dedicated leveling settings, XP multipliers, customizable rank cards, multiple same-level role rewards and voice exclusions.
- Added real retained activity analytics, member/voice/message trends and configurable server counters.

### Community tools
- Expanded configurable ticket forms, staff workflows, claim/unclaim, transfer, locking, renaming, closure and reopening.
- Added independent giveaway campaigns, weighted entries, eligibility filters, custom messages, winner notifications and recovery.
- Expanded reaction role panels to support emojis, buttons and dropdowns with multi-role options.
- Added independent YouTube, Twitch, Reddit and approved RSS subscriptions with configurable destinations and duplicate prevention.
- Expanded curated entertainment, rich responses and responsive dashboard customization.
- Improved scheduled operations, error handling and compatibility with existing configurations.

## 3.2 — Rich Discord Responses & Rank Cards

- Introduced a consistent NEXUS rich response style for command replies, errors, games, polls, suggestions, reminders, giveaways, moderation, logs and ticket notices.
- Preserved administrator-selected plain-text templates and notification mentions where required.
- Added a compact original rank card with avatar, rank, level, username, XP and progress bar.
- Added customizable fonts, backgrounds, colors, overlays, transparency, avatar border and progress styling.
- Connected dashboard rank previews to the actual image renderer.

## 3.3 — Interactive Games & Response Visibility

- Introduced interactive trivia with shuffled multiple-choice questions, correct/incorrect feedback, explanations and replay controls.
- Expanded Word Guess, Rock Paper Scissors and Truth or Dare with interactive responses.
- Improved puzzle and arcade boards, score tracking, feedback and timeout handling.
- Strengthened game ownership, turn checks and duplicate-score prevention.
- Made ordinary entertainment, social, rank, leaderboard and utility results visible in the channel by default.
- Kept sensitive operations, personal exports and permission failures private.

## 3.5 — Branding & Reaction Roles

- Introduced refined original NEXUS square branding, banner and scalable visual assets.
- Improved consistency of bot and dashboard presentation.
- Simplified Reaction Roles to a direct panel-creation workflow.
- Added Normal, Multiple, Single, Unique, Sticky and Binding role-selection modes.
- Retained emoji reactions, buttons and dropdowns, with dynamic role entries, labels, emojis, button styles and live role selection.
- Improved panel editing, revision handling, selection capacity and safe role assignment.

## 3.7 — Entertainment Library

- Expanded the local joke, compliment, friendly roast, riddle and trivia collections for greater variety.
- Added randomized image and text meme content, including original generated meme illustrations.
- Introduced optional external joke/trivia and wholesome meme sources with timeouts, filtering, caching and local fallbacks.
- Improved content rotation to reduce repetition.
- Added 12 named joke categories plus Random, retaining the 296-joke local bank.
- Replaced unreliable general animal-image searches with dedicated animal providers, validated image attachments and original offline illustrations.
- Simplified Hangman and riddle access through direct commands.

## 4.0 — Logging & Command Experience

- Expanded logging to 69 individually selectable event types and 17 category filters.
- Added independent log routes, source-channel filtering, bot or webhook delivery, custom templates, previews and delivery status.
- Enhanced rich log presentation with useful event information and readable labels.
- Restricted opted-in raw message text to non-public destinations; retained event history stores metadata rather than a raw message archive.
- Streamlined redundant nested commands while retaining useful direct game, moderation and member utilities.
- Moved applicable ticket administration into dashboard and panel workflows.
- Standardized the default economy terminology around Nexus Coins while preserving custom currency names.

## 4.2 — Rank & Leaderboard Experience

- Changed rank replies to display a single compact image without a surrounding embed or redundant caption.
- Added original dark top-ten leaderboard artwork with member avatars, usernames, levels and XP.
- Added all-time, current-week and current-month ranking cards.
- Separated lifetime level from period XP and added initials fallback for unavailable avatars.

## 4.5 — Moderation, Heat & Membership Protection

- Consolidated moderation and protection settings into focused workspaces and improved context-specific creation labels.
- Added multiple independent warning types with configurable points, reasons and expiry.
- Expanded point-based punishment thresholds, warning history, forgiveness and notification/role actions.
- Introduced weighted Heat System: violations build configurable heat, heat cools over time and configured threshold crossings create warning points.
- Improved raid detection, join-wave handling, quarantine, minimum account age, pending roles and verification retry limits.
- Added Invite Tracker with observable invite attribution, inviter totals, join/departure history, campaign labels, suspicious-account indicators and rejoin tracking.
- Marked unknown invitation sources honestly; campaign labels do not claim to detect private referral platforms or alternate accounts.
- Fixed navigation issues that could return authorized users to server selection when switching modules.

## 5.0 — Premium Dashboard & Server Profiles

- Refined the approved NEXUS logo alignment, banner, landing page and responsive navigation.
- Added Invite to Server, support, terms, privacy and security links, plus a visible version indicator.
- Reorganized server selection to prioritize manageable and inviteable servers, separating restricted and unavailable servers.
- Added collapsible navigation categories and improved module/command visibility.
- Introduced supported per-server bot nickname, avatar, banner and bio customization with previews and independent reset options.
- Added searchable variable autocomplete triggered by an opening brace, including keyboard selection and precise text insertion.
- Improved foundation for secure authorization and profile updates without resetting existing data.

## 5.1 — Sign-in Reliability

- Fixed OAuth sign-in state conflicts caused by repeated or parallel login attempts.
- Added independent, browser-bound login attempts with single-use validation.
- Replaced confusing callback errors with actionable sign-in retry pages.
- Strengthened authentication response caching and referrer protection.

## 5.3 — Detailed Logs & Multiplayer Challenges

- Improved message creation and deletion logs to show available message text when safely configured.
- Added distinct Before edit and After edit fields with useful attachment details and message links.
- Replaced unnecessarily technical permission values with readable permission names and clearer change descriptions.
- Improved logging for roles, channels, invites, scheduled events, avatars, timeouts, emojis, stickers and bulk deletion.
- Added public Tic-Tac-Toe challenges with opponent mentions, Accept and Decline buttons.
- Restricted challenge responses to the invited opponent and protected turn order, stale buttons and expired invitations.

## 5.5 — Delegated Dashboard Access

- Introduced configurable dashboard access by Discord role, with explicit grants, denials and inherited permissions.
- Allowed members with Manage Server, Manage Roles and Manage Channels together to access standard management controls.
- Preserved native Administrator access to ordinary administration and custom profile settings.
- Enabled owners to delegate additional permitted modules to trusted roles without granting full Discord Administrator.
- Improved permission-aware navigation, server directory and authorization for direct dashboard operations.
- Protected dashboard-access roles against unintended assignment through public role systems.

## 5.6 — Owner-Only Security

- Introduced a dedicated owner-only Backups & Restore workspace and protected snapshot capture, listing, preview and restore.
- Restricted Dashboard Access, Audit Logs, Anti-Nuke, quarantine, emergency lockdown, recovery, permits and sensitive security operations to the actual Discord server owner.
- Prevented Administrator permissions or delegated roles from bypassing these protected areas.
- Kept ordinary administration available to appropriately authorized managers.
- Strengthened current-membership, ownership, role-hierarchy and operation authorization checks.

## 6.0 — Dashboard & Message Experience

### Dashboard
- Polished headings, descriptions, economy names, revision and save status messages throughout the dashboard.
- Introduced modern switch controls, responsive settings stacks, meaningful spacing and tab-based navigation.
- Centralized image management under Miscellaneous, allowing existing artwork to be reused across compatible modules.
- Footer policy/support links use the names themselves; unconfigured destinations remain inactive without exposing raw URLs. The dashboard displays the public version 6.0.

### Messaging & cards
- Expanded customizable image cards to welcome, farewell, ban, server boost and server tag notifications.
- Added three delivery modes: inside the embed, below the embed as an attachment, or separately.
- Added an advanced native Discord message layout with multiple text blocks, thin separators and side/bottom link buttons.
- Preserved standard embed compatibility and existing interactive panel behavior.

### New features
- Added Server Tag Rewards: configurable roles, tag notifications, cards and safe reward-role removal when a tracked tag is removed.
- Added Command Triggers with named custom responses, role/channel restrictions and cooldowns.
- Introduced a categorized help directory covering all 99 top-level slash commands, with command-specific details.
- Expanded purge controls with optional member/count filters and separate bot/webhook-only or human-only cleanup.

### Logging & reliability
- Added known responsible-member names and avatars to default log footers, with clear unknown-actor fallback.
- Expanded customizable log templates and actor, event, target and message variables.
- Preserved message-content privacy and owner-only security boundaries.
- Fixed both generated installation links to request the same feature-based permissions and guild installation scope, including slash commands. Legacy basic-only invite defaults automatically upgrade.
- Retained MongoDB-only persistence, existing server settings, progression and economy records.
- Completed the release regression run: 91 automated tests passed, including local MongoDB integration, along with dashboard build and syntax checks. Live Discord and provider behavior still depends on permissions, available data and configured services.

---

**One Bot. Complete Server Management.** NEXUS continues to be an independent Discord community application.
