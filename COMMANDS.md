# NEXUS command directory

Generated directly from the runtime manifest. 100 top-level slash commands; 286 invocations including nested subcommands. Angle brackets indicate required arguments; square brackets optional. All use the per-server default cooldown (3 seconds unless configured), with command manager overrides, and feature action cooldowns. /server manage requires Moderate Members for history/notes, Ban Members for tempban, Manage Nicknames for nickname, and Manage Messages for purge. Support tickets and giveaways are managed through authorized commands, dashboard and panels. /server rescue requires guild owner where applicable.

Canonical commands: /balance, /bank richlist, /rank, /leaderboard, /coinflip play. Basic text commands: configured prefix or bot mention + help, ping, serverinfo and supported pet actions (opt-in).

## Moderation

- **`/softban <user> <reason>`** — Ban and immediately unban a member to remove recent messages. Permission: BanMembers. Arguments: user (Discord member); reason (Required moderation reason).
- **`/kick <user> <reason>`** — Remove a member from the server and record a moderation case. Permission: KickMembers. Arguments: user (Discord member); reason (Required moderation reason).
- **`/unban <user_id> <reason>`** — Remove a server ban using the Discord user ID. Permission: BanMembers. Arguments: user_id (User ID); reason (Required moderation reason).
- **`/case <case_id>`** — Look up a moderation case by its unique case number. Permission: ModerateMembers. Arguments: case_id (case id).
- **`/slowmode <seconds>`** — Set how long members must wait between messages in this channel. Permission: ManageChannels. Arguments: seconds (seconds).
- **`/unlock <reason>`** — Restore the channel permissions saved by the Nexus lock action. Permission: ManageChannels. Arguments: reason (Required moderation reason).
- **`/ban add <user> <reason>`** — Ban a member with an audited reason. Permission: BanMembers. Arguments: user (Discord member); reason (Required moderation reason).
- **`/ban list`** — List recent active bans. Permission: BanMembers.
- **`/ban check <user_id>`** — Inspect a user’s ban and recorded actor. Permission: BanMembers. Arguments: user_id (Discord user ID).
- **`/warn add <user> <reason> [points] [preset]`** — Issue a warning and record points. Permission: ModerateMembers. Arguments: user (Discord member); reason (Required moderation reason); points (points); preset (Choose a saved warning type).
- **`/warn list <user>`** — View a member’s active warnings. Permission: ModerateMembers. Arguments: user (Discord member).
- **`/warn clear <user> <reason>`** — Forgive all active warnings. Permission: ModerateMembers. Arguments: user (Discord member); reason (Required moderation reason).
- **`/warn remove <case_id>`** — Forgive an individual warning. Permission: ModerateMembers. Arguments: case_id (case id).
- **`/lock channel <reason>`** — Lock the current channel. Permission: ManageChannels. Arguments: reason (Required moderation reason).
- **`/lock list`** — List saved channel locks. Permission: ManageChannels.
- **`/purne type <type> [count] [reason]`** — Remove bot or human messages. Permission: ManageMessages. Arguments: type (Author type; choices bot, human); count (count); reason (Moderation reason).
- **`/purne user [count] [user] [reason]`** — Remove recent messages from a chosen member. Permission: ManageMessages. Arguments: count (count); user (Discord member); reason (Moderation reason).
- **`/note add <user> <reason>`** — Record a private staff note. Permission: ModerateMembers. Arguments: user (Discord member); reason (Reason for this action).
- **`/note list <user>`** — List private moderator notes. Permission: ModerateMembers. Arguments: user (Discord member).
- **`/note remove <case_id>`** — Deactivate a moderator note. Permission: ModerateMembers. Arguments: case_id (case id).
- **`/reason <case_id> <reason>`** — Amend a case reason while preserving the previous value. Permission: ModerateMembers. Arguments: case_id (case id); reason (Reason for this action).
- **`/timeout add <user> <seconds> <reason>`** — Moderation: timeout. Permission: ModerateMembers. Arguments: user (Discord member); seconds (seconds); reason (Required moderation reason).
- **`/timeout mute <user> <seconds> <reason>`** — Temporarily restrict a member using Discord timeout. Permission: ModerateMembers. Arguments: user (Discord member); seconds (seconds); reason (Required moderation reason).
- **`/timeout unmute <user> <reason>`** — Moderation: unmute. Permission: ModerateMembers. Arguments: user (Discord member); reason (Required moderation reason).
- **`/timeout untimeout <user> <reason>`** — Remove a Discord timeout from a member. Permission: ModerateMembers. Arguments: user (Discord member); reason (Required moderation reason).

## Economy

