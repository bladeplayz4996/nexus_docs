# NEXUS

**One Bot. Complete Server Management.**

NEXUS is an independent multipurpose Discord bot and management dashboard designed for communities that want powerful moderation, reliable automation, engaging member experiences and deep customization from a single service.

**Current public release: 8.2**

[Open the NEXUS Dashboard](https://nexus-bot.fadehost.app) · [Terms of Service](terms.md) · [Privacy Policy](policy.md) · [Security Policy](security.md) 

## What makes NEXUS different?

- **Unified management:** configure compatible features from one dashboard using actual Discord roles, channels, emojis and searchable member selectors.
- **Deep customization:** independent panels, reusable message templates, image library, dynamic variables, rich embeds and advanced component-based layouts.
- **Community-first design:** keep useful command responses visible to the community while preserving privacy for sensitive actions.
- **Persistent progress:** server configurations, ranks, economy balances, scheduled work and other supported records are stored in MongoDB.
- **Permission-aware control:** dashboard permissions are checked against current Discord membership, ownership and delegated access.
- **Original identity:** NEXUS branding, compact rank cards, illustrated leaderboards and customized Discord responses.

## Main features

| Category | Highlights |
| --- | --- |
| Moderation | Ban, temporary ban, kick, timeout, warnings and points, cases, evidence, appeals, filtered purges, role/nickname management and channel controls. |
| Protection | AutoMod, custom rules, spam and invite filtering, weighted Heat System, raid protection, verification, honeypots and owner-controlled anti-nuke and recovery. |
| Membership | Welcome, leave, boost and ban messages, DMs where possible, image cards, autoroles, server tag rewards and invite tracking. |
| Roles | Emoji, button and dropdown panels, multiple selection modes, prerequisites, exclusions, temporary roles and safe role entitlements. |
| Leveling | Text and voice XP, configurable multipliers, role rewards, prestige, image rank cards and all-time, weekly and monthly leaderboards. |
| Economy | Nexus Coins, wallet/bank, work, daily/weekly/monthly rewards, activity coins, category-based shop, original-price refunds, Pet Coins, companion rooms, feeding, play, training, sitters, and unified loot boxes. No cash value or cash redemption. |
| Entertainment | Jokes, categorized memes, original illustrated cards, compliments, friendly roasts, riddles, trivia, animal pictures, social GIF reactions, searches and interactive games. |
| Games | Tic-Tac-Toe challenges, Connect Four, Rock Paper Scissors, Hangman, memory, 2048, Snake, Battleship, typing and other puzzles. |
| Support | Configurable ticket panels, forms, staff assignment, participant controls, closing, transcripts, ratings and inactivity management. |
| Automation | Command triggers, custom responses, event actions, delayed actions, immediate and recurring announcements, bot or webhook delivery. |
| Community | Giveaways, polls, forms, suggestions, starboard, counting, temporary voice rooms, reminders and birthdays. |
| Insights | Retained activity analytics, server counters, invite history, event logging and moderation statistics where available. |
| Notifications | Optional YouTube, Twitch, Reddit and approved RSS feed subscriptions. |
| Utilities | Discord information, avatars, timestamps, conversion, weather, dictionary, translation, GitHub and Steam lookups. |

## The NEXUS dashboard

The dashboard offers Discord sign-in, server selection, expandable navigation, responsive configuration pages, modern switches and real resource selectors. Administrators can customize compatible features with saved templates, live previews, colors, images and variable autocomplete.

The centralized image library allows shared artwork to be reused across welcome, leave, ban, boost, server tag and rank-card settings. Standard Discord messages and advanced Components V2 layouts serve different presentation needs.

NEXUS distinguishes ordinary administrators, delegated staff and actual server owners. Backups & Restore, Dashboard Access, Audit Logs and critical security/recovery controls are reserved for the actual owner. An Administrator role alone cannot grant these privileges.

## Using NEXUS in Discord

Use `/help` to explore the categorized command directory. It includes 100 top-level slash commands in the current implementation, subject to server settings and permissions.

| Command | Purpose |
| --- | --- |
| `/help` | Discover available commands by category. |
| `/rank` | View a compact personalized rank card. |
| `/leaderboard` | View the illustrated server XP leaderboard. |
| `/trivia` | Play interactive multiple-choice trivia. |
| `/hangman` | Start a word-guessing game. |
| `/joke` | Receive a randomized joke from a selected category. |
| `/purne user` | Clean up messages with optional member/count filters. |
| `/purne type` | Filter message cleanup by bot/webhook or human author. |
| `/trigger custom` | Execute a configured server-specific command trigger. |
| `/info server-tag` | Refresh an eligible server tag reward. |
| `/privacy preferences` | Learn about selected stored data and optional controls. |

For complete syntax and command permissions, consult the project's command reference or the in-Discord help directory.

## Technology

Node.js · Discord.js · Express · React · Vite · MongoDB · Sharp

NEXUS integrates the bot, dashboard, authenticated API and background operations into one application. MongoDB is its sole persistent database; no PostgreSQL is used.

## Privacy, security and service boundaries

NEXUS uses Discord's supported APIs. Features depend on effective bot permissions, enabled modules, gateway intents and the availability of Discord or optional providers. Automated moderation and invitation attribution may be incomplete or require human review. Custom advanced layout buttons support links; they do not execute arbitrary administrator-supplied code.

Users can access a limited personal data export and remove selected optional data via `/privacy`. A comprehensive access or deletion request should be submitted privately as described in the Privacy Policy.

NEXUS is independent of Discord and is not affiliated with, sponsored by or endorsed by Discord Inc. All third-party names belong to their respective owners.

## Documentation

- [Changelog](CHANGELOG.md) — public release history.  
- [Commands](COMMANDS.md)  
- [Variables](VARIABLES.md)  
- [Features](FEATURES.md)

---


**NEXUS — built for communities, designed to grow with them.**

## Gameplay in 8.0

Read [GAMEPLAY](GAMEPLAY.md) for pets, shop types, currency boundaries, migration behavior and customization. See [Commands](COMMANDS.md) here.

## Version 8.0

100 slash command roots, grouped invocations and two context menus. All NEXUS settings are available without premium gating. Discord permission, role hierarchy, API and safety limits still apply. Fishing and hunting are retired; their MongoDB records remain intact.

### 8.1 profile enhancement

Optional experimental Discord display name styling: font, effect, gradient and color controls in Custom Profile. Existing profile options and server permissions remain intact.

### 8.2 name-style catalog

All twelve current font choices and eight effects, original interactive preview tiles, and one/two custom colors depending on the effect. Discord support remains experimental; no live bot credentials were used.
