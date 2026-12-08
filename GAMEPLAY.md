# NEXUS 8.0 gameplay & economy

## Main economy
Nexus Coins have no monetary or cash-out value. Work, daily, weekly and monthly rewards use server configuration and durable cooldowns. The wallet and bank, transfers and all historical balances are retained. Use /balance, /bank deposit, /bank withdraw and /bank richlist. Chat and voice rewards continue respecting eligibility, cooldowns, per-day limits and spam prevention.

The fictional /crime, /steal, /beg and /dig commands are code-managed activities with availability and cooldown settings. /steal targets an imaginary vault; it never deducts another member's balance. /coinflip bid, /bet dice, /bet slots, /blackjack, /snakeeyes and /cups operate only with administrator-enabled fictional currency games and the configured stake ceiling; no real-money purchases or redemption. Blackjack resolves an automatic draw to 17, not a live multiplayer table. /bet free-slots remains a free simulation. Rewards and replay receipts use MongoDB transactions.

## Companion system
Use /pets list or /pets view to browse and view a pet, /pets buy to adopt, /pets select to choose the active companion, /pets rename to personalize it, /pets care to feed, /pets shop for food and /pets inventory for food and boxes. /pets activity offers walk, play and daily rewards. /pets rooms purchases or selects basic, cozy and garden rooms; better rooms reduce fullness decay. /pets sitter hires 24-hour care. /game petfight is a non-graphic training exercise that uses energy and grants XP; it is not hunting.

Pet Coins buy eligible food and room upgrades. Adoption uses Nexus Coins. Food compatibility, companion rarity and varieties are code-owned in shared/pet_catalog.js. Existing pet records, names and progression remain; legacy turtle and axolotl companions are supported alongside the nine primary species. Local original portraits are included.

Loot boxes may come from care rewards or configured streak milestones. /pets lootbox opens boxes, awarding Pet Coins, compatible foods and Nexus Coins according to the tier. Fishing currencies and fishing upgrade vouchers are no longer awarded. An immutable receipt prevents duplicate processing. /streak displays UTC daily, chat and voice reward streaks.

## Shop
The existing category shop and role/perk/consumable inventory remain. Configure categories, items, prices, stock, role eligibility, returns and perks in Economy. Use /shop, /item info, /item buy, /item use, /item refund and /inventory. Original-price refunds, safe role delivery, purchase lot records and failed-role compensation are preserved.

## Retired systems
Fishing and all hunting entry points were retired in 8.0. Old fish_profile, fish currency, hunt statistics and ledger records remain in MongoDB, but are inert. No conversion or reset is performed. Unrelated previously retired adventure, profession, crafting and recipe features remain retired. Existing escrow recovery is available through authorized legacy paths.

## Safety and synchronization
MongoDB replica-set transactions, unique receipts and guild isolation are required. Discord role effects and MongoDB are separate systems: durable purchase reservations and compensation handle retries. No premium paywall is introduced. Discord API and permission bounds, storage and configurable gameplay anti-exploit limits remain.
