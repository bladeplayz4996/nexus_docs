# NEXUS command directory

Generated directly from the runtime manifest. 99 top-level slash commands; 173 command paths including nested subcommands. Angle brackets indicate required arguments; square brackets optional. All use the per-server default cooldown (3 seconds unless configured), with command manager overrides, and feature action cooldowns. /nexus manage requires Moderate Members for history/notes, Ban Members for tempban, Manage Nicknames for nickname, and Manage Messages for purge. Support tickets and giveaways are managed from the dashboard and ticket panels. /nexus rescue requires guild owner where applicable.

Canonical commands: /balance, /richlist, /rank, /leaderboard, /coinflip. Basic text commands: configured prefix or bot mention + help, ping, serverinfo (opt-in).

## Moderation

- **`/ban <user> <reason>`** — Ban a member with a recorded reason and moderation case. Permission: BanMembers. Arguments: user (Discord member); reason (Required moderation reason).
- **`/softban <user> <reason>`** — Ban and immediately unban a member to remove recent messages. Permission: BanMembers. Arguments: user (Discord member); reason (Required moderation reason).
- **`/kick <user> <reason>`** — Remove a member from the server and record a moderation case. Permission: KickMembers. Arguments: user (Discord member); reason (Required moderation reason).
- **`/timeout <user> <seconds> <reason>`** — Temporarily restrict a member from chatting and interacting. Permission: ModerateMembers. Arguments: user (Discord member); seconds (seconds); reason (Required moderation reason).
- **`/unmute <user> <reason>`** — Remove an active Discord timeout from a member. Permission: ModerateMembers. Arguments: user (Discord member); reason (Required moderation reason).
- **`/warn <user> <reason> [points] [preset]`** — Issue a recorded warning with a reason and warning points. Permission: ModerateMembers. Arguments: user (Discord member); reason (Required moderation reason); points (points); preset (Choose a saved warning type).
- **`/unban <user_id> <reason>`** — Remove a server ban using the Discord user ID. Permission: BanMembers. Arguments: user_id (User ID); reason (Required moderation reason).
- **`/warnings <user>`** — View a member’s active warnings and moderation history. Permission: ModerateMembers. Arguments: user (Discord member).
- **`/clearwarns <user> <reason>`** — Deactivate active warnings for a selected member. Permission: ModerateMembers. Arguments: user (Discord member); reason (Required moderation reason).
- **`/case <case_id>`** — Look up a moderation case by its unique case number. Permission: ModerateMembers. Arguments: case_id (case id).
- **`/purge [count] [user] [reason]`** — Delete up to 100 eligible recent messages, optionally from one member. Default 25. Permission: ManageMessages. Pinned/system messages and messages older than 14 days are preserved. Filtered scans are limited to the latest 500 messages.
- **`/purgetype <type> [count] [reason]`** — Delete only bot/webhook or human messages. Default 25, maximum 100. Permission: ManageMessages. Type: bot or human. Same safety limits.
- **`/slowmode <seconds>`** — Set how long members must wait between messages in this channel. Permission: ManageChannels. Arguments: seconds (seconds).
- **`/lock <reason>`** — Lock this channel by restricting member messaging permissions. Permission: ManageChannels. Arguments: reason (Required moderation reason).
- **`/unlock <reason>`** — Restore the channel permissions saved by the Nexus lock action. Permission: ManageChannels. Arguments: reason (Required moderation reason).

## Economy

