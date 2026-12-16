# Enemies & encounters

Data: `ReplicatedStorage.EnemyDefinitions` (HP, base damage, EXP, stagger, resistances). Each attack deals a **share of the enemy's base PhysicalDamage**, so scaling one number scales every move. Templates: `ReplicatedStorage.Enemies`. AIs: `ServerScriptService.*AI` or the enemy's own scripts.

## Scaling
- **Enemy level** is assigned at spawn from run progress (see [run-structure](../systems/run-structure.md)): Lv 1 for paths 0-9, then 20, 40, 60, 80, 100 (every 10 paths). EXP scales +25% per level.
- **Story vs PVP** (per Lukas 2026-12-07, `EnemyDefinitions.STORY_SCALING`). In Story the PvE is the game, so enemies grow mostly in **health**: player damage outgrows enemy health many times over (a level-20 Raam's class damage points are x52 his base, x1.76 ability power, plus charms), which made mid-game fights quick wipes. PVP (and Custom Match) keeps the old curve, where enemies are mostly a resource.

| | Story | PVP |
|---|---|---|
| Health per level | **+15%** | +5% |
| Damage per level | **+2%** (tankier enemies that also one-shot felt unfair) | +5% |
| **Every enemy hit** (`damageScale`, 2026-12-16) | **x0.75**: fights last longer through tactics, not damage | x1 |
| Health per extra party member | **+50%** | +10% |
| Damage per extra party member | **+5%** | +10% |
| **Bosses** (Rehem, Wyvern, Abominable Akavish, The Chastity) | health keeps the old +5% / +10%; damage on Story's curve | same as everyone |
| **Normal enemies vs bosses** | never above **80% of the weakest boss of their own stage** at the same level and party size (`normalCapShareOfBoss`, `stages`). First half (Brigands, Zev, Dohv, Totems, Akavish) vs the Wyvern / Rehem; second stage (Deceased, Host, Sufferer, Corrupted Dohv) vs the Abominable Akavish / The Chastity. An enemy in no stage is measured against every boss. | (already below) |

| Enemy tier | Story health | Story boss health | Story damage (before x0.75) | PVP (both) |
|---|---|---|---|---|
| Lv 1 (paths 0-9) | x1 | x1 | x1 | x1 |
| Lv 20 (10-19) | x3.85 | x1.95 | x1.38 | x1.95 |
| Lv 40 (20-29) | x6.85 | x2.95 | x1.78 | x2.95 |
| Lv 60 (30-39) | x9.85 | x3.95 | x2.18 | x3.95 |
| Lv 80 (40-49) | x12.85 | x4.95 | x2.58 | x4.95 |
| Lv 100 (50+) | x15.85 | x5.95 | x2.98 | x5.95 |

Along the run (Story, solo): the toughest normal enemy rises at every tier and jumps when the second stage starts:

| Where | Enemy level | Toughest normal | Its stage's bosses |
|---|---|---|---|
| Paths 0-9 | 1 | Dohv 450 | Wyvern 1,500 / Rehem 2,500 |
| Paths 10-19 | 20 | Dohv 1,732 | Wyvern 2,925 / Rehem 4,875 |
| Paths 20-26 | 40 | Dohv 3,082 | Wyvern 4,425 / Rehem 7,375 |
| Second stage, to path 29 | 40 | Sufferer 5,664 | Abominable Akavish 7,080 / The Chastity 14,750 |
| Paths 30-39 | 60 | Sufferer 7,584 | 9,480 / 19,750 |
| Paths 40-49 | 80 | Sufferer 9,504 | 11,880 / 24,750 |
| Paths 50+ | 100 | Sufferer 11,424 | 14,280 / 29,750 |

The cap mostly holds back the biggest one of a stage (in a group of 4 the Heavy Brigand and Corrupted Dohv reach it too); smaller enemies keep the full Story health. Health is worked out in `EnemyDefinitions.GetSpawnHealth`. Bosses keep their old health (Rehem at Lv 40: 7,375 solo / 9,587 with 4; The Chastity at Lv 100: 29,750 / 38,675) but now hit softer in Story. Silver drops are shared in full. Hosts (no level) still get the party health share.
- **Tactics (Story only, per Lukas 2026-12-16, Deepwoken-style).** Fights are meant to be harder because enemies fight smarter, not because they hit harder. `ServerScriptService.EnemyTactics`, numbers in `ReplicatedStorage.EnemyTacticsSettings` (all PLACEHOLDER).
  - **Attack turns:** at most **2 enemies attack the same player at once**. The rest keep circling and holding until one finishes its attack (`TryTakeTurn` / `Release`; Zev and Dohv just hold the turn for `turnHold`). Rival stand-ins (trainer fights) count as targets too.
  - **Reactive evade:** when a player commits to an attack (M1 swing, an ability cast, a weapon skill F) an enemy roughly in front of them and within reach (M1 9, ability/skill 16 studs) may sidestep it after a 0.05–0.12 s reaction: a sideways-and-back step with 0.35 s of i-frames (`EvadeUntil`, checked in `PlayerDamageReduction`) and the lavender dodge flash. A failed roll waits 1 s before the next roll.
  - **Punish window:** an enemy mid-attack (holding its turn, `ActiveAttack`, `AttackLocked`), stunned, Dormant or anchored never evades.

| Enemy | Evade chance | Cooldown | Step |
|---|---|---|---|
| Light Brigand (both) | 30% (plus its on-hit 25% dodge) | 3 s | 11 studs |
| Medium Brigand | 25% | 4 s | 10 studs |
| Heavy Brigand | none (guard planned) | | |
| Zev | 30% | 3.5 s | 12 studs |
| Dohv / Corrupted Dohv | 15% | 5 s | 10 studs |

  - Planned next: clearer tells, punish windows after big moves, the Heavy Brigand's guard; then the second stage and bosses.
- **Swing trails (per Lukas 2026-12-16):** Brigands' knives and swords and the trainers' weapons leave a worn-steel trail on each swing (from the lunge into the hit, through the hit window; the Medium Brigand's thrust through its dash; Abigail's thrust for everyone who uses it). `ServerScriptService.WeaponTrail.Flash(character, duration, delay)` builds the trail once on blade parts named in `ReplicatedStorage.WeaponTrailSettings.blades` and also flashes a carried weapon model's own Trail (Donald's Dagger).
- **Resistances** use the same points as players (`points / (points + 1000)`). They aren't level-scaled.
  - First half (up to and including the Rehem) stays low. The second stage is tougher.
  - Families: Brigands wear armour (strong vs physical, weak vs magic). Beasts have hide (mild both ways). The Infected carry the ill tree's essence (soft to steel, resistant to magic).
