# NEXUS — Privacy Policy

**Policy revision:** 6.0  
**Effective date:** 07-12-2026  
**Operator:** FOURFOLD  
**Privacy requests:** ntgyt4996@gmail.com  
**Website:** https://nexus-bot.fadehost.app  

## 1. Scope

This Policy explains how NEXUS, an independent Discord application and dashboard, processes information when you interact with the bot, authorize the dashboard or participate in a server where NEXUS features are enabled.

It reflects the current NEXUS 6.0 service documentation and underlying implementation. Enabled modules vary by server. Discord and independent third parties have their own privacy practices. NEXUS is not operated by Discord Inc.

## 2. Information we process

Some information is retrieved temporarily from Discord; other records are stored in the application's MongoDB database.

| Category | Examples and purpose |
| --- | --- |
| Discord identity and membership | User IDs, usernames, display names, avatars, server IDs, names and icons, membership, roles, permissions and observable primary-guild/server-tag identity when tag rewards are enabled. Used for authorization, moderation, profiles and personalization. |
| Dashboard authorization | OAuth scopes **identify** and **guilds** retrieve account and server information, including ownership and permission details. Sessions retain the relevant identity and guild snapshot; protected guild operations recheck current access. |
| Server configuration | Channel and role IDs, administrator IDs, templates, module settings, revisions, automation rules, command triggers, schedules, panels, staff access rules and supported configuration snapshots. |
| Messages and interactions | Available message content and command inputs used for enabled filters, custom responses, counting, bookmarks, starboard, ticket transcripts and other configured functions. |
| Moderation and protection | Case IDs, moderators and targets, reasons, sanctions, warnings, heat totals/events, reports, appeals, security events, timestamps, actor/target identifiers, notes and explicitly uploaded evidence. |
| Activity | When enabled, per-user and per-channel message counts, joins/leaves, voice attendance or duration and other event information. Invite tracking can retain observed invitation codes, inviter/member IDs, join and departure dates, staff-assigned campaign labels and limited suspicious/rejoin indicators. These are not proof of alternate accounts or external referral platforms. |
| Economy, leveling and games | Wallet/bank balances, ledger, inventory, XP, levels, rankings, scores and game session state. |
| Optional profiles and social data | Birthday month/day, AFK status/reasons, robbery opt-in, bookmarks, social preferences, community bonds and reputation. |
| Tickets, forms and assets | Ticket metadata, users and staff, submitted responses, transcripts generated from recent accessible messages, and uploaded images. |
| Technical information | Session identifiers, temporary OAuth state, request information used for rate limiting, and operational error summaries. Hosting and proxy providers may separately retain IP or access logs. |

Message access depends on Discord permissions and gateway intents. Message content included in event logs requires explicit configuration and is restricted to non-public log destinations. Persistent event-log history stores metadata, not a raw message archive; other features such as bookmarks, tickets, submitted forms, evidence, templates and snapshots can retain feature-specific content. Staff can receive Discord messages and copies independently of NEXUS database retention. The reference OAuth flow does not request email addresses or collect Discord passwords. OAuth access credentials used to obtain the initial identity and guild information are not persisted by that login flow. The bot does not record voice audio; voice statistics use Discord voice-state events. It has no payment-card collection feature.

Do not submit passwords, government ID, payment or protected health information, or unnecessary sensitive details in tickets, evidence, templates or external utility requests.

## 3. Purposes of processing

We use information to:

- Authenticate dashboard users and verify server membership and permissions.
- Execute requested commands and server-configured moderation, community and automation functions.
- Generate configured messages, roles, tickets, images, games and rankings.
- Protect the Service, prevent abuse, enforce cooldowns and investigate faults.
- Respond to support and privacy requests and comply with applicable legal obligations.

NEXUS is not intended to sell personal information, use Discord API data for advertising or create unrelated profiles. API data will not be used for AI training contrary to Discord's requirements. Any permitted improvement analytics beyond direct application functionality must be properly aggregated or de-identified.