- **`/balance [user]`** — View your or another member’s Nexus Coins wallet and bank balance. Permission: Any member. Arguments: user (Discord member).
- **`/deposit <amount>`** — Move Nexus Coins from your wallet to your bank account. Permission: Any member. Arguments: amount (Positive amount or all).
- **`/withdraw <amount>`** — Withdraw Nexus Coins from your bank into your wallet. Permission: Any member. Arguments: amount (Positive amount or all).
- **`/work`** — Complete a shift to earn Nexus Coins according to server rewards. Permission: Any member.
- **`/daily`** — Claim your daily Nexus Coins reward when the cooldown expires. Permission: Any member.
- **`/weekly`** — Claim your weekly Nexus Coins reward when available. Permission: Any member.
- **`/crime`** — Attempt a fictional heist with a chance of earning a reward or fine. Permission: Any member.
- **`/hunt`** — Go hunting and earn a random server-configured reward. Permission: Any member.
- **`/fish`** — Go fishing and earn a random server-configured reward. Permission: Any member.
- **`/richlist`** — View the wealthiest members by wallet and bank balance. Permission: Any member.
- **`/give <user> <amount>`** — Transfer Nexus Coins from your wallet to another server member. Permission: Any member. Arguments: user (Discord member); amount (amount).
- **`/rob <user>`** — Attempt a fictional robbery against an opted-in member. Permission: Any member. Arguments: user (Discord member).
- **`/rob-optin <allow>`** — Choose whether other members can attempt fictional robbery of your Nexus Coins. Permission: Any member. Arguments: allow (Opt in).
- **`/credit <user> <amount>`** — Add Nexus Coins to a member balance. Permission: Administrator. Arguments: user (Discord member); amount (amount).
- **`/debit <user> <amount>`** — Remove Nexus Coins from a member balance. Permission: Administrator. Arguments: user (Discord member); amount (amount).
- **`/shop`** — Browse the configured server shop, items and role rewards. Permission: Any member.
- **`/buy <item>`** — Purchase a configured shop item using your Nexus Coins. Permission: Any member. Arguments: item (Item ID).
- **`/inventory`** — View the collectible items and quantities in your inventory. Permission: Any member.
- **`/use <item>`** — Use a consumable item from your inventory. Permission: Any member. Arguments: item (Item ID).

## Leveling

Presentation: /rank returns only its PNG attachment (existing custom card settings retained). /leaderboard shows the all-time top-ten image; /nexus rankings weekly and /nexus rankings monthly show period highlight images. Period XP is separate from lifetime level. Existing configuration switches apply.

- **`/rank [user]`** — View a member’s level, XP progress and personalized rank card. Permission: Any member. Arguments: user (Discord member).
- **`/leaderboard`** — View this server’s top members ranked by total XP. Permission: Any member.
- **`/addxp <user> <amount>`** — Add experience points to a selected member’s progression. Permission: Administrator. Arguments: user (Discord member); amount (amount).
- **`/removexp <user> <amount>`** — Subtract experience points from a selected member. Permission: Administrator. Arguments: user (Discord member); amount (amount).
- **`/setlevel <user> <level>`** — Set a member’s level by adjusting their experience points. Permission: Administrator. Arguments: user (Discord member); level (level).
- **`/resetxp <user>`** — Reset the selected member’s total experience points. Permission: Administrator. Arguments: user (Discord member).

## Games