- **`/balance [user]`** — View your or another member’s Nexus Coins wallet and bank balance. Permission: Any member. Arguments: user (Discord member).
- **`/work`** — Complete a shift to earn Nexus Coins according to server rewards. Permission: Any member.
- **`/daily`** — Claim your daily Nexus Coins reward when the cooldown expires. Permission: Any member.
- **`/weekly`** — Claim your weekly Nexus Coins reward when available. Permission: Any member.
- **`/monthly`** — Manage Nexus Coins and member rewards. Permission: Any member.
- **`/give <user> <amount>`** — Transfer Nexus Coins from your wallet to another server member. Permission: Any member. Arguments: user (Discord member); amount (amount).
- **`/credit <user> <amount>`** — Add Nexus Coins to a member balance. Permission: Administrator. Arguments: user (Discord member); amount (amount).
- **`/debit <user> <amount>`** — Remove Nexus Coins from a member balance. Permission: Administrator. Arguments: user (Discord member); amount (amount).
- **`/pets view`** — View active companion or browse owned pets. Permission: Any member.
- **`/pets buy <species> <name> [variant]`** — Adopt a companion. Permission: Any member. Arguments: species (Species; choices dog, cat, rabbit, fox, wolf, owl, parrot, tiger, dragon, turtle, axolotl); name (Pet name); variant (Variety from list).
- **`/pets care [food] [amount]`** — Feed your companion a compatible food. Permission: Any member. Arguments: food (Food; choices kibble, meat, biscuit, fishbite, catfood, cattreat, carrot, hay, greens, berries, prey, rawmeat, bones, premium, insects, seeds, fruit, nuts, fantasy, ember, crystal); amount (amount).
- **`/pets rooms [room]`** — Browse, buy or select a companion room. Permission: Any member. Arguments: room (Room; choices basic, cozy, garden).
- **`/pets statis`** — View companion progression and statistics. Permission: Any member.
- **`/pets activity <activity>`** — Play, walk or claim the daily care reward. Permission: Any member. Arguments: activity (Activity; choices play, walk, daily).
- **`/pets sitter`** — Hire a sitter for 24 hours. Permission: Any member.
- **`/pets list`** — Browse all companions and ownership. Permission: Any member.
- **`/pets rename <name>`** — Rename active companion. Permission: Any member. Arguments: name (New name).
- **`/pets select <species>`** — Select active pet. Permission: Any member. Arguments: species (Species; choices dog, cat, rabbit, fox, wolf, owl, parrot, tiger, dragon, turtle, axolotl).
- **`/pets shop [food] [amount]`** — Browse food or purchase it. Permission: Any member. Arguments: food (Optional food to buy; choices kibble, meat, biscuit, fishbite, catfood, cattreat, carrot, hay, greens, berries, prey, rawmeat, bones, premium, insects, seeds, fruit, nuts, fantasy, ember, crystal); amount (amount).
- **`/pets inventory`** — View food, Pet Coins and loot boxes. Permission: Any member.
- **`/pets lootbox [tier] [amount]`** — View or open one to ten loot boxes. Permission: Any member. Arguments: tier (Loot box tier; choices common, rare, epic, legendary); amount (amount).
- **`/shop [item]`** — Browse the configured server shop, items and role rewards. Permission: Any member. Arguments: item (Optional category ID).
- **`/inventory`** — View the collectible items and quantities in your inventory. Permission: Any member.
- **`/crime`** — Attempt a fictional heist with a chance of a fine. Permission: Any member.
- **`/steal`** — Attempt to steal coins from an imaginary vault. Permission: Any member.
- **`/beg`** — Ask a fictional stranger for a small coin reward. Permission: Any member.
- **`/dig`** — Dig for hidden objects and earn a small coin reward. Permission: Any member.
- **`/streak`** — View your current reward and activity streaks. Permission: Any member.
- **`/bet dice <stake>`** — Stake Nexus Coins on dice. Permission: Any member. Arguments: stake (stake).
- **`/bet slots <stake>`** — Stake Nexus Coins on slots. Permission: Any member. Arguments: stake (stake).
- **`/bet free-slots`** — Play a free slot simulation without coins. Permission: Any member.
- **`/blackjack <stake>`** — Play blackjack with an optional server-enabled Nexus Coin stake. Permission: Any member. Arguments: stake (stake).
- **`/snakeeyes <stake>`** — Play snakeeyes with an optional server-enabled Nexus Coin stake. Permission: Any member. Arguments: stake (stake).
- **`/cups <stake> <cup>`** — Play cups with an optional server-enabled Nexus Coin stake. Permission: Any member. Arguments: stake (stake); cup (cup).
- **`/item buy <item> [amount]`** — Purchase a server shop item. Permission: Any member. Arguments: item (Item ID); amount (amount).
- **`/item refund <item> [amount]`** — Preview a refund. Permission: Any member. Arguments: item (Item ID); amount (amount).
- **`/item use <item>`** — Consume an eligible item. Permission: Any member. Arguments: item (Item ID).
- **`/item info <item>`** — View details of a shop item. Permission: Any member. Arguments: item (Item ID).
- **`/bank deposit <amount>`** — Move Nexus Coins from your wallet to your bank account. Permission: Any member. Arguments: amount (Positive amount or all).
- **`/bank withdraw <amount>`** — Withdraw Nexus Coins from your bank into your wallet. Permission: Any member. Arguments: amount (Positive amount or all).
- **`/bank richlist`** — View the wealthiest members by wallet and bank balance. Permission: Any member.

