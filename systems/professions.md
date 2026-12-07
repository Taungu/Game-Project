# Professions (trainers)

During a run you can meet **trainers** who teach a **temporary skill and passive** (kept for that session only).

| What | Where |
|---|---|
| Trainer data (skills, passives, all numbers) | `ReplicatedStorage.ProfessionDefinitions` |
| Server logic | `ServerScriptService.ProfessionService` |
| Shared hit helper | `ProfessionService.Hit(player, character, humanoid, base, damageType, staggerPoints, statusEffectName)` |

## How profession skills deal damage

`ProfessionService.Hit` runs the same pipeline as class abilities, so a profession skill scales like a Soul ability:

1. `ApplyAbilityDamageBonus` (Physical/Magic stat, level, charms)
2. Crit roll
3. Resistance with pen (no resistance for True)
4. Target's damage reduction / dodge / Panic
5. Blind, target bonuses
6. Damage number, hit reaction, aggro, stagger, PVP kill credit

New trainers should call it instead of `TakeDamage`.

## Benesh

Physical damage in two parts, added together (favouring Health):

| Zone | Physical part (scaled like a Soul ability) | Health part (share of the roarer's Max Health) | Stagger |
|---|---|---|---|
| Circle | 4 | 3% | 2 |
| Cone | 2.4 | 1.8% | 1 |

The health part is added after the stat bonus, before crit and resistance. All four numbers are **PLACEHOLDER**. Example, Raam with no charms (234 / 774 / 1962 HP):

| Level | Circle | Cone |
|---|---|---|
| 1 | 11 (4 + 7) | 7 (3 + 4) |
| 10 | 32 (9 + 23) | 19 (5 + 14) |
| 20 | 75 (16 + 59) | 45 (10 + 35) |

`ProfessionService.Hit` takes an optional `healthShare` for this.

## Abigail (Medium): Sword Intermediate

| What | Where |
|---|---|
| Event | `CombatEvents.AbigailFight` (weight 0.3): her fight (see Trainer fights). The talk-only `SafeEvents.AbigailTrainer` is kept at weight 0 |
| Prop | `ReplicatedStorage.SafeEventProps.AbigailTrainer` (her rig + `AbigailTrainerScript`) |
| Data | `ProfessionDefinitions.PROFESSIONS.Abigail` |

Profession: **Sword Intermediate**. Matches Roran (Medium), Ziel (Conjurer's side affinity) and Authan. She doesn't fight. Talking to her (G) marks her met and offers to teach.

**Passive:** +5% swing speed with Medium weapons (StraightSword, SilverFlash): `m1SwingTime = 1/1.05` with `m1WeaponType = "Medium"`, on the same multiplier as Attack Speed (animation, hit timing, cooldown). Any profession passive can use `m1WeaponType` to limit its M1 changes to one weapon type.

Passive name, skill name and her lines are still PLACEHOLDER.

### Her skill: the thrust

A quicker take on the Medium Brigand's dashing thrust (clip `80361024945475`, 72 frames).

| Step | Timing | What happens |
|---|---|---|
| Windup | f0–20 | Rooted, turning with the camera |
| Dash | from f20, 0.2 s, 20 studs | Follows the camera live, stops at walls |
| Stab | during the dash | Sphere (radius 4, 3 studs ahead), each target once: 14 Physical (scaled like a Soul ability), stagger 2 |
| Weapon tip forward | f21–f66 | Any held weapon turns so its tip points straight out of the arm |

Numbers are PLACEHOLDER (cooldown 10). The client streams the camera (`"Aim"`) for `steerTime`.

`ProfessionService.PointWeaponForward(character)` turns the grip motor so the weapon's farthest corner from the palm points along the arm, pivoting at the hand, and returns a function that restores the grip. It works for every weapon model; any future thrust can reuse it.

## Donald (Light): South Ruffian

| What | Where |
|---|---|
| Event | `CombatEvents.DonaldFight` (weight 0.3): his fight. The talk-only `SafeEvents.DonaldTrainer` is kept at weight 0 |
| Prop | `ReplicatedStorage.SafeEventProps.DonaldTrainer` (his rig + `TrainerScript`) |
| Data | `ProfessionDefinitions.PROFESSIONS.Donald` |

Matches Bella, Roran (Light side), Zumin and Danial (Gauntlet side affinity) and Authan. He doesn't fight.

**Passive:** enemies are slow to notice you. Each hit counts as half a hit in the aggro race (`aggroShare = 0.5`, read by `EnemyAggroManager`): 10 hits to win a race instead of 5, and an enemy with no target only turns on you after 2 hits. Any profession passive can set `aggroShare`.

### His skill: the dagger throw

Clip `105379874622647` (49 frames), thrown with the left arm. The daggers leave the hand on f2.

| What | Value |
|---|---|
| Daggers | 3, in a flat fan 6° apart (Fahlon's E: 9°), aimed with the camera (pitch included) |
| Flight | 120 studs/s, 60 studs, straight; each stops on the first body or wall |
| Each hit | 5 Physical (scaled like a Soul ability), stagger 1, **Impaired** (2 s; not on a dodge) |

Numbers are PLACEHOLDER (cooldown 8). The server works out the hits; every client draws the daggers (a clone of `WeaponModels.Dagger`, tip first) through `ProfessionEvent` `"DaggerFan"` / `"DaggerStop"`. Passive, names and lines are PLACEHOLDER.

## Trainer fights (all trainers but Benesh)

The players find the trainer already fighting **one random enemy**: a Light, Medium or Heavy Brigand, or a Zev. Those are the enemies whose AI can fight a non-player (`EnemyRivalry`). The players have to help: the trainer is tanky (1.5× the foe's health) but deals plain NPC damage that doesn't scale.

| Piece | What it does |
|---|---|
| `CombatEvents.<Id>Fight` | `controller = "TrainerFight"`, `trainer`, the foes as `deferred` specs (one is spawned, the rest dropped from the exit count) |
| `EncounterControllers.TrainerFight` | Picks the foe, spawns both facing each other 10 studs apart, makes them rivals, cleans the trainer up with the path |
| `TrainerAI` | Runs the trainer. Tagged `Ally`. Fights like a Brigand of her weight (its swings, run, idle) and uses her **own Profession skill** as the special (`ProfessionService.CastAs`) |
| After the foe dies | `thanksSilver` (40) to everyone on the path, the `thanks` line, then the teach offer (`ProfessionService.TrainerTalk`). No offer if she died |

Each trainer's `fight` block in ProfessionDefinitions holds the moveset:

| Trainer | Fights like | Swings | Special | Weapon |
|---|---|---|---|---|
| Abigail | Medium Brigand | Swing1 / Swing2, 14 each | Her thrust, from 7–20 studs, every 6 s | Her own Champion's Sword (gripped by a `WeaponGrip` motor, so the tip turns forward on the thrust) |
| Donald | Light Brigand | DaggerSlash1 / 2, 10 / 9 | His dagger throw, from 8–40 studs, every 5 s | A Dagger (WeaponModels) |

The skills take a **caster** (`ProfessionService.NpcCaster` for a trainer, an internal player caster for the number key), so the same skill code runs for both. A trainer's skill hits for base × `skillDamageScale` (2). All numbers are PLACEHOLDER. The event rigs are anchored statues; `TrainerAI` unanchors a copy and welds loose parts. Donald's template got standard R6 joints (it had none).

### Trainer events share one script

`TrainerScript` (in each `<Name>Trainer` group) reads the group's `Profession` attribute and calls `ProfessionService.TrainerTalk` on the rig named after that Profession's `trainer`. A new talk-only trainer only needs its group (rig + TalkPrompt + the script, with the attribute set) and a SafeEvents module.