- **`/connect4 <user>`** — Challenge a member to Connect Four. Permission: Any member. Arguments: user (Discord member).
- **`/tictactoe <user>`** — Challenge a member to Tic-Tac-Toe; they must accept before playing. The invited opponent has two minutes to accept or decline; the accepted public board lasts 15 minutes. Permission: Any member. Arguments: user (Discord member).
- **`/rps [choice]`** — Play Rock Paper Scissors using buttons. Permission: Any member. Arguments: choice (Optional direct choice; choices rock, paper, scissors).
- **`/8ball <question>`** — Ask the magic ball. Permission: Any member. Arguments: question (Question).
- **`/td`** — Choose a community-safe Truth or Dare. Permission: Any member.
- **`/trivia [answer]`** — Answer four-option general knowledge questions in an interactive round. Permission: Any member. Arguments: answer (Optional answer to an active trivia round).
- **`/wordguess [guess]`** — Guess a word using the clue and interactive answer controls. Permission: Any member. Arguments: guess (Optional guess for an active word round).
- **`/slots`** — Free simulation; no wagering or value. Permission: Any member.
- **`/riddle`** — Solve a riddle with an interactive answer box and limited attempts. Permission: Any member.
- **`/hangman`** — Guess letters to reveal the hidden word before your attempts run out. Permission: Any member.
- **`/game <game>`** — Choose a solo puzzle such as math, memory or the daily challenge. Permission: Any member. Arguments: game (Select a puzzle; choices scramble, number, math, higher-lower, memory, typing, daily).
- **`/arcade <game>`** — Play 2048, Snake, Battleship or a reaction challenge with interactive controls. Permission: Any member. Arguments: game (Select an arcade game; choices 2048, snake, battleship, reaction).
- **`/gamescores <game>`** — View the top players and wins for a game in this server. Permission: Any member. Arguments: game (Select a game leaderboard; choices hangman, scramble, number, math, trivia, higher-lower, memory, typing, daily, wordguess, riddle, 2048, snake, battleship, reaction, rps).

## Fun

- **`/joke [category]`** — Choose a joke category or get a random community-friendly joke. Permission: Any member. Arguments: category (Choose a joke category (random by default); choices random, dad, puns, programming, animals, food, science, math, school, music, sports, everyday, nature).
- **`/meme [type]`** — Get a random text or picture meme with an offline image fallback. Permission: Any member. Arguments: type (Choose a meme format (random by default); choices random, text, image).
- **`/roast [user]`** — Share a friendly fictional roast with an opted-in member. Permission: Any member. Arguments: user (Discord member).
- **`/compliment [user]`** — Send a randomly selected positive compliment to a member. Permission: Any member. Arguments: user (Discord member).
- **`/wanted [user]`** — Generate a lighthearted fictional wanted poster with a member avatar. Permission: Any member. Arguments: user (Discord member).
- **`/color`** — Generate a random color with its hexadecimal and RGB values. Permission: Any member.
- **`/colorgrid`** — Display a sample color palette with hexadecimal color values. Permission: Any member.
- **`/colorrole`** — Select an administrator-configured color role. Permission: Any member.
- **`/dog`** — Get a random dog picture with a reliable image attachment. Permission: Any member.
- **`/cat`** — Get a random cat picture with a reliable image attachment. Permission: Any member.
- **`/fox`** — Get a random fox picture with a reliable image attachment. Permission: Any member.
- **`/panda`** — Get a random panda picture with a reliable image attachment. Permission: Any member.
- **`/bird`** — Get a random bird picture with a reliable image attachment. Permission: Any member.
- **`/fun <kind>`** — Discover a dad joke, pun, question, quote, fact or conversation starter. Permission: Any member. Arguments: kind (Choose a kind of entertainment; choices dadjoke, pun, truth, dare, never, quote, conversation, challenge, fact, wouldyou).

## Utilities

- **`/ping`** — Check the live Discord gateway latency of the Nexus bot. Permission: Any member.
- **`/uptime`** — See how long the current Nexus bot process has been running. Permission: Any member.
- **`/roll [sides]`** — Roll a die and reveal a randomly selected result. Permission: Any member. Arguments: sides (sides).
- **`/coinflip`** — Flip a coin and reveal heads or tails. Permission: Any member.
- **`/userinfo [user]`** — View the selected member’s Discord account and server details. Permission: Any member. Arguments: user (Discord member).
- **`/serverinfo`** — View this Discord server’s member count and information. Permission: Any member.
- **`/roleinfo <role>`** — Inspect the selected Discord role and its details. Permission: Any member. Arguments: role (Discord role).
- **`/channelinfo`** — Inspect the channel where this command was used. Permission: Any member.
- **`/avatar [user]`** — Display a member’s Discord avatar in a rich image embed. Permission: Any member. Arguments: user (Discord member).
- **`/banner [user]`** — Display a member’s Discord profile banner when available. Permission: Any member. Arguments: user (Discord member).
- **`/afk [reason]`** — Set an away status so other members know you are unavailable. Permission: Any member. Arguments: reason (Reason).
- **`/pickteam <names>`** — Shuffle participants into two teams. Permission: Any member. Arguments: names (Comma-separated participant names).
- **`/lovecalc <user>`** — Fictional entertainment score. Permission: Any member. Arguments: user (Discord member).
- **`/help [command]`** — Browse all registered commands in a categorized rich embed; specify a command for syntax and permission details. Permission: Any member. Arguments: command (Command name).