## Leveling

Presentation: /rank returns only its PNG attachment (existing custom card settings retained). /leaderboard shows the all-time top-ten image; /rankings weekly and /rankings monthly show period highlight images. Period XP is separate from lifetime level. Existing configuration switches apply.

- **`/rank [user]`** — View a member’s level, XP progress and personalized rank card. Permission: Any member. Arguments: user (Discord member).
- **`/leaderboard`** — View this server’s top members ranked by total XP. Permission: Any member.
- **`/setlevel <user> <level>`** — Set a member’s level by adjusting their experience points. Permission: Administrator. Arguments: user (Discord member); level (level).
- **`/xp add <user> <amount>`** — Add XP to a member. Permission: Administrator. Arguments: user (Discord member); amount (amount).
- **`/xp remove <user> <amount>`** — Subtract XP from a member. Permission: Administrator. Arguments: user (Discord member); amount (amount).
- **`/xp reset <user>`** — Reset a member’s XP. Permission: Administrator. Arguments: user (Discord member).

## Games

- **`/8ball <question>`** — Ask the magic ball. Permission: Any member. Arguments: question (Question).
- **`/td`** — Choose a community-safe Truth or Dare. Permission: Any member.
- **`/trivia [answer]`** — Answer four-option general knowledge questions in an interactive round. Permission: Any member. Arguments: answer (Optional answer to an active trivia round).
- **`/wordguess [guess]`** — Guess a word using the clue and interactive answer controls. Permission: Any member. Arguments: guess (Optional guess for an active word round).
- **`/riddle`** — Solve a riddle with an interactive answer box and limited attempts. Permission: Any member.
- **`/hangman`** — Guess letters to reveal the hidden word before your attempts run out. Permission: Any member.
- **`/arcade <game>`** — Play 2048, Snake, Battleship or a reaction challenge with interactive controls. Permission: Any member. Arguments: game (Select an arcade game; choices 2048, snake, battleship, reaction).
- **`/game tictactoe <user>`** — Challenge another member to Tic-Tac-Toe. Permission: Any member. Arguments: user (Discord member).
- **`/game rps [choice]`** — Play Rock Paper Scissors. Permission: Any member. Arguments: choice (Optional direct choice; choices rock, paper, scissors).
- **`/game connect4 <user>`** — Challenge a member to Connect Four. Permission: Any member. Arguments: user (Discord member).
- **`/game puzzle <game>`** — Play an interactive solo puzzle. Permission: Any member. Arguments: game (Select a puzzle; choices scramble, number, math, higher-lower, memory, typing, daily).
- **`/game petfight`** — Train your companion in a friendly practice match. Permission: Any member.
- **`/gamescore <game>`** — View a game leaderboard. Permission: Any member. Arguments: game (Select a game leaderboard; choices hangman, scramble, number, math, trivia, higher-lower, memory, typing, daily, wordguess, riddle, 2048, snake, battleship, reaction, rps).

## Fun

