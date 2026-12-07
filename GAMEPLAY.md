# NEXUS 7.0 — gameplay and economy guide

## Currency boundaries
Nexus Coins are the main wallet/bank currency. Fish Coins are stored in fishing profiles and Pet Coins in pet profiles. None have cash value, real-money purchase or redemption. Scores and progress are server-specific. Existing Nexus accounts are left intact.

## Fishing
Use /fish catch, wait for the bite, and press Reel in during the reaction window. Catch results are persistent and the button belongs to the initiating member. Default cooldown is 45 seconds. The bite occurs after 2.5–6.5 seconds. Basic equipment gives a 4.5 second reaction window and 25 fish capacity. All three equipment categories have levels 1–10. Rod improves reaction time and chance weights; bucket adds ten capacity each level; charm modifies rarity weights. Upgrade cost scales quadratically. Fish Coins from sales buy upgrades; successful catches earn 1–10 Nexus Coins depending on rarity, subject to the wallet cap. The market and inventory provide navigation and confirmed sales. /fish sell accepts species and quantity; /fish upgrade previews cost before confirmation. /fish profile displays statistics.

| Fish | Rarity | Fish Coins |
|---|---|---:|
| Minnow | Common | 10 |
| Sardine | Common | 15 |
| Tilapia | Common | 20 |
| Catfish | Common | 25 |
| Salmon | Uncommon | 40 |
| Trout | Uncommon | 55 |
| Clownfish | Uncommon | 65 |
| Tuna | Rare | 100 |
| Swordfish | Rare | 150 |
| Lionfish | Epic | 250 |
| Golden Koi | Epic | 400 |
| Marlin | Legendary | 750 |
| Deep-Sea Anglerfish | Legendary | 1200 |
| Abyssal Leviathan | Mythical | 2500 |

Edit shared/fishing_catalog.js for weights, timings and prices. Fishing has no management dashboard page.

## Pets
Use /pet adopt with species, variety and optional name, /pet list, /pet select, /pet profile, /pet rename, /pet shop, /pet feed and /pet hunt. The catalog supports Dog, Cat, Rabbit, Fox, Wolf, Owl, Parrot, Tiger and Dragon, plus Turtle and Axolotl retained for compatibility. Original portraits are local attachments. Food is compatible with species and restores hunger and energy. Hunts use careful/bold choices, condition-dependent odds, energy costs and a ten-minute cooldown. Encounters are fictional and non-graphic. /pet daily and /pet walk supply care rewards. Pet Coins purchase food; adoption cost uses the existing Nexus wallet. /pet inventory shows food and loot boxes.

Edit shared/pet_catalog.js for species, varieties, food, encounters, prices, timers and reward pools. No server-specific gameplay balancing page is required. New pets and old pets progress in the same persistent record.
 
## Loot boxes and streaks
Common, Rare, Epic and Legendary boxes are earned in hunts or eligible streak milestones, not purchased with money. /pet lootbox opens one or up to ten from existing stock. Rewards include Pet Coins, Nexus Coins, compatible food, higher-tier Fish Coins and fishing vouchers. Receipts prevent repeated openings. Daily and eligible chat/voice reward days are tracked in UTC. Default milestone is seven days with 25 Nexus Coins and a Rare box; dashboard can change the milestone, bonus and box toggle. Voice rewards sample eligible channel presence each minute; Discord does not expose reliable proof of continuous attention. AFK, deafened and solo members are excluded by default.

## Global shop
Configure categories and individual items from Economy Engine. Items support stock or unlimited supply, per-user limit, availability, Discord role requirements, price and optional image. Category ordering and disabled categories affect browsing. /shop opens category and item selectors; /buy previews, /inventory shows owned items, /use consumes eligible items, /refund previews an eligible unused purchase return. Refunds use the recorded purchase price, not the current price; default rate is 70%. Perks with configured work/chat/voice bonuses apply in those reward paths and cannot be refunded after use. Role delivery uses durable reservations, validates bot hierarchy and compensates failed grants. Preexisting roles are not treated as purchased roles. Discord role updates and MongoDB cannot share one distributed transaction: retries resume pending delivery/refund states, and staff should investigate any external permission changes mid-operation. Historical purchases without recorded prices are retained but do not receive fabricated refund values.

## Logging
Logging supports existing categories and individual event route records, default channel, destination overrides, ignored channels/roles/users, custom messages, premium default embeds and global Bot/Webhook mode. The compatibility mode retains existing per-route choices. Send Test Log verifies configured delivery in a selected channel. Webhook delivery requires Manage Webhooks; log channels must be private before actual message content is included. Source-message IDs remain available in addition to before/after text. Economy and shop events are part of the event catalog.

## Updating an existing deployment
Back up MongoDB first. Keep MONGODB_URI, MONGO_DB, DISCORD_TOKEN and other existing credentials unchanged. Use MongoDB Atlas or another replica set supporting multi-document transactions. Run npm ci, npm run build and npm start. Startup automatically archives old gameplay configuration documents in legacy_gameplay_configs and initializes new profile structures lazily. Existing accounts, inventory and unrelated settings are not cleared. Deprecated records are retained for archival purposes. Only old escrow settlement paths remain accessible, not new auctions. The /nexus parent is retired; command registration replaces obsolete slash commands. See TESTING_REPORT.md for validated scope and live prerequisites.


## Reference-based audit presentation
Event titles and their action-colored accents identify additions, removals, revisions and moderation. Display names and IDs, channel/category/topic/position, member join time/roles/count, previous/current server properties, individual feature additions/removals, invite code/expiry/limits, application data, and webhook avatar changes are shown where Discord supplies them. The subject asset appears as a thumbnail; the actor footer uses the identified executor's avatar and name, never a guessed moderator. Server and webhook specialized event routes inherit pre-existing legacy broad routes when they match. Exact event rules take priority at the same destination.

Message text logging remains opt-in and requires a private destination; uncached or unavailable data is not invented. The default renderer preserves lengthy evidence using a text attachment when the native embed size is exceeded (Attach Files required). Custom templates remain supported and are still subject to Discord's payload validation. The Discord audit-log gateway event and View Audit Log permission are necessary for the richer webhook/application identification; otherwise a generic webhook-change event can be emitted. Manual actor attribution requires an unambiguous recent matching audit entry.

The former 100-record collection ceiling and explicit 100-item/category/trigger cap have been removed, along with the 50 log-channel filter cap. Exhausted shop purchase lots are archived as independent receipt records. All features remain available without premium tiers. Discord API/permission requirements, finite storage/payload limits, security checks, administrator-configured limits, gameplay cooldowns and balanced reward limits remain intentional. Some historical read-only reports show bounded result windows; they are not feature access restrictions.