## Platform

- **`/nexus status`** — Check bot status. Permission: Any member.
- **`/nexus setup`** — Open the authorized dashboard. Permission: Any member.
- **`/nexus sync`** — Refresh Discord resources. Permission: Any member.
- **`/nexus rescue-issue`** — Issue a one-time owner rescue key. Permission: Any member.
- **`/nexus rescue-use <key>`** — Redeem a rescue key in this channel. Permission: Any member. Arguments: key (One-time key).
- **`/nexus appeal <case_id> <reason>`** — Appeal your own case. Permission: Any member. Arguments: case_id (case id); reason (Appeal reason).
- **`/nexus report <target> <reason>`** — Submit a private member report. Permission: Any member. Arguments: target (Member to report); reason (Report reason).
- **`/nexus fun social <action> <user>`** — Send a friendly action. Permission: Any member. Arguments: action (Choose action; choices hug, pat, high-five, wave, cheer, poke, dance, cuddle); user (Discord member).
- **`/nexus fun rep <user>`** — Give an appreciation point. Permission: Any member. Arguments: user (Discord member).
- **`/nexus fun profile [user]`** — View community reputation. Permission: Any member. Arguments: user (Discord member).
- **`/nexus manage amend <case> <note>`** — Append a case amendment. Permission: Any member. Arguments: case (case); note (Amendment).
- **`/nexus manage evidence <case> <file>`** — Attach private case evidence. Permission: Any member. Arguments: case (case); file (Evidence attachment, max 1 MB).
- **`/nexus manage materials <case>`** — List case material references. Permission: Any member. Arguments: case (case).
- **`/nexus manage lockdown`** — Owner: lock selected emergency channels. Permission: Any member.
- **`/nexus manage unlockdown`** — Owner: restore emergency channels. Permission: Any member.
- **`/nexus manage tempban <user> <minutes> <reason>`** — Ban a member for a defined time. Permission: Any member. Arguments: user (Discord member); minutes (minutes); reason (Required reason).
- **`/nexus manage note <user> <reason>`** — Record a confidential staff note. Permission: Any member. Arguments: user (Discord member); reason (Note).
- **`/nexus manage history <user>`** — Read a member case history. Permission: Any member. Arguments: user (Discord member).
- **`/nexus manage nickname <user> <name>`** — Set a member nickname. Permission: Any member. Arguments: user (Discord member); name (New nickname).
- **`/nexus manage purge <count> <filter> [user]`** — Purge by filter. Permission: Any member. Arguments: count (count); filter (Choose filter; choices bots, links, attachments, member); user (Discord member).
- **`/nexus earn monthly`** — Claim monthly Nexus Coins reward. Permission: Any member.
- **`/nexus earn mine`** — Mine resources. Permission: Any member.
- **`/nexus earn trade-offer <user> <give> <want>`** — Propose an item-for-item swap. Permission: Any member. Arguments: user (Discord member); give (Your item ID); want (Their item ID).
- **`/nexus earn trade-accept <offer>`** — Accept a private trade offer. Permission: Any member. Arguments: offer (Offer ID).
- **`/nexus earn trade-cancel <offer>`** — Cancel your trade offer. Permission: Any member. Arguments: offer (Offer ID).
- **`/nexus adventure jobs`** — List configured professions. Permission: Any member.
- **`/nexus adventure job-select <id>`** — Select a profession. Permission: Any member. Arguments: id (Profession ID).
- **`/nexus adventure job-shift`** — Earn a profession salary. Permission: Any member.
- **`/nexus adventure recipes`** — List crafting recipes. Permission: Any member.
- **`/nexus adventure craft <id>`** — Craft an item. Permission: Any member. Arguments: id (Recipe ID).
- **`/nexus adventure pet-adopt <species> <name>`** — Adopt a pet. Permission: Any member. Arguments: species (Choose species; choices fox, cat, owl, dragon, rabbit); name (Pet name).
- **`/nexus adventure pet`** — View your pet. Permission: Any member.
- **`/nexus adventure pet-feed`** — Feed your pet using a shop item. Permission: Any member.
- **`/nexus adventure quest`** — View daily quest progress. Permission: Any member.
- **`/nexus adventure quest-claim`** — Claim completed daily quest. Permission: Any member.
- **`/nexus auction create <item> <minimum> <hours>`** — Auction a collectible. Permission: Any member. Arguments: item (Item ID); minimum (minimum); hours (hours).
- **`/nexus auction list`** — List active auctions. Permission: Any member.
- **`/nexus auction bid <id> <amount>`** — Bid Nexus Coins on an auction. Permission: Any member. Arguments: id (Auction ID); amount (amount).
- **`/nexus auction cancel <id>`** — Cancel auction without bids. Permission: Any member. Arguments: id (Auction ID).
- **`/nexus auction credits`** — View settlement credits. Permission: Any member.
- **`/nexus auction claim`** — Claim available settlement credits. Permission: Any member.
- **`/nexus rankings weekly`** — Current UTC week XP leaderboard. Permission: Any member.
- **`/nexus rankings monthly`** — Current UTC month XP leaderboard. Permission: Any member.
- **`/nexus rankings profile`** — Your XP and prestige profile. Permission: Any member.
- **`/nexus rankings prestige`** — Reset eligible level for a prestige point. Permission: Any member.
- **`/nexus bonds preferences <allow>`** — Set your social consent. Permission: Any member. Arguments: allow (Allow requests and friendly actions).
- **`/nexus bonds request <user>`** — Request a community bond. Permission: Any member. Arguments: user (Discord member).
- **`/nexus bonds accept <id>`** — Accept a request. Permission: Any member. Arguments: id (Request ID).
- **`/nexus bonds decline <id>`** — Decline a request. Permission: Any member. Arguments: id (Request ID).
- **`/nexus bonds status`** — View your bond. Permission: Any member.
- **`/nexus bonds end`** — End your bond. Permission: Any member.
- **`/nexus community giveaway-reroll <id>`** — Reroll a completed giveaway. Permission: Any member. Arguments: id (Giveaway ID).
- **`/nexus community count-status`** — View counting progress. Permission: Any member.
- **`/nexus community count-reset`** — Reset counting progress. Permission: Any member.
- **`/nexus community voice-name <name>`** — Rename your room. Permission: Any member. Arguments: name (Room name).
- **`/nexus community voice-limit <limit>`** — Set your room size. Permission: Any member. Arguments: limit (limit).
- **`/nexus community voice-lock`** — Lock your room. Permission: Any member.
- **`/nexus community voice-unlock`** — Unlock your room. Permission: Any member.
- **`/nexus community voice-transfer <user>`** — Transfer voice room ownership. Permission: Any member. Arguments: user (Discord member).
- **`/nexus lookup weather <query>`** — Look up weather. Permission: Any member. Arguments: query (Lookup query).
- **`/nexus lookup dictionary <query>`** — Look up dictionary. Permission: Any member. Arguments: query (Lookup query).
- **`/nexus lookup github <query>`** — Look up github. Permission: Any member. Arguments: query (Lookup query).
- **`/nexus lookup steam <query>`** — Look up steam. Permission: Any member. Arguments: query (Lookup query).
- **`/nexus lookup timezone <query>`** — Look up timezone. Permission: Any member. Arguments: query (Lookup query).
- **`/nexus lookup translate <query> <language>`** — Translate text using public provider. Permission: Any member. Arguments: query (Text to translate); language (Language pair e.g. en|fr).
- **`/nexus tools timestamp <seconds>`** — Convert unix seconds to Discord timestamp. Permission: Any member. Arguments: seconds (seconds).
- **`/nexus tools convert <value> <unit>`** — Convert common units. Permission: Any member. Arguments: value (value); unit (Choose unit; choices km-mi, mi-km, kg-lb, lb-kg, c-f, f-c).
- **`/nexus tools choose <options>`** — Randomly select a comma-separated option. Permission: Any member. Arguments: options (List of choices).
- **`/privacy preferences`** — Show what Nexus stores. Permission: Any member.
- **`/privacy export`** — Export your own current records. Permission: Any member.
- **`/privacy delete`** — Remove optional profile data. Permission: Any member.
- **`/bookmark save <link>`** — Save a message link. Permission: Any member. Arguments: link (Discord message link).
- **`/bookmark list`** — List private bookmarks. Permission: Any member.
- **`/bookmark remove <id>`** — Remove a bookmark. Permission: Any member. Arguments: id (Bookmark ID).