- **`/joke [category]`** — Choose a joke category or get a random community-friendly joke. Permission: Any member. Arguments: category (Choose a joke category (random by default); choices random, dad, puns, programming, animals, food, science, math, school, music, sports, everyday, nature).
- **`/roast [user]`** — Share a friendly fictional roast with an opted-in member. Permission: Any member. Arguments: user (Discord member).
- **`/compliment [user]`** — Send a randomly selected positive compliment to a member. Permission: Any member. Arguments: user (Discord member).
- **`/coinflip play`** — Flip a coin without stakes. Permission: Any member.
- **`/coinflip bid <stake> <side>`** — Stake coins on heads or tails. Permission: Any member. Arguments: stake (stake); side (Choose a side; choices heads, tails).
- **`/meme random [type]`** — Discover a random picture or text meme. Permission: Any member. Arguments: type (Choose a meme format (random by default); choices random, text, image).
- **`/meme meirl`** — Discover a relatable everyday meme. Permission: Any member.
- **`/meme casual`** — Discover a casual community meme. Permission: Any member.
- **`/meme pokecard <name> <description>`** — Create an original fan-inspired collectible card. Permission: Any member. Arguments: name (Card name); description (Card description).
- **`/meme yugioh <name> <description>`** — Create an original fan-inspired collectible card. Permission: Any member. Arguments: name (Card name); description (Card description).
- **`/colour show`** — Generate a random color. Permission: Any member.
- **`/colour palette`** — View a palette. Permission: Any member.
- **`/colour role`** — Select the configured color role. Permission: Any member.
- **`/colour attack`** — Identify a displayed hexadecimal color. Permission: Any member.
- **`/dice [sides]`** — Roll a die with a selectable number of sides. Permission: Any member. Arguments: sides (sides).
- **`/xkcd`** — Read a random xkcd comic. Permission: Any member.
- **`/text emoji <text>`** — Append a playful emoji to each word. Permission: Any member. Arguments: text (Text).
- **`/text lenguage <query> <language>`** — Translate text between languages. Permission: Any member. Arguments: query (Text); language (Pair e.g. en|hi).
- **`/text symbol <text>`** — Convert ASCII letters to full-width symbols. Permission: Any member. Arguments: text (Text).
- **`/text style <text> <style>`** — Reverse or space out text. Permission: Any member. Arguments: text (Text); style (Choose style; choices reverse, spacing, flip).
- **`/text cowsay <text>`** — Let a friendly cow say your message. Permission: Any member. Arguments: text (Message).
- **`/auto roast add`** — Opt into automatic roasts. Permission: Any member.
- **`/auto roast remove`** — Opt out of automatic roasts. Permission: Any member.
- **`/auto roast list`** — View your roast preference. Permission: Any member.
- **`/fun content <kind>`** — Discover a dad joke, pun, question, quote, fact or conversation starter. Permission: Any member. Arguments: kind (Choose a kind of entertainment; choices dadjoke, pun, truth, dare, never, quote, conversation, challenge, fact, wouldyou).
- **`/fun mixname <first> <second>`** — Blend two names into a playful nickname. Permission: Any member. Arguments: first (First name); second (Second name).
- **`/fun rate <subject>`** — Get a playful rating for an idea or object. Permission: Any member. Arguments: subject (Something to rate).
- **`/fun ship <user>`** — Generate a fictional compatibility score. Permission: Any member. Arguments: user (Discord member).
- **`/fun kill [user]`** — Create a fictional arcade defeat scene. Permission: Any member. Arguments: user (Discord member).
- **`/fun complaint`** — Share a lighthearted fictional complaint. Permission: Any member.
- **`/fun praise [user]`** — Share a friendly compliment. Permission: Any member. Arguments: user (Discord member).
- **`/fun quote`** — Discover a thought-provoking original quote. Permission: Any member.
- **`/fun lovecalc <user>`** — Fictional entertainment score. Permission: Any member. Arguments: user (Discord member).
- **`/fun pickteam <names>`** — Shuffle participants into two teams. Permission: Any member. Arguments: names (Comma-separated participant names).
- **`/fun wanted [user]`** — Fictional wanted poster. Permission: Any member. Arguments: user (Discord member).

## Utilities