- **Aggro:** an enemy locks onto the nearest player. Whoever lands **5 hits first** (hit count, not damage) takes its aggro, then counts reset. Roaring enemies roar once per fight.
- **Stagger on players:** small things chip; armed humans hit solidly; anything bigger than a player can break you. **BREAK** = one-hit stagger regardless of your health.

## First half: the North Forest
| Enemy | HP | Base dmg | EXP | MaxStagger | Res (phys/mag) | Stagger dealt | Moves / notes |
|---|---|---|---|---|---|---|---|
| **Brigand (Light)** | 120 | 60 | 20 | 1 (0.5 s stagger) | 50 / 10 | Slash 3, Grab 4 | Dagger slashes (10/60, 8/60). **Grab** (full base) with a GrabTelegraph flash. The lightest, fastest Brigand. |
| **Brigand (Medium)** | 180 | 80 | 30 | 3 | 100 / 25 | 6 | Sword. No real attacks yet. |
| **Brigand (Heavy)** | 280 | 100 | 45 | 5 | 175 / 40 | 9 | Big two-handed sword: swings 24, spin 60. |
| **Zev** | 100 | 80 | 15 | 1 | 40 / 10 | 5 | A lean beast with quick bites. Comes in packs. |
| **Dohv** | 450 | 200 | 60 | 10 | 125 / 75 | 10; Attack3 14; Attack4 **BREAK** | A huge-headed beast. Swing 20%, bite 30%, combo 20%, and a finisher (outer 20% / inner 60%) that knocks you down (**Imbalance** + blur + flash). Roars. |
| **Imbedded Tree Totem** | 90 | 60 | 20 | 2 | 150 / 0 | 2 | Rises at a platform edge when you come near and stays stuck at that tree, shooting fast thorns (120 studs/s, 15/60 each). |
| **Akavish** | 80 | 60 | 15 | 1 | 25 / 0 | 3 | A spider. The bite (15/60) adds **Sick**: the bite's final damage ×3 more over 20 s. Swarms in caves. |