## Messaging

- **`/tag <name> [args]`** — Run a server-defined tag. Permission: Any member. Arguments: name (Name); args (Optional text).
- **`/trigger <name> [args]`** — Execute a configured server command trigger. Requires an enabled matching trigger plus any configured role/channel filters. Per-trigger and default command cooldowns apply.
- **`/custom <name> [args]`** — Run a server-defined custom. Permission: Any member. Arguments: name (Name); args (Optional text).

## Community

- **`/form <name>`** — Open a configured application form. Permission: Any member. Arguments: name (Form name).
- **`/poll <question> <option1> <option2>`** — Create a two-option community poll. Permission: ManageMessages. Arguments: question (Poll question); option1 (First choice); option2 (Second choice).
- **`/suggest <idea>`** — Post a community suggestion. Permission: Any member. Arguments: idea (Your suggestion).
- **`/temprole <user> <reason>`** — Assign the configured temporary role. Permission: ManageRoles. Arguments: user (Discord member); reason (Reason).
- **`/faction <name>`** — Join an administrator-configured faction. Permission: Any member. Arguments: name (Faction name).
- **`/birthday-remove`** — Remove your saved birthday. Permission: Any member.
- **`/remind <minutes> <message>`** — Set a private reminder. Permission: Any member. Arguments: minutes (minutes); message (Reminder text).
- **`/servertag`** — Refresh your current Discord server tag reward role. Any member when Server Tag Rewards is enabled; private response.
- **`/verify [answer]`** — Complete the configured server verification process for access. Permission: Any member. Arguments: answer (answer).
- **`/backup`** — Capture a private role and channel metadata snapshot. Permission: actual server owner only (Administrator alone is insufficient). Private response. View and restore selected names in General → Backups & Restore.
- **`/birthday <month> <day>`** — Save an opt-in birthday without year. Permission: Any member. Arguments: month (month); day (day).
- **`/invites [user]`** — View a member’s tracked invite joins, departures and valid active referrals. Permission: Any member. Arguments: user (Discord member).

Examples: `/riddle`, `/hangman`, `/arcade game:snake`, `/nexus manage tempban user:@Member minutes:30 reason:Repeated abuse`, `/fun kind:dadjoke`, `/nexus earn monthly`.

## Discord context menus

- **NEXUS User Profile** (user menu): private account summary; any member when enabled.
- **NEXUS Save Bookmark** (message menu): private bookmark of accessible message; requires View Channel and Read Message History.
Both use the configurable server command cooldown and context-menu module controls.