- **`/ping`** — Check the live Discord gateway latency of the Nexus bot. Permission: Any member.
- **`/banner [user]`** — Display a member’s Discord profile banner when available. Permission: Any member. Arguments: user (Discord member).
- **`/help [command]`** — Browse the available Nexus commands and their usage information. Permission: Any member. Arguments: command (Command name).
- **`/afk set [reason]`** — Set an away status. Permission: Any member. Arguments: reason (Reason).
- **`/afk remove`** — Clear your away status. Permission: Any member.
- **`/afk toggle`** — Toggle your away status. Permission: Any member.
- **`/afk list`** — View members with away status. Permission: Any member.
- **`/birthday set <month> <day>`** — Save your birthday without a birth year. Permission: Any member. Arguments: month (month); day (day).
- **`/birthday remove`** — Remove your birthday. Permission: Any member.
- **`/birthday show`** — View your saved birthday. Permission: Any member.
- **`/faction join <name>`** — Join a configured faction. Permission: Any member. Arguments: name (Faction name).
- **`/faction leave <name>`** — Leave a configured faction. Permission: Any member. Arguments: name (Faction name).
- **`/faction list`** — List configured factions. Permission: Any member.
- **`/giveaway start <prize> <minutes> <winners>`** — Schedule a new giveaway in this channel. Permission: ManageMessages. Arguments: prize (Prize name); minutes (minutes); winners (winners).
- **`/giveaway end <id>`** — Manage giveaway end. Permission: ManageMessages. Arguments: id (Giveaway ID).
- **`/giveaway reroll <id>`** — Manage giveaway reroll. Permission: ManageMessages. Arguments: id (Giveaway ID).
- **`/giveaway delete <id>`** — Cancel an active giveaway. Permission: ManageMessages. Arguments: id (Giveaway ID).
- **`/remindme add <minutes> <message>`** — Schedule a reminder delivered by DM. Permission: Any member. Arguments: minutes (minutes); message (Reminder text).
- **`/remindme list`** — List pending reminders. Permission: Any member.
- **`/maths <expression>`** — Evaluate arithmetic expressions without running code. Permission: Any member. Arguments: expression (Arithmetic expression).
- **`/define <query>`** — Look up an English word in a dictionary. Permission: Any member. Arguments: query (English word).
- **`/translate <query> <language>`** — Translate text using a two-language code pair. Permission: Any member. Arguments: query (Text to translate); language (Language pair e.g. en|hi).
- **`/search anime <query>`** — Search anime by name. Permission: Any member. Arguments: query (Search term).
- **`/search movie <query>`** — Search movie by name. Permission: Any member. Arguments: query (Search term).
- **`/search app <query>`** — Search app by name. Permission: Any member. Arguments: query (Search term).
- **`/search song <query>`** — Search song by name. Permission: Any member. Arguments: query (Search term).
- **`/tempvc lock`** — Lock your voice room. Permission: Any member.
- **`/tempvc unlock`** — Unlock your voice room. Permission: Any member.
- **`/tempvc add <user>`** — Allow a member to join your voice room. Permission: Any member. Arguments: user (Discord member).
- **`/ticket add <user>`** — Add a member to this support ticket. Permission: Any member. Arguments: user (Discord member).
- **`/ticket delete <confirm>`** — Close and delete this ticket channel after confirmation. Permission: Any member. Arguments: confirm (Confirm permanent Discord channel deletion).
- **`/starboard`** — Browse recorded highlighted messages you can access. Permission: Any member.

## Platform

