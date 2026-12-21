# Dialogue of the game's named characters

Every line a **named character** says in the game, as it stands in Studio, so their game voice can be compared with the novels ([characters.md](characters.md)) and with later rewrites. Gathered from both places on **2026-12-19**, with every character's in-game names and titles.

- Lines are copied **word for word**, typos and all. That way a fix shows up as a change.
- **Who wrote it:**
  - **Lukas**: your own lines.
  - **Lukas, sharpened**: yours, lightly edited by Claude.
  - **Placeholder**: the code marks it as a stand-in.
  - **Claude draft**: written by Claude in the character's voice, to be rewritten.
  - **—**: the code doesn't say.
- *Where* is the script or module holding the line, so it's easy to find and edit.
- Generic speakers (Brigands, Cleansers) are at the end.

> Keep this up to date: when a line changes in Studio, change it here and add a CHANGELOG line, so the old wording stays in git history.

## Names and titles
Every name and title the game shows or speaks for each character, since they hint at who they are. *Where* is where the player sees it.

| Character | Names and titles in the game | Where |
|---|---|---|
| The Chastity | **The Chastity** · **Elizabeth** (only Danial says it) · **Mistress** (the Cleansers' word for her) | Boss bar, dialogue speaker · Danial's lines · Cleansers' line |
| Danial | **Danial** · **Inquisitor** (Soul title; "a passing Inquisitor" in his talk) | Dialogue speaker, Talk prompt, Soul card |
| The Embracer | **The Embracer** (the rig's name; never shown in the scene). Also the PVP side **Embracers**, and the charm **Embracer's Contract** | Class selection scene (Lobby) |
| Benesh | **Benesh** when he teaches · **Charm Seller** on his Talk prompt and shop line | Dialogue speaker, Talk prompt |
| Abigail | **Abigail** | Dialogue speaker, Talk prompt |
| Donald | **Donald** | Dialogue speaker, Talk prompt |
| Ross | **Ross** (speaker) · **Merchant** (Talk prompt) · model named "Ross (Merchant)" | Dialogue speaker, Talk prompt |
| Finn | **Craftsman** only. "Finn" is the model's name and is never shown | Dialogue speaker, Talk prompt |
| Garrison | **Garrison** | Dialogue speaker, Talk prompt |
| Navat members | **Seedling** (what the Navats call their own) · the side **Navats** | Dialogue speaker, Talk prompt, PVP |
| Raam | **Raam**, *Opressed* | Soul card, Character Page |
| Fahlon | **Fahlon**, *Lost Ruler* | same |
| Luther | **Luther**, *Champion of Vonrow* | same |
| Bella | **Bella**, *Substance Fanatic* | same |
| Zumin | **Zumin**, *Depths Delver* | same |
| Roran | **Roran**, *Entrepreneur* | same |
| Ziel | **Ziel**, *Gifted Sinner* | same |
| Danial (Soul) | **Danial**, *Inquisitor* | same |
| Hayut | **Hayut**, *Ancient Conduit* (dev Soul) | same |
| Authan | **Authan**, no title (shows the "Personal" tag instead) | same |
| The player | **wanderer** (what NPCs call you) · a **vessel** for a Soul ("VESSEL STOLEN" when a Host takes yours) · "the so called gods chosen" in the Chastity's entrance · "a merged essence of two" | Dialogue, death screen |

Other boss names on the boss bar: **The Rehem**, **Abominable Akavish**.

## The Chastity (Elizabeth, "Mistress")
Novel: not in [characters.md](characters.md). Danial calls her **Elizabeth**.

**Entrance cinematic** (subtitles, Session `ReplicatedStorage.ChastityEntranceScene`, `LINES` by animation frame). Who wrote it: —

| Frame | Line |
|---|---|
| 115 | Is this the limits of the so called gods chosen? |
| 319 | Pathetic |
| 777 | It takes as little as just this |

**After the entrance, before the fight** (dialogue box, Session `EncounterControllers.TheChastity`, `LINES`). Who wrote it: —

| When | Speaker | Line |
|---|---|---|
| Opening | The Chastity | You all represent the holy capital you know? |
| Opening | Cleansers | Mistress... |
| Opening | The Chastity | What a waste of resources |
| Someone walked toward her (frozen) | The Chastity | Halt |
| Everyone stood still | The Chastity | And just what are you supposed to be? |
| Both ways (the Cleansers run off) | The Chastity | You set of embarrassments, out of my sight this instant |
| Closing | The Chastity | How vile. I've never seen anything more impure |
| Closing | The Chastity | A merged essence of two cant be explained anything less than disgusting |
| Closing | The Chastity | Be honoured, I shall cleanse you at once |

**Phase two, her shield breaks** (Session `ChastityAI`, `PHASE_TWO.breakLine`). Lukas.

> Wretched beast! Your salvation will be far from painless!

**Defeat cinematic** (subtitles, Session `ReplicatedStorage.ChastityEndingScene`, `LINES`). Lukas. *Plural* replaces the line when more than one player is watching.

| Frame | Speaker | Line | Plural |
|---|---|---|---|
| 12 | The Chastity | Truly impure. | |
| 84 | The Chastity | There's no saving you. | There's no saving any of you. |
| 180 | The Chastity | Even if my mercy could not reach you... | Even if my mercy could not reach any of you... |
| 324 | The Chastity | Fret not. | |
| 384 | The Chastity | For Ishdam's mercy knows no bounds. | |
| 648 | Danial | That's enough, Elizabeth. | |
| 816 | The Chastity | What? | |
| 900 | The Chastity | Why can I not- | |
| 1032 | The Chastity | Ah!? | |
| 1104 | Danial | They are friends, not foes. | |
| 1206 | The Chastity | Release me at once! | |

**Ending talk with Danial**: her lines are in Danial's banter below.

## Danial, *Inquisitor*
Novel: Inquisitor of the Church ([characters.md](characters.md#daat-rav), young Danial under *Inquisitor's Descent*). Game Soul: [characters/danial.md](../characters/danial.md). Speaks in the Chastity's defeat cinematic (above), and:

**Ending talk** (holding the Chastity; Session `ReplicatedStorage.ChastityEnding`, `TALK`). Lukas, sharpened.

| Part | Speaker | Line |
|---|---|---|
| Banter | The Chastity | Unhand me, you lowly, bottom-licking mutt! |
| Banter | Danial | Don't be like that, Elizabeth. We're old friends, you and I. |
| Banter | The Chastity | You will address me with respect! |
| Banter | Danial | Ah, wanderer. No need to fear her anymore. |
| Banter | The Chastity | Ugh! |
| Question (first time) | Danial | You look puzzled. Or am I wrong? |
| Question (again) | Danial | Anything else on your mind, wanderer? |
| *Who are you?* | Danial | I'm but a passing Inquisitor. Sounds frightening, I know... |
| | Danial | But I promise I'm harmless, so long as I'm given no reason to be otherwise. |
| *Thanks for the help.* | Danial | Don't mention it! Give my kindest regards to the Author in return, will you? |
| *Nothing.* (ends) | Danial | Then you have my gratitude for clearing the dangers in our stead. Blessings upon you, friend. |

**Navat Safe Haven craftsman** (PVP; Session `Workspace.NavatSafeHaven.Danial(CraftsMan)`, `Greeting` attribute). Who wrote it: —

> Ah, I see it has come to that. Let me offer my aid

## The Embracer
Novel: not in [characters.md](characters.md). **Class selection scene** (first join, Lobby). The subtitles come from the Moon file `ServerStorage.MoonAnimator2Saves.ClassSelectionScene` (Text track, 60 fps), so re-save in Moon to change them. He is the scene's only speaker. Who wrote it: —

| Frame | Line |
|---|---|
| 244 | You seem like you're in a bind |
| 714 | You don’t want to die just yet, right? |
| 926 | Well, you're not the only one with regrets |
| 1171 | Sharing desires is the first step of a fruitful path |
| 1391 | Surely you'll get along just fine |

## Benesh, the *Charm Seller*
Novel: Chamorian, last son of the Yosher chieftain ([characters.md](characters.md#the-vassals-of-delilah-main-party)). In game: the Safe Haven charm seller and the trainer of Fearless Challenge ([systems/professions.md](../systems/professions.md)).

| When | Shown as | Line | Who wrote it | Where |
|---|---|---|---|---|
| Talk (no lesson to offer) | Charm Seller | Look at my shop? | — | Session `SafeEventProps.BeneshCharmSeller.CharmSellerScript` |
| Offers his lesson | Benesh | (Benesh sees your fighting style is close to his own and offers to teach you, for a price) | Placeholder | Session `ProfessionDefinitions` (`lines`) |
| Teaches you | Benesh | (Benesh, pleased, teaches you) | Placeholder | same |
| You decline | Benesh | (Benesh shrugs it off) | Placeholder | same |
| Not enough Silver | Benesh | (Benesh: you can't afford it yet) | Placeholder | same |
| No room left | Benesh | (Benesh: you've already learned all you can hold) | Placeholder | same |

## Abigail
Trainer (fight event, then Sword lessons). Session `ReplicatedStorage.ProfessionDefinitions` (`lines`). All placeholders.

| When | Line |
|---|---|
| Greeting | (Abigail nods at you, wanderer) |
| After you help her | (Abigail thanks you for the help, wanderer) |
| Offer | (Abigail sees your fighting style is close to her own and offers to teach you, for a price) |
| Teaches you | (Abigail teaches you) |
| You decline | (Abigail lets it be) |
| Not enough Silver | (Abigail: you can't afford it yet) |
| No room left | (Abigail: you've already learned all you can hold) |

## Donald
Trainer (fight event, then dagger lessons). Session `ReplicatedStorage.ProfessionDefinitions` (`lines`). All placeholders.

| When | Line |
|---|---|
| Greeting | (Donald nods at you, wanderer) |
| After you help him | (Donald thanks you for the help, wanderer) |
| Offer | (Donald sees your fighting style is close to his own and offers to teach you, for a price) |
| Teaches you | (Donald teaches you) |
| You decline | (Donald lets it be) |
| Not enough Silver | (Donald: you can't afford it yet) |
| No room left | (Donald: you've already learned all you can hold) |

## Ross, the *Merchant*
The merchant (Safe Haven). Session `SafeEventProps.RossMerchant.RossMerchantScript`. Who wrote it: —

> What can I get for you?

## Finn, the *Craftsman*
The Safe Haven craftsman. Session `ServerScriptService.CraftsmanNPCScript` (`GREETING`, `NOTHING_TO_CRAFT`), shown as "Craftsman". Who wrote it: —

| When | Line |
|---|---|
| Talk | Got materials? I'll put them together for you, for half the usual price. |
| Nothing to craft (only if the game has no recipes) | I've got nothing I can make for you right now. |

## Garrison
Session `ReplicatedStorage.NPCDefinitions`. Who wrote it: —

| Speaker | Line |
|---|---|
| Garrison | Good luck. |
| *(you)* | Thanks |
| *(you)* | Anything else I can take with me then luck? |
| Garrison | No. |

## Seedling (Navat members)
What the Navats call their own members. PVP. Who wrote it: —

| When | Line | Where |
|---|---|---|
| At the Navats' entrance | Eliminate those who follow the false prophet. | Session `NPCDefinitions` (`NavatMemberEntrance`) |
| Navat Safe Haven craftsman | His holiness aids you for your effort. | Session `Workspace.NavatSafeHaven.NavatMember(CraftsMan)`, `Greeting` attribute |

## The playable Souls
Profiles: [characters/](../characters/README.md). Three kinds of lines:

- **Quotes**: said when you switch to the Soul on the Character Page (Lobby `CharacterPageController`, `CLASS_QUOTES`). The rare line comes 1 in 10 times. Lukas.
- **Path cleared**: your own Soul's comment **to you** when a path falls quiet (Session `ReplicatedStorage.SoulRemarks`). The Souls live inside their players and don't talk to each other, so only you see your Soul's line, as a **Soul whisper** (the same voice as the side-path hints below). Changed 2026-12-21: it used to be a card, and the lines praising a teammate were removed. Claude draft. Luther's are neutral placeholders because his voice is his owner's to write. A Soul with no lines of its own (Hayut, Danial) uses the default: "It's quiet now." · "That's the last of them."
- **Whispers**: hints from your equipped Soul (Session `ReplicatedStorage.SoulWhisperLines`). Every Soul says the same words until `PER_SOUL` gives one its own. Who wrote it: —

### Raam, *Opressed*
| Kind | Line |
|---|---|
| Quote | Don't regret this now |
| Quote (rare) | If I were stronger, my son wouldn't had to hold my corpse after my pathetic loss. Don't waste my will as I had |
| Path cleared | Still standing. That will have to do. · The chains held. Barely. · Quiet again. |

### Fahlon, *Lost Ruler*
| Kind | Line |
|---|---|
| Quote | And I am serving you? |
| Quote (rare) | Just how long have I been away? Lead me to my country |
| Path cleared | A clean ending. As it should be. · Not one arrow wasted. · They never stood a chance. |

### Luther, *Champion of Vonrow*
| Kind | Line |
|---|---|
| Quote | finally, i've been itching for a fight |
| Quote (rare) | you ever heard of the legendary champion of Vonrow?. You know, the one with 7 wives. no? I see, so you were born yesterday huh?. |
| Path cleared | It's done. · That's the last of them. |

### Bella, *Substance Fanatic*
| Kind | Line |
|---|---|
| Quote | You feel nice inside |
| Quote (rare) | I wonder if his holiness misses me, there is quite no one like me after all |
| Path cleared | Hm. They didn't last long. · Delightful results. · Such fragile things. |

### Zumin, *Depths Delver*
| Kind | Line |
|---|---|
| Quote | *(none yet)* |
| Path cleared | Took it all. Gave it back. · Nothing left standing but me. · Breathe. |

### Roran, *Entrepreneur*
Novel: Roran Keller, "the Baron" of the South Gate ([characters.md](characters.md#daat-rav)).

| Kind | Line |
|---|---|
| Quote | *(none yet)* |
| Path cleared | Account settled. · A fair close. · Terms met. |

### Ziel, *Gifted Sinner*
| Kind | Line |
|---|---|
| Quote | *(none yet)* |
| Path cleared | Quiet, at last. · Forgive them. They knew no better. · May they rest. |

### Authan (no title, *Personal*)
| Kind | Line |
|---|---|
| Quote | *(none yet)* |
| Path cleared | Onward. · It's over. |

### Danial (*Inquisitor*) and Hayut (*Ancient Conduit*), as Souls
No quotes, own path-cleared lines (they use the default) or own whispers yet.

### Whispers (every Soul)
| When | Line |
|---|---|
| Entering a Rejuvenating Field whose cave isn't cleared | I feel a formidable presence in the cave. |
| The Wyvern dies | Well fought. You seem like you could use a sip, the lake seems clean enough. |
| First sight of the Abominable Akavish | Good luck with that. |
| The Abominable Akavish dies | Wash yourself, you've earned it. |
| PVP lanes: first to the team's waiting room | Don't continue alone. Wait for your allies. |

### The first-join tutorial (Inbetween), every Soul
The player's own Soul, in whispers. *Where:* Inbetween, `ReplicatedStorage.TutorialDefinitions` (`LINES`, `LESSONS`). From Lukas's rough lines (2026-12-21); "Lukas, sharpened" = grammar lightly fixed.

| When | Line | Who wrote it |
|---|---|---|
| Waking up | Sleep well? | Lukas |
| | I'm aware your life has been anything but grand. That's no excuse to give in. | Lukas, sharpened |
| Walking toward the tree (before halfway) | I'm sick of this place. With this second chance, it's the last place I want to see. | Lukas, sharpened |
| | Do your eyes deceive me? In my endless, waking hell, there's never been anything as vibrant as that tree... | Lukas, sharpened |
| | *(pause)* Go to it. | Lukas |
| Reminder while walking | The tree. Go to it. | Claude draft |
| Halfway: the black echoes rise behind them | Seems my instincts were right. We're not the only ones interested in that tree. | Lukas, sharpened |
| Conjuring the weapon | You may not be as skilled as me, so compensate with the best weapon you can think of. | Lukas |
| The weapon appears | Not bad at all. You've got taste. | Lukas |
| Lessons in the echo fight (the bracket is the game naming the key, not the Soul) | Strike them down. (Left click) · That weapon has a trick of its own. Use it. (F) · Borrow something of mine. (E) · And another. (Q) · Now everything I have, all at once. (R) | Claude draft |
| Echoes still alive | Finish them. | Claude draft |
| Echoes dead | Impressive. I'd say you've got the hang of a fourth of my capabilities. | Lukas, sharpened |
| | *(pause)* I misjudged you. | Lukas |
| Reminder at the tree | The fruit. Take it. | Claude draft |
| Taking the fruit | This feeling... How I've longed for it. | Lukas |
| Waste Walker has formed and stands | That's... | Lukas |
| Dodge lesson (frozen at the top of his stomp) | Move out of the way! (Right click twice) | Lukas |
| Dodge reminder | Move! (Right click twice) | Claude draft |
| After the first dodge | They usually never attack. | Lukas |
| As his core starts charging | It's sensing you don't belong here anymore. Be careful. | Lukas, sharpened |
| After his core blows: on black, shaking violently (not the Soul's whisper; whose voice is unsaid) | COME HOME | Lukas |
| End text after winning | *Placeholder* | Placeholder |

## Generic speakers (not named)
For completeness, since they share scenes with the named ones.

**Brigands** (Session `EncounterControllers`). The code says these are placeholders.

| Event | When | Line |
|---|---|---|
| Ambush (`BrigandAmbush`) | Opening | Well, look who's come down our road... Are you lost, wanderer? |
| | *(you)* | Just passing through. · Leave |
| | You go on | Passing through? Sure, sure... there's just the small matter of the toll. Our friend behind you collects. |
| | You leave | Leaving already? Shame. Get 'em, lads! |
| | A Dohv crashes in | A Dohv?! Blasted forest -- you brought it here! Cut them down, lads! |
| Host takeover (`BrigandHost`) | Worried brigand | Wanderer... you know anything about sickness? My mate's not been right since we cut through those red roots. Won't eat, won't talk. Just stares. |
| | His friend turns | Hey... what's wrong with your face? Stay back -- get away from me! |
| | A Dohv crashes in | Wh-- a Dohv?! Run! ...Wait. Why aren't you running? Why are you smiling? |
| | They run to the Cleansers | Cleansers! Please -- it's my mate, he's not right, the red roots got him! Help us! |

**Cleansers**:
- "Mistress..." in the Chastity's opening (above).
- Their lines when you talk to survivors are still stand-ins (Session `CleanserAI`, `LORE`): "(lore line -- the gauntleted Cleanser)", "(lore line -- the SilverFlash Cleanser)", "(lore line -- the spellcaster Cleanser)".

**PVP Vanguard call** (the team's cry, not a person's; Session `PVPLaneSettings.callLines`): Embracers "I need help!", Navats "Return to me at once!".