### Bosses (first half)
| Boss | HP | Base dmg | EXP | MaxStagger | Res | Notes |
|---|---|---|---|---|---|---|
| **Wyvern** | 1500 | 150 | 150 | 25 | 200 / 125 | Wyvern Nest boss. Rests until approached or hit, then howls. **Peck** (30%), **Wing Swipe** (40%, knockdown, stagger 16), **Special**: a talon grab that carries you into the air and drops you (grab 20% + landing 50%; BREAK). If the grab misses, it doesn't take off. |
| **The Rehem** | 2500 | 200 | 250 | never | 200 / 200 | **The first half's "graduation boss"**, meant to be its only real challenge. Lives in SecondHalfBossPath(TheRehem). It sleeps until the party crosses in, then a cutscene plays. **HeadSlam** (inner/outer ring, BREAK), **HeadRam** (surging ram with a big flank zone; always chosen when you're too close; stagger 16), **HeadSlamAndTail** (front-left slam, then a tail sweep hitting everyone within range, BREAK). Its **body is lethal** on every hit moment. Every hit knocks you down unless dodged. Bite 50/200, tail 35/200. It has a boss health bar. |

## Second stage: the corrupted grounds (Infected)
Corrupted enemies (Deceased, Host, Sufferer, Dohv(Corrupted), Abominable Akavish) **walk through the Corrupted Roots** (collision groups `CorruptedEnemies` / `CorruptedRoots`, `CorruptedEnemyCollision`), so they don't get stuck in them. Players still collide with the roots.