- **`/server status`** — Check bot status. Permission: Any member.
- **`/server setup`** — Open the authorized dashboard. Permission: Any member.
- **`/server sync`** — Refresh Discord resources. Permission: Any member.
- **`/server rescue-issue`** — Issue a one-time owner rescue key. Permission: Any member.
- **`/server rescue-use <key>`** — Redeem a rescue key in this channel. Permission: Any member. Arguments: key (One-time key).
- **`/server appeal <case_id> <reason>`** — Appeal your own case. Permission: Any member. Arguments: case_id (case id); reason (Appeal reason).
- **`/server report <target> <reason>`** — Submit a private member report. Permission: Any member. Arguments: target (Member to report); reason (Report reason).
- **`/server manage amend <case> <note>`** — Append a case amendment. Permission: Any member. Arguments: case (case); note (Amendment).
- **`/server manage evidence <case> <file>`** — Attach private case evidence. Permission: Any member. Arguments: case (case); file (Evidence attachment, max 1 MB).
- **`/server manage materials <case>`** — List case material references. Permission: Any member. Arguments: case (case).
- **`/server manage lockdown`** — Owner: lock selected emergency channels. Permission: Any member.
- **`/server manage unlockdown`** — Owner: restore emergency channels. Permission: Any member.
- **`/server manage tempban <user> <minutes> <reason>`** — Ban a member for a defined time. Permission: Any member. Arguments: user (Discord member); minutes (minutes); reason (Required reason).
- **`/server manage note <user> <reason>`** — Record a confidential staff note. Permission: Any member. Arguments: user (Discord member); reason (Note).
- **`/server manage history <user>`** — Read a member case history. Permission: Any member. Arguments: user (Discord member).
- **`/server manage nickname <user> <name>`** — Set a member nickname. Permission: Any member. Arguments: user (Discord member); name (New nickname).
- **`/server manage purge <count> <filter> [user]`** — Purge by filter. Permission: Any member. Arguments: count (count); filter (Choose filter; choices bots, links, attachments, member); user (Discord member).
- **`/server auction list`** — List active auctions. Permission: Any member.
- **`/server auction cancel <id>`** — Cancel auction without bids. Permission: Any member. Arguments: id (Auction ID).
- **`/server auction credits`** — View settlement credits. Permission: Any member.
- **`/server auction claim`** — Claim available settlement credits. Permission: Any member.
- **`/server community giveaway-reroll <id>`** — Reroll a completed giveaway. Permission: Any member. Arguments: id (Giveaway ID).
- **`/server community count-status`** — View counting progress. Permission: Any member.
- **`/server community count-reset`** — Reset counting progress. Permission: Any member.
- **`/server community voice-name <name>`** — Rename your room. Permission: Any member. Arguments: name (Room name).
- **`/server community voice-limit <limit>`** — Set your room size. Permission: Any member. Arguments: limit (limit).
- **`/server community voice-lock`** — Lock your room. Permission: Any member.
- **`/server community voice-unlock`** — Unlock your room. Permission: Any member.
- **`/server community voice-transfer <user>`** — Transfer voice room ownership. Permission: Any member. Arguments: user (Discord member).
- **`/rankings weekly`** — Current UTC week XP leaderboard. Permission: Any member.
- **`/rankings monthly`** — Current UTC month XP leaderboard. Permission: Any member.
- **`/rankings profile`** — Your XP and prestige profile. Permission: Any member.
- **`/rankings prestige`** — Reset eligible level for a prestige point. Permission: Any member.
- **`/tools lookup weather <query>`** — Look up weather. Permission: Any member. Arguments: query (Lookup query).
- **`/tools lookup dictionary <query>`** — Look up dictionary. Permission: Any member. Arguments: query (Lookup query).
- **`/tools lookup github <query>`** — Look up github. Permission: Any member. Arguments: query (Lookup query).
- **`/tools lookup steam <query>`** — Look up steam. Permission: Any member. Arguments: query (Lookup query).
- **`/tools lookup timezone <query>`** — Look up timezone. Permission: Any member. Arguments: query (Lookup query).
- **`/tools lookup translate <query> <language>`** — Translate text using public provider. Permission: Any member. Arguments: query (Text to translate); language (Language pair e.g. en|fr).
- **`/tools tools timestamp <seconds>`** — Convert unix seconds to Discord timestamp. Permission: Any member. Arguments: seconds (seconds).
- **`/tools tools convert <value> <unit>`** — Convert common units. Permission: Any member. Arguments: value (value); unit (Choose unit; choices km-mi, mi-km, kg-lb, lb-kg, c-f, f-c).
- **`/tools tools choose <options>`** — Randomly select a comma-separated option. Permission: Any member. Arguments: options (List of choices).
- **`/privacy preferences`** — Show what Nexus stores. Permission: Any member.
- **`/privacy export`** — Export your own current records. Permission: Any member.
- **`/privacy delete`** — Remove optional profile data. Permission: Any member.
- **`/bookmark save <link>`** — Save a message link. Permission: Any member. Arguments: link (Discord message link).
- **`/bookmark list`** — List private bookmarks. Permission: Any member.
- **`/bookmark remove <id>`** — Remove a bookmark. Permission: Any member. Arguments: id (Bookmark ID).

## Messaging

- **`/tag use <name> [args]`** — Run a saved tag. Permission: Any member. Arguments: name (Name); args (Optional text).
- **`/tag add <name> <response>`** — Create a saved tag. Permission: ManageGuild. Arguments: name (Unique name); response (Response text).
- **`/tag remove <name>`** — Remove a saved tag. Permission: ManageGuild. Arguments: name (Saved name).
- **`/tag list`** — Browse saved tag names. Permission: Any member.
- **`/trigger run <name> [args]`** — Run a saved trigger. Permission: Any member. Arguments: name (Trigger name); args (Optional arguments).
- **`/trigger custom <name> [args]`** — Run a saved custom command. Permission: Any member. Arguments: name (Name); args (Optional text).
- **`/trigger add <name> <response>`** — Create a saved trigger. Permission: ManageGuild. Arguments: name (Unique name); response (Response text).
- **`/trigger remove <name>`** — Remove a saved trigger. Permission: ManageGuild. Arguments: name (Saved name).
- **`/trigger view`** — Browse saved trigger names. Permission: Any member.

## Community

- **`/form <name>`** — Open a configured application form. Permission: Any member. Arguments: name (Form name).
- **`/poll <question> <option1> <option2>`** — Create a two-option community poll. Permission: ManageMessages. Arguments: question (Poll question); option1 (First choice); option2 (Second choice).
- **`/suggest <idea>`** — Post a community suggestion. Permission: Any member. Arguments: idea (Your suggestion).
- **`/verify [answer]`** — Complete the configured server verification process for access. Permission: Any member. Arguments: answer (answer).
- **`/backup`** — Owner only: capture a private role and channel metadata snapshot. Permission: Administrator.