Where legally required, the operator must identify the applicable lawful basis for each processing purpose, such as providing a requested service, legitimate operational or security interests where appropriate, legal obligations or consent. An administrator enabling a module does not replace consent when law requires it.

## 4. Disclosures and external providers

- **Discord:** information is exchanged through its API, gateway and messages. Posts, roles, moderation actions, attachments and rankings may be visible according to channel permissions and feature settings.
- **Authorized server staff:** permitted owners, administrators and moderators can access applicable configurations, cases, ticket information, logs and analytics. Staff must restrict sensitive information to authorized recipients.
- **Infrastructure:** the hosting, database, backup and monitoring providers selected by the operator may process information as needed to operate NEXUS. MongoDB is used for application data; it may be Atlas or a self-managed instance. [CONFIRM ACTUAL PROVIDERS AND PRIVACY LINKS.]
- **User-requested utilities:** when used, weather, dictionary, translation, GitHub and Steam lookups send the submitted query to Open-Meteo, Dictionary API, MyMemory, GitHub or Steam, respectively. Optional entertainment providers include JokeAPI, Open Trivia DB, meme-api, Dog CEO, CATAAS, RandomFox, Some Random API and iNaturalist; these retrieve public content using category/species or other necessary public query information. Local fallback content is available for supported entertainment features. NEXUS may fetch Discord avatar images to render cards; enabled image or webhook delivery can transmit relevant message payloads to configured Discord destinations. Avoid personal or confidential lookup inputs.
- **Feed subscriptions:** configured notifications can query YouTube, Twitch, Reddit and approved RSS hosts using selected public feed or creator information. Discord or the browser may load external images.
- **Other permitted disclosures:** when required by law or expressly directed by a user under circumstances allowed by Discord and applicable law.

Discord API data must not be disclosed to unrelated third parties. External integrations should be configured and reviewed to ensure the minimum necessary information is transmitted. Providers have their own data practices.

## 5. Dashboard cookies and authentication

| Cookie | Purpose | Maximum lifetime |
| --- | --- | --- |
| `nx_oauth_<state>` (HTTPS: `__Host-nx_oauth_<state>`) | Temporary browser-bound OAuth attempt | 10 minutes |
| `nx_session` | Dashboard authentication | 8 hours |

The implemented cookies use HttpOnly and SameSite=Lax; Secure is added for HTTPS public URLs. Server-side session IDs are hashed for lookup, and authenticated modifying requests use a CSRF token and origin checks.

Logging out removes the application session and expires its cookie. You can independently revoke authorization in Discord. The dashboard also stores the selected theme in browser local storage. The reference dashboard does not implement advertising or tracking cookies; any production additions must be disclosed before use.

## 6. Storage and retention

NEXUS uses MongoDB. Storage and backup locations depend on the selected deployment. [CONFIRM ACTUAL STORAGE REGIONS, BACKUP RETENTION AND ANY CROSS-BORDER TRANSFER SAFEGUARDS.]

| Data | Implemented retention |
| --- | --- |
| OAuth state | 10 minutes; consumed during login |
| Dashboard sessions | 8 hours; deleted at logout |
| Event metadata | Default 30 days; configurable 0–180 days, with 0 disabling storage |
| Activity analytics | Default 90 days; configurable 7–365 days |
| Voice analytics deduplication ticks | 2 days |
| Uploaded moderation evidence | Default 90 days; configurable 0–365 days, with 0 disabling storage |
| XP period records | 100-day expiry from creation |
| Heat metadata | 30 days; heat accounts expire after inactivity and individual heat events expire after creation |
| Invite Tracker | Active records may remain until departure is observed; departed history defaults to 90 days, configurable 1–365 days |
| Server tag entitlements, access policy and configuration snapshots | Retained as needed for the feature; no universal automatic deletion timer |
| Temporary games, verification and similar state | Feature-specific expiration; permanent scores may remain |
| Server settings, cases, amendments, audit, economy and other persistent records | No universal automatic deletion timer; operator lifecycle review and deletion workflows required |