| Enemy | HP | Base dmg | EXP | MaxStagger | Res | Notes |
|---|---|---|---|---|---|---|
| **Deceased** | 70 | 50 | 12 | 2 | 0 / 150 | The dead, used as vessels by the roots. 5 looks. They crawl out of the **Corrupted Roots** 4–7 at a time. Each rises with a random weapon (a Brigand weapon or a 1★ GreatAxe/StraightSword/Dagger, maroon-styled) and uses its animations. Strike 12/50. Every landed hit fills **Infestation**. Stagger 4 (7 with heavy weapons). |
| **Host** | 220 | 70 | 0 | 4 | 100 / 250 | A turned person: a player whose Infestation filled, or a Brigand turned in the BrigandHost event. **Quick Thrust**. **Invading Grab**: on a hit you're held and stabbed 3 times, with big Infestation each. **Retaliation**: after several hits in a short window it strikes all around (stagger 12). Killing a turned teammate gives nothing. |
| **Sufferer** | 1200 | 220 | 90 | 12 | 250 / 150 | The second stage's mid powerhouse, "its Dohv", but far more lethal. **Hand Slam** (9–16 studs; a 7-stud blast where the palm lands, BREAK; no ground marker). **Arm Swing** (150°, 13 studs, knockback; 35% chance to chain into Hand Slam). **Scream** (an AoE that ticks damage; Dazes anyone close at the start). Fights players *and* Cleansers. Placeholder AI. |
| **Dohv (Corrupted)** | 550 | 200 | 80 | 10 | 75 / 175 | The second stage's Dohv: same beast, scripts, moves and drops, scaled up 20%, but far more aggressive. Charges in like the Dohv but **never howls**, straight into its attack cycle. **No flat cooldown**: after each attack finishes it waits a random **1–3 s**. Its special (Attack4) comes **1 in 3** instead of 1 in 5. **Every landed hit fills Infestation.** Set by model attributes (`SkipHowl`, `AttackGapMin/Max`, `Attack4ChanceDenominator`, `InflictsInfestation`) the Dohv's scripts read. |
| **Abominable Akavish** | 2400 | 230 | 220 | 30 | 225 / 175 | **The second stage's version of the Wyvern.** A giant root-grown spider waiting in RejuvenatingField(Corrupted) by the Corrupted Roots that block the cave. Boss bar. Brain `AbominableAkavishAI`. Same rig as the Akavish, so it uses **the Akavish's Idle, Chase and Bite clips** (scaled; its HipHeight per pose is the Akavish's ×5.1). Waits idling (crouched on the ground), wakes when you come within 55 studs or hit it, then **walks after its target** (18 studs/s) but never further than **70 studs from where it was placed** (it guards the cave); out of reach it walks back and faces you. Moves (no ground markers; the animations are the tell): **Bite + Grab** (its own 3-hit combo, per Lukas: bite 1 (35% + **Sick**) catches the first player it lands on (not a bracing Zumin) and holds them between its scythes at its jaw; bite 2 (20%) and bite 3 (30% + Sick); then it flings them off (Imbalance 0.8 s). A missed bite 1 ends the combo. Timed by the clip's markers Hit1/Grab/Hit2/Hit3/Release. Clip: a **draft** `ServerStorage.AnimationDrafts.AbominableBiteGrab` (also in `RBX_ANIMSAVES`), built on the Akavish bite, to be refined in Moon and uploaded; until `BITE_GRAB_ANIM` is set, Studio plays the draft and the real game uses the plain Akavish bite), **Sweep** (its left or right swing, whichever side the target is on: `75226051503310` / `101134784195536`, hit at f53; 150° in front, 32 studs, 30%), **Slam** (its body slam `102437091281841`: rears up, holds, crashes down at f76 with **the Dohv's body-slam effect** (`GroundImpact`, ×25) and a screen shake; **50%** right under it (`SlamInnerHitbox` 44×16×50), **20%** further out (`SlamHitbox` 84×16×92), both plus **Slow** 2 s). After a swing it **freezes in its swung pose for 0.6 s**. **Hitboxes like the Dohv's**: invisible parts welded to its root (`BiteHitbox` 24×16×26, `Left/RightSwingHitbox` 44×16×44, `SlamInnerHitbox`, `SlamHitbox` 84×16×92; edit them on the template). It picks **at random** among the moves whose box the target is in (bite box → Bite or a swing, swing box → a swing, slam box → Slam), and a move hits whoever is in its box. A stagger or stun during a wind-up cancels the move. All its parts are massless and non-colliding (the Humanoid holds it up), and its root box is invisible, so physics can't shove it around. Its root part was turned to face its head (it faced backwards, so walking would have gone backwards and the shared clips' root motion was reversed). Killing it unlocks the corrupted field's lake. |
| **The Chastity** | 5000 | 250 | 500 | never staggers | 200 / 200 | **The second stage's boss and the North Forest's final boss.** Boss bar. Fight brain `ChastityAI` (no arena or cutscene yet; all numbers placeholders). Animations: Idle `96623766140045` (looped all fight), Descent `127871233443531`. The scripted drop follows its frames: pulled down slowly f0–45, fast f45–57, almost instantly to the floor f57–59; the slam lands on f59. After the animation she stays down playing the Idle. **Airborne**: flies to the arena's middle, 45 studs up, **untouchable** (hidden ForceField + heal-back, no damage numbers, no statuses) and runs **4 arena-wide attacks** picked at random from her airborne set. **Earth Spikes** (anim `137822517770917`, held on its cast pose): for ~4 s, 2 spots every 0.3 s across the arena shake (the Deceased's GroundImpact dust, made bigger; no outline), and 0.8 s later a big earth pillar (the `GroundPike` union, ×1.5–2.2: ~83–122 studs tall) eases up out of each, coloured like the ground under it, no shadows. Anyone standing there is hit for 20% (0.6 s between hits on one player); everyone within 35 studs gets a screen shake. **The pillars stay and are solid**, so the arena slowly fills up (max 70; past that the oldest crumbles). **They all shatter when she descends** (and when she dies). No tracking. **Javelin of God** (anim `116733369778793`; concept: the Moon file "javelin of god" in Unlimited Arts, conjuring updated): she writes the formula with her left hand (gold finger trail), throws her right arm up, and a ball of suctioning air (the Divine Servant's Opharim intake, scaled up) grows above her over 3 s to ~100 studs across. A ring of flames (`JavelinAura`) forms around it, ~50 studs wide, facing straight down at the arena, turning slowly (~45°/s), then it **spasms** for 5 s: flickering fully on/off every frame (slowing over the last stretch) while burning gold → red-orange (smooth on clients: `ChastityVfxClient`) while lances of light (`JavelinLance`) shoot from it to random spots all over the arena, 112 a second. They're spread **evenly over the whole arena** (a shuffled golden-angle pattern of 240 spots, so they don't clump); **every 20th one aims at a random player** (where they stand when it's picked). Each spot glows gold 0.45 s before its lance lands; anyone within 6 studs is hit for 15% (0.5 s between hits on one player); nearby screens shake. A lance that runs into an Earth Spikes pillar shatters it and stops there. **Wind Slashes** (her wind; reuses Hayut's E slash, drawn on clients; reworked 2026-12-16: the old 4 corners × 3 waves × 3 slashes were too many to dodge): she teleports (gold flash) to **one random corner** of the arena, faces the middle and winds up (anim `85310351173035`, 123 frames; the wind-up is the tell), then releases **one huge flat slash** on the left arm's snap (f78, `WIND.releaseFrame`). It sweeps the whole arena at chest height at **220 studs/s** (twice the old speed), growing from ~62 to ~155 studs wide. It hits a player once for 25% if it passes between their feet and head; jump over it or dodge through. **Jump leg guard** (`JumpLegGuard`): from takeoff until you land your legs can't be hit, so a jump clears it once your hips are ~0.5 studs above it (about 1.5 studs of jump); on the ground your feet count. Then she teleports back to the middle. **Frost** (ice): a thick fog grows up from the whole arena floor over 3 s (the Safe Haven fog, icy, made far more opaque: ~35% see-through at its thickest) while every player in it slowly lights up blue; then a wave of air bursts out from under her across the arena (Zumin's stomp dust, cloudy blue). Anim `99939661542916` (199 frames): started during the fog so the left hand's jerk (f153) lands on the wave (`FROST.waveFrame`). When it reaches you, dodge it or you're **frozen**: a light-blue flash, encased in see-through ice blocks, stunned and unable to act for 2.5 s (plus 10% damage). **Descent**: Zumin's Devastation, arena wide. Gold rings on the floor for 1.6 s (the inner ring is half the arena radius), then she plunges onto the centre: everyone in the arena takes 45% (inner) / 25% (outer), is **Dazed** then **Slowed** 3 s, and the ground caves into Zumin's cracked-plate crater (arena wide), which keeps slowing for 5 s. Dodge i-frames avoid it. **Grounded**: she stays down and attackable for **12 s**, her head following the nearest player in the arena (from the landing until she lifts off), never staggers or reacts (immune to Immobility), then flies back up and repeats. **Gold shield**: an invisible gold sphere around her, always up. No attack plays its own hit effects on her (cut/blood VFX, hit sounds); every hit just makes the barrier glow faintly and throws a burst of gold sparks off it toward the nearest player. Damage still lands while she's grounded. Any model with the `Shielded` attribute gets the same no-hit-effects treatment. **Phase two** (2026-12-16, `PHASE_TWO`; no second health bar): at **50% health** her gold shield **shatters** (a last bright flash, ~30 gold glass shards flung out, a burst of sparks, a screen shake) and she screams *"Wretched beast! Your salvation will be far from painless!"* (dialogue box, everyone in the fight) while the screen keeps rumbling slightly for ~2 s. From then on hits cut and bleed on her like on anything else, and her **resistances drop from 200 / 200 to 0** (about 20% more damage taken). Her attacks sharpen slightly: Earth Spikes raise 3 spots a wave (was 2), Javelin of God aims every 10th lance at a player (was 20th), and Wind Slashes fires a second slash from the opposite corner. She's still untouchable while airborne. Model attribute `ChastityPhaseTwo`. **Defeat (Story, 2026-12-16)**: a moment after she dies her body gives way to **Danial holding her in his arms** in the middle of the arena, facing where players came in (`ChastityEndingNPC`, hooked in `EncounterControllers.TheChastity`). She keeps hitting his face: a 1.9 s loop baked from the Eclipse *Chastity defeated ending scene* (18.6–20.5 s, `ChastityEndingIdleData`), with her two hits at 0.49 / 1.41 s; his head snaps ~9° away from each hit and eases back (`ChastityEndingIdleClient`, tuning `ChastityEnding.IDLE`). Talk to him (G): banter, then "anything you're curious about?" with options; every answer leads back to the question (`ChastityEnding.TALK`, Lukas's lines: Chastity calls him a "bottom-licking mutt", he calls them old friends, then asks if you're puzzled; *Who are you?* ("a passing Inquisitor… harmless, so long as I'm given no reason to be otherwise"), *Thanks for the help.* ("Give my kindest regards to the Author"), *Nothing.* (thanks and a blessing, ends the talk)). The defeated cinematic (the same scene, 20.5 s, with dialogue) will play before this later. |

## Allies
**Cleansers** (`CleanserAI`, rig `ReplicatedStorage.Allies.Cleanser`): friendly Church soldiers met fighting the Sufferer. A squad of three, with the weapon deciding the kit: **Cleanser Silver Gauntlets** (3-hit punches), **SilverFlash** (5-hit combo), **DivineServant** (spellcaster at range, 4-lance combo). Tanky (about the Sufferer's HP) but weak (reduced damage that doesn't scale with level). They lose unless the players help. They can die. Survivors stand idle with a Talk prompt for **lore lines** (to be written).

## Encounters (`ServerStorage.PathEvents`)
| Event | Type | Where | What happens |
|---|---|---|---|
| **BrigandAmbushEncounter** | Combat | First half | Three Brigands (Light/Medium/Heavy) seem to be talking; talking to them triggers an ambush. |
| **ZevEncounter** | Combat | Any path | A pack of **5 Zevs** feeding on a dead Brigand, heads in. They wake when you get close or hit one. |
| **DohvEncounter** | Combat | Any path | A Dohv. |
| **TotemEncounter** | Combat | Locked to "Path version 5" | Each totem rises at its own TotemSpawn platform's tree and stays there. |
| **AkavishEncounter** | Combat | Locked to the caves | 3 Akavish feeding on a corpse; they wake together within 30 studs. |
| **WyvernEncounter** | Boss | Locked to the Wyvern Nest | The Wyvern rests mid-chamber facing away from the entrance. |
| **FleeingBeastsEncounter** | Combat | The path right before the Rehem | Dohvs and Zevs flee **past** the party toward the start, running from what's ahead. They don't fight back; kill what you can. |
| **RehemEncounter** | Boss | Locked to SecondHalfBossPath(TheRehem) | The Rehem boss fight. |
| **AbominableAkavishEncounter** | Boss | Locked to RejuvenatingField(Corrupted) | The Abominable Akavish waits by the blocked cave. The field's exit stays shut until it's dead; its death unlocks the lake. |
| **ChastityEncounter** | Boss | Locked to FinalBossPath(TheChastity) (path 50) | The Chastity. The arena centre is the floor under the EventAnchor!; radius from the node's `ArenaRadius` attribute (default 135). |
| **DeceasedInfestation** | Combat | Second stage | 4–7 Deceased rise from the Corrupted Roots. |
| **BrigandHostEncounter** | Combat | Second stage only | A Medium and a Heavy Brigand mid-conversation (no Light). Talk to one and he's worried about his friend, who then turns into a Host, attacks him and turns him too. Both Hosts go after you. |
| **SuffererEncounter** | Combat | Second stage (corrupted paths' pools: 1 in 5) | A Cleanser squad is already fighting the Sufferer. Help them. |
| **CorruptedDohvEncounter** | Combat | Second stage (corrupted paths' pools) | Dohv(Corrupted) charges in from the side of the path (DohvCharge) and attacks straight away, no howl. |
| **BeneshCharmSeller** | Safe | Random (rarer, weighted) | Benesh sells charms. |
| **RossMerchant** | Safe | Random pool, weight 0.5 (a chance encounter) | Ross the merchant: buy and sell. |

## Planned
- **Alpha Dohv** (the peak a Dohv can reach) and **Lord Dohv** (a related, far superior species, not a higher Dohv rank) as major enemies.
- **Valrek**: the intro's chasing monster (cutscene rig only).
- The final boss.