## Manager

- **`/role add <user> <role>`** — Assign a role to a member. Permission: ManageRoles. Arguments: user (Discord member); role (Discord role).
- **`/role remove <user> <role>`** — Remove a role from a member. Permission: ManageRoles. Arguments: user (Discord member); role (Discord role).
- **`/role temporary <user> <reason>`** — Assign the configured temporary role. Permission: ManageRoles. Arguments: user (Discord member); reason (Reason).
- **`/setnick <user> <nickname>`** — Set a member’s server nickname. Permission: ManageNicknames. Arguments: user (Discord member); nickname (New nickname).
- **`/ignore list`** — Show existing command restrictions. Permission: ManageGuild.
- **`/ignore role <role>`** — Toggle command access for a role. Permission: ManageGuild. Arguments: role (Discord role).
- **`/ignore channel <channel>`** — Toggle command access for a channel. Permission: ManageGuild. Arguments: channel (Discord channel).
- **`/ignore user <user>`** — Toggle command access for a user. Permission: ManageGuild. Arguments: user (Discord member).
- **`/announce <channel> <type> <message>`** — Send a plain announcement or a saved message template. Permission: ManageGuild. Arguments: channel (Discord channel); type (Message format; choices plain, template); message (Message text or saved template name).

## Statistics

- **`/stats server <type>`** — View server activity over the last week. Permission: Any member. Arguments: type (Activity type; choices vc, text).
- **`/stats member <type> [user]`** — View a member’s activity over the last week. Permission: Any member. Arguments: type (Activity type; choices vc, text); user (Discord member).

## Information

- **`/info server`** — View server statistics. Permission: Any member.
- **`/info user [user]`** — View member information. Permission: Any member. Arguments: user (Discord member).
- **`/info role <role>`** — View role permissions. Permission: Any member. Arguments: role (Discord role).
- **`/info channel`** — View channel details. Permission: Any member.
- **`/info nexus`** — View Nexus process uptime. Permission: Any member.
- **`/info server-tag`** — Refresh your server tag reward. Permission: Any member.
- **`/avater [user]`** — Display a member’s Discord avatar. Permission: Any member. Arguments: user (Discord member).
- **`/emoji add <name> <image>`** — Upload a new server emoji. Permission: ManageEmojisAndStickers, ManageGuildExpressions. Arguments: name (Asset name); image (Discord image attachment).
- **`/emoji image <id>`** — Display a server emoji image. Permission: Any member. Arguments: id (Asset ID).
- **`/emoji rename <id> <name>`** — Rename a server emoji. Permission: ManageEmojisAndStickers, ManageGuildExpressions. Arguments: id (Asset ID); name (New name).
- **`/emoji remove <id>`** — Delete a server emoji. Permission: ManageEmojisAndStickers, ManageGuildExpressions. Arguments: id (Asset ID).
- **`/emoji steal <emoji> <name>`** — Import a custom Discord emoji from its markup. Permission: ManageEmojisAndStickers, ManageGuildExpressions. Arguments: emoji (Custom emoji markup); name (New emoji name).
- **`/sticker add <name> <image>`** — Upload a new server sticker. Permission: ManageEmojisAndStickers, ManageGuildExpressions. Arguments: name (Asset name); image (Discord image attachment).
- **`/sticker image <id>`** — Display a server sticker image. Permission: Any member. Arguments: id (Asset ID).
- **`/sticker rename <id> <name>`** — Rename a server sticker. Permission: ManageEmojisAndStickers, ManageGuildExpressions. Arguments: id (Asset ID); name (New name).
- **`/sticker remove <id>`** — Delete a server sticker. Permission: ManageEmojisAndStickers, ManageGuildExpressions. Arguments: id (Asset ID).

## Images

- **`/image art`** — Discover art images. Permission: Any member.
- **`/image space`** — Discover space images. Permission: Any member.
- **`/image food`** — Discover food images. Permission: Any member.
- **`/image tech`** — Discover tech images. Permission: Any member.
- **`/image nature`** — Discover nature images. Permission: Any member.
- **`/image anime`** — Discover anime images. Permission: Any member.
- **`/animal cat`** — Get a random cat picture. Permission: Any member.
- **`/animal dog`** — Get a random dog picture. Permission: Any member.
- **`/animal panda`** — Get a random panda picture. Permission: Any member.
- **`/animal bird`** — Get a random bird picture. Permission: Any member.
- **`/animal fox`** — Get a random fox picture. Permission: Any member.
- **`/animal aww`** — Get a random aww picture. Permission: Any member.
- **`/animal capybara`** — Get a random capybara picture. Permission: Any member.
- **`/animal insect`** — Get a random insect picture. Permission: Any member.