Changing a retention setting may not retroactively change earlier records' expiry dates. MongoDB expiration cleanup is asynchronous. Copies of logs or transcripts delivered through Discord or downloaded by staff have separate access and retention controls.

We will retain API data only while necessary for permitted purposes or where required by applicable law. Valid removal requests must be handled promptly, including deletion required when the application ceases operation. The operator must maintain a deletion and backup-expiration workflow for persistent records. Removing NEXUS from a guild marks the installation inactive but does not automatically purge the database.

## 7. Access, correction and deletion

NEXUS currently provides these server-specific commands:

- **/privacy preferences** — explains selected stored information and optional profile controls.
- **/privacy export** — privately provides a limited JSON summary of current profile, wallet/bank, XP, optional records, social data, activity and limited heat/invite history. It is not a full export of every collection; some results are capped.
- **/privacy delete** — removes optional birthday, AFK and robbery preferences, bookmarks, activity metrics, voice analytics ticks and social preferences; ends active or pending community bonds rather than erasing every relationship-history record. It does not automatically erase all case, ledger, audit, score, ticket, relationship-history, heat, invite, tag entitlement, backup or server-level records.

For broader requests to access, correct, delete, restrict, object to processing or obtain a portable copy of personal information, contact **[PUBLIC PRIVACY EMAIL OR PRIVATE SUPPORT REQUEST URL]**. You may withdraw consent where processing relies on it and may have rights to lodge a complaint with a relevant data protection authority.

Identify your Discord account and relevant server(s), and state your request. We may verify your identity proportionately but will not ask for passwords or tokens. We will address eligible requests promptly and within applicable legal time limits. A limitation in the self-service command is not a refusal of a valid deletion request.

Where legally required retention applies, we will retain only necessary information and explain the limitation as permitted by law. For independent copies maintained by Discord or server staff, we may need to coordinate with the relevant party.

## 8. Data security

The application implements random hashed session IDs, browser-bound single-use OAuth state, secure-cookie support, authorization, CSRF controls, rate limiting, input validation, structured error summaries and guild-scoped database operations. Owner-only controls protect backups, access policies, audit history and critical security/recovery operations against administrator/delegated-role bypasses within NEXUS.

Production operators must confirm encrypted transport, encrypted storage and backups, restricted database access and incident procedures. These deployment controls cannot be verified from the source alone. No system is completely secure.

For security reports and safeguarding procedures, see the [Security Policy](SECURITY.md). We will investigate suspected or confirmed unauthorized access to Discord API data and notify Discord and affected users as required by its Developer Terms and applicable law, and notify authorities where required.

## 9. Children

NEXUS is intended for users who satisfy Discord's minimum age requirements and any higher local minimum age. We do not knowingly seek data from users below that age. Contact us if you believe such information was collected so that we can investigate and remove it as required.

## 10. Updates and contact

We will revise this Policy if data practices, features or legal obligations change, and communicate material changes where required.

Privacy contact: **[PUBLIC PRIVACY EMAIL OR PRIVATE SUPPORT REQUEST URL]**.

### Related policies

- [NEXUS Terms of Service](TERMS_OF_SERVICE.md)
- [NEXUS Security Policy](SECURITY.md)
- [Discord Privacy Policy](https://discord.com/privacy)
- [Discord Developer Terms](https://support-dev.discord.com/hc/en-us/articles/8562894815383-Discord-Developer-Terms-of-Service)
- [Discord Developer Policy](https://support-dev.discord.com/hc/en-us/articles/8563934450327-Discord-Developer-Policy)

<!-- OPERATOR: Replace identity, contact, date, provider and storage fields, document actual lawful bases, verify applicable jurisdiction-specific requirements and confirm actual production practices. Ensure encryption at rest and a comprehensive manual data-deletion procedure before publication. Do not present the existing partial privacy command as complete erasure. -->