## Social

- **`/interect kiss [user]`** — Share a playful kiss reaction. Permission: Any member. Arguments: user (Discord member).
- **`/interect hug [user]`** — Share a playful hug reaction. Permission: Any member. Arguments: user (Discord member).
- **`/interect baka [user]`** — Share a playful baka reaction. Permission: Any member. Arguments: user (Discord member).
- **`/interect bang [user]`** — Share a playful bang reaction. Permission: Any member. Arguments: user (Discord member).
- **`/interect blush [user]`** — Share a playful blush reaction. Permission: Any member. Arguments: user (Discord member).
- **`/interect cry [user]`** — Share a playful cry reaction. Permission: Any member. Arguments: user (Discord member).
- **`/interect greet [user]`** — Share a playful greet reaction. Permission: Any member. Arguments: user (Discord member).
- **`/interect slap [user]`** — Share a playful slap reaction. Permission: Any member. Arguments: user (Discord member).
- **`/interect punch [user]`** — Share a playful punch reaction. Permission: Any member. Arguments: user (Discord member).
- **`/interect wasted [user]`** — Share a playful wasted reaction. Permission: Any member. Arguments: user (Discord member).
- **`/interect insult [user]`** — Share a playful insult reaction. Permission: Any member. Arguments: user (Discord member).
- **`/interect dance [user]`** — Share a playful dance reaction. Permission: Any member. Arguments: user (Discord member).
- **`/interect stare [user]`** — Share a playful stare reaction. Permission: Any member. Arguments: user (Discord member).
- **`/social fun social <action> <user>`** — Send a friendly action. Permission: Any member. Arguments: action (Choose action; choices hug, pat, high-five, wave, cheer, poke, dance, cuddle); user (Discord member).
- **`/social fun rep <user>`** — Give an appreciation point. Permission: Any member. Arguments: user (Discord member).
- **`/social fun profile [user]`** — View community reputation. Permission: Any member. Arguments: user (Discord member).
- **`/social bonds preferences <allow>`** — Set your social consent. Permission: Any member. Arguments: allow (Allow requests and friendly actions).
- **`/social bonds request <user>`** — Request a community bond. Permission: Any member. Arguments: user (Discord member).
- **`/social bonds accept <id>`** — Accept a request. Permission: Any member. Arguments: id (Request ID).
- **`/social bonds decline <id>`** — Decline a request. Permission: Any member. Arguments: id (Request ID).
- **`/social bonds status`** — View your bond. Permission: Any member.
- **`/social bonds end`** — End your bond. Permission: Any member.
- **`/social view`** — View your active community bond. Permission: Any member.
- **`/social stats`** — View your active community bond and preference. Permission: Any member.
- **`/social letter <user> <message>`** — Send a friendly note to an opted-in member. Permission: Any member. Arguments: user (Discord member); message (Letter text).
- **`/social propose <user>`** — Request a mutual community bond. Permission: Any member. Arguments: user (Discord member).

## Invites

- **`/invite count [user]`** — View member invite statistics. Permission: Any member. Arguments: user (Discord member).
- **`/invite view`** — List active invites and inviter information. Permission: ManageGuild.
- **`/invite leaderboard`** — Rank members by valid retained referrals. Permission: Any member.
- **`/invite vanity`** — View the server vanity invite usage. Permission: ManageGuild.
- **`/invite oauth2`** — View recent bot authorization audit events. Permission: ViewAuditLog.

Examples: `/riddle`, `/hangman`, `/arcade game:snake`, `/server manage tempban user:@Member minutes:30 reason:Repeated abuse`, `/fun content kind:dadjoke`, `/pets view`.

## Command names moved in version 8.0

Discord permits 100 slash-command roots per application. Where a root has nested commands, Discord requires a subcommand. Examples: /ban add, /lock channel, /warn add, /timeout add, /timeout mute, /timeout unmute, /timeout untimeout, /meme random, /coinflip play, /colour show. Less common entertainment actions use /fun (including wanted, mixname, rate, ship, kill, complaint, praise, quote, lovecalc and pickteam). Bank actions use /bank; old custom commands use /trigger custom, temporary roles use /role temporary and server tag refresh uses /info server-tag. Companion commands use /pets. No fishing or hunting entry point remains. Historical configurations continue to be retained.

## Discord context menus

- **NEXUS User Profile** (user menu): private account summary; any member when enabled.
- **NEXUS Save Bookmark** (message menu): private bookmark of accessible message; requires View Channel and Read Message History.
Both use the configurable server command cooldown and context-menu module controls.
