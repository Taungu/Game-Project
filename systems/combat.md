# Combat

## Controls
| Input | Action |
|---|---|
| M1 | Weapon combo (`M1InputScript` → `CombatScript`) |
| E / Q / R | Class abilities (`AbilityInputScript` → `AbilityScript`, or the class's kit module) |
| F | Weapon skill (`WeaponSkillScript`) |
| Right click | Dodge (`CameraLockOnScript` client slide + `DodgeServerScript` i-frames) |
| Right click twice | Roll (a second tap during the dodge) |
| Right click in the air | Air dash |
| Lock-on | `CameraLockOnScript` (respects Grabbed / FacingLocked / HoldingGrab) |

## M1 combos (`WeaponMoves`)
- Each weapon defines combo **segments** (slices of one animation or separate animations), **hit delays**, per-hit **damage**, **cooldowns**, **hitbox offsets/sizes**, **stagger points** (per step allowed), and swing/hit **sounds** and VFX.
- Optional per-step movement: **lunges**, **leaps** (an arc that aims at the real ground), **ground slams**, **step VFX** and screen shake. While swinging, a slow is applied to the wielder (e.g. ×0.5 for The Commandment).
- `m1StatScaling` sets how much of your damage stat an M1 uses (IllThorn 0.2).
- **Attack Speed** shortens time between swings. **Fahlon ×1.14** (also copied by Authan and Hayut) is the only class multiplier on M1 damage; everyone else is ×1.0.
- Server-side lag compensation for hits on moving enemies: `EnemyHitRewind`. It replays where each enemy's **whole visible body** was a moment ago (its HitBox plus every visible part attached to it, measured once at spawn), not just its HitBox.
- A hit counts on an enemy's `HitBox` part or any **visible** part; invisible parts (like the Dohv's attack zones) never count, and bullets fly through them.
- **Bullets** (Imperial Rifle): the enemy the bullet's cast struck counts as hit on arrival even if it moved off the impact spot meanwhile (up to 30 studs away).

## Hit kinds (`HitKinds`)
What a weapon hit physically is, on top of its damage type. Applied in `PlayerCoreStats.ApplyResistance` (6th arg) before resistance; judged by the target's raw Physical Resistance points. True damage skips it.

| Kind | Bonus | Weapons |
|---|---|---|
| **Cut** | +5% vs armorless (Physical Resistance < 100) | Dagger, BroadDagger, StraightSword, SavageGlaive, GreatAxe, IllThorn, SilverFlash, Than, Akhzarims Tenacity steps 1–3, Imperial Rifle slash (step 2) + Bayonet Charge |
| **Blunt** | +5% vs armored (100+) | WarHammer, The Commandment, LeatherGloves, CleanserSilverGauntlets, Akhzarims Tenacity, SilverFlash steps 3–4, Than step 2 |
| Untagged | none | Bow, Crossbow, rifle shots and explosion, DivineServant (magic already ignores physical armor) |

- Per-step kinds follow each step's authored hit sound. Weapon skills use the weapon's base kind (`SKILLS` overrides: Imperial Rifle → Cut).
- Bonuses are PLACEHOLDERS (`SETTINGS`). Class abilities and enemy attacks aren't tagged yet.
- Armored by that line: Brigand Medium/Heavy, Tree Totems, Dohv, Wyvern, Abominable Akavish, Chastity, Rehem, Host, Sufferer. Armorless: Akavish, Zev, Light Brigands, Corrupted Dohv, Deceased.

## Abilities (E / Q / R)
- Data in `ClassAbilities`; behaviour in `AbilityScript`. Bella and Zumin run their own kit modules.
- Each has a **cooldown** (reduced by CDR), an **Essence cost**, a **busy duration** that locks out other actions, damage type, stagger points, status effects and VFX.
- Abilities belong to the **character**; weapon skills belong to the **weapon**.
- **Soul ability power:** class abilities deal **+4% per level above 1** (L10 ×1.36, L15 ×1.56, L20 ×1.76) on top of the normal stat scaling. Weapons don't get it, so late fights lean on the Soul's kit ([stats](stats-and-levels.md)).
- Running cooldowns can be shortened from anywhere through `CooldownReduction` (DivineServant's OverflowingSynapse). A player's own endlag goes through `EndlagRecovery` (Akhzarims Tenacity's Relentless Pursuit halves it).

## Hyper armor (`HyperArmor`, per Lukas 2026-11-30)
Undodgeable (Panic) moves deserve uncancellable ones. While a move has hyper armor **nothing interrupts it**: no immobilising status lands (Stun, Daze, Aerial, Imbalance, Rooted, Stagger, Taunt), no stagger builds up, and grabs / shoves / knocks that respect Zumin's brace don't move or hold him. He still **takes damage**, and slows, bleeds, Weakened, Vulnerable etc. still land (Zumin's brace is stronger: it blocks every status).

Set per move with `hyperArmor` in `ClassAbilities` (`true` = the whole move, held while he's busy with it; a number = seconds):

| Soul | Moves |
|---|---|
| Raam | Q (first **1 s** only), R |
| Fahlon | R (charge, release and shot) |
| Bella | R (self-stab windup + the 1 s burst; timed, she isn't locked) |
| Zumin | R (wind-up to recovery). His Q's brace already had it (and more). |
| Ziel | Q (hold and throw), R (each charge: throw, pull, spin) |
| Roran | E and its Core Unbound version, R's activation, and **every move of his own while Core Unbound lasts** (M1s, E, Q, F; `hyperArmorForm`, character attribute `HyperArmorMovesUntil`) |

Shows as the `HyperArmor` attribute on the humanoid and character. Sources are keyed, so overlapping moves never end each other's armor. Authan and Hayut share Fahlon's R table, so theirs has it too. **Not covered yet:** monster grabs (Brigand, Wyvern, Host, Abominable Akavish) don't check it (they never checked Zumin's brace either).

## Dodge
- Right-click slide. The server grants a **0.2 s i-frame** window (a perfect dodge).
- A **streak system**: up to 5 dodges back to back, then a 3 s cooldown. The streak resets after 2 s without dodging.
- **Roll** (`MovementTuning.Roll`): a second tap within 0.35 s cuts the slide short and rolls instead: 9 studs over 0.35 s, with its own 0.2 s dodge frame (a perfect dodge counts). It still costs a dodge.
- **Air dash** (`MovementTuning.AirDash`): dodging while airborne is a 6-stud push in the held direction that holds your height, with **no i-frames**. Once per jump, 2 s cooldown. It leaves a ring wave behind and the body spins on sideways dashes.
- Flash colours: white = dodge frame, lavender = perfect dodge, dark blue = roll / air dash. Rolls and air dashes also leave thin lavender streaks off the limbs. Other players see them through `AirDashVfxRelay`.
- **Perfect dodge slow motion** (`MovementTuning.PerfectDodge`, per Lukas's call 2026-12-22, after Wuthering Waves): the screen darkens and desaturates, the view narrows 7°, and you plus your assailant get outlines (you pale, them red). Every animation on both drops to 0.2× speed for 0.65 s (their swing too), then eases back over 0.3 s. You slide 5 studs on in the dodge's direction (the dodge's own slide hands over), leaving lavender afterimages every 0.06 s. Client-only: nobody else is slowed, and enemy hitboxes run at normal speed (the 0.5 s perfect-dodge invulnerability covers that). The assailant is the `attacker` passed to `ApplyToDamage` if any, else the nearest enemy within 35 studs that's mid-attack, else the nearest one (`PlayerDamageReduction.findAssailant`). Session and Inbetween.
- Some kits replace it: Authan's Plunging Footwork (Zumin's dash), and BroadDagger's EnhancedDodge as its F.

## Stagger (`StaggerSystem`)
- A universal meter on **every** humanoid, players included. Every hit adds stagger points.
- When it reaches **MaxStagger**, it resets to 0 and the target is **Staggered**: interrupted and locked out for **1 s** (a dark grey flash on players and enemies, `StaggerSystem`; was dark crimson until 2026-11-16). There's no passive decay.
- Enemy MaxStagger comes from `EnemyDefinitions` (bosses can be `math.huge`). Players' comes from their class, and **grows with health** (square root).
- Some moves **force** a stagger (IllThorn at 4+ marks). Enemy **BREAK** moves stagger players in one hit.
- Stagger is the highest-priority immobility effect: "no one is safe from being staggered".

**Immobility locks a player's actions** (since 2026-11-12): while any Immobility effect is on a player (the `ActiveStatusEffect` attribute: Stun, Daze, Aerial, Stagger, Imbalance), they can't M1, use E / Q / R / F, dodge, roll, air dash or jump until it wears off. The server refuses each one (`CombatScript`, `AbilityScript`, `DodgeServerScript`, `WeaponSkillScript`), and the client doesn't even try (`M1InputScript`, `AbilityInputScript`, `CameraLockOnScript`; jumping in `CombatJumpCooldown`). Held skills already broke on it.

## Status effects (`StatusEffects`)
| Effect | Category | Default duration | What it does |
|---|---|---|---|
| **Stun** | Immobility | 2.5 s | Full interrupt. The heaviest control. |
| **Daze** | Immobility | 0.75 s | Can't move. |
| **Aerial** | Immobility | 0.8 s | Launched upward (50 studs/s), then held. |
| **Imbalance** | Immobility | 2 s (callers set their own) | The knockdown: thrown off balance and ragdolled onto the floor, paired with a screen blur. Applied by every ragdoll in the game: grab releases (Light Brigand, Bella's Q, ThornBurst, the Host), Dohv's finisher, the Rehem and the Wyvern. Outranks Stun, ranks under Stagger. **Players aren't physics-ragdolled** (since 2026-11-15, it could fling them): their real body is held still (anchored, server-owned) with just the status on it, while every client shows a collision-free double in its place that topples over the way they were moving and lies there for the knockdown (`GrabDoubleClient`, `ImbalanceDouble`). NPCs keep the real ragdoll. Switch: `IMBALANCE_DOUBLE_FOR_PLAYERS` in `StatusEffectManager`. |
| **Stagger** | Immobility | 1 s | The stagger payoff. Top priority, can't be preempted. |
| **Vulnerable** | OverStatus | ≤15 s | Bursts early after taking 10% max HP of damage (+5% max HP bonus damage). Fahlon's mark, the rifle's Trained Veteran. **Protection:** once made Vulnerable, a target can't be made Vulnerable again (by anyone, refreshes included) for **30 s** from that application (`reapplyCooldown`). |
| **Bleed** | OverStatus | 5 s | DoT: each second a **4 Magic** hit and a **0.5 Physical** hit (2026-11-17; was 3 + 1) (`BLEED_TICK_MAGIC_DAMAGE` / `_PHYSICAL_DAMAGE`), each taking the applier's full bonus for its type + level ability power, cut by the target's resistances. Up to 3 stacks (Roran's tick together). Not an attack: no dodge, crit or on-hit effects. (2026-11-16; was 0.5% max HP True.) |
| **Sick** | OverStatus | 20 s | Akavish poison: the bite's damage ×3 over its duration. |
| **Blind** | OverStatus | 3 s | Outward-facing: the blinded character's hits still connect but deal no damage and apply no statuses ("Miss"). Self-effects are untouched. |
| **Slow** | OverStatus | 1 s | 50% walk speed. Refreshes, doesn't stack. |
| **Impaired** | OverStatus | 2 s | An upgraded Slow, used sparingly: 50% walk speed (shares Slow's speed tracker) **and no dodging at all**. Dodge, roll, air dash and skill dodges are refused (`DodgeServerScript`, `CameraLockOnScript`). Refreshes, doesn't stack. Chip colour deep blue. First user: Ziel's E. |
| **Rooted** | OverStatus | 1 s | Can't walk but can still attack. Wins over Slow. |
| **Weakened** | OverStatus | 5 s | Deals 20% less (strength can vary; the strongest wins). |
| **Sensitive** | OverStatus | 5 s | Takes 20% more from everything. |
| **Hemorrhage** | StatusAmplifier | — | The Bleed's **crit** (2026-11-16): every Bleed a player applies rolls their Crit Chance (still rolls on a target at 3 stacks); a crit is an **instant True burst** of `burstDamage` (15) × passive buffs × Physical bonus × level ability power × Crit Damage. Also forced by Roran's 3rd parry in a row, Luther's Blood Letting, and Hemostatic Impact (×2, any target hit). Once per Bleed. Shows a dark crimson flash on the target, blood and the word "Hemorrhage" over the head (`HemorrhageBurstClient`, `StatusEffects.Hemorrhage.burstVisual`). Nothing is recorded any more. |

- **Immobility** effects fight for control of WalkSpeed. Only one is in control at a time, by priority (Daze < Aerial < Stun < Imbalance < Stagger), and it shows as the marker above the head. Imbalance's ragdoll physics always happens, even when Stagger holds the marker.
- **OverStatus** effects are tracked independently and can stack with each other.
- **Every status shows above the head** of enemies and players alike (`StatusOverheadClient`): a row of chips, one per active effect in its own colour, the immobility effect first; Bleed shows its stacks. A second row shows your own IllThorn Thorn Marks. It reads replicated attributes only and replaced the old on-body status text.
- **Immobilizing** (for resist passives like Zumin's): Stun, Daze, Aerial, Imbalance, Stagger, Rooted.
- `"Ragdoll"` is the old name of Imbalance and still works as an alias in `StatusEffectManager.Apply`. Death ragdolls (`RagdollCorpse`) aren't a status effect.

## Grabs
Several moves grab and hold a target: the Light Brigand, Bella's Injection, the Host's Invading Grab, the Wyvern's talon, IllThorn's ThornBurst. Grabbed players see a GrabVisual double, get screen blur/flashes, and the camera respects `Grabbed`. Dodging through the catch moment makes a grab miss. Zumin's brace is immune.

**The grabber's facing is locked** (2026-11-15): shift lock and lock-on can't turn a player who is holding a grab. Every grab-hold i-frame window (`PlayerInvulnerability.GRAB_HOLD_KIND`: Bella's Q, IllThorn's ThornBurst, Roran's bare E) also sets the player's `HoldingGrab` attribute for its length. A grab without those i-frames calls `PlayerInvulnerability.LockFacing(userId, seconds)` instead (Roran's E stab). `CameraLockOnScript` skips turning a player who has `Grabbed`, `FacingLocked` or `HoldingGrab` set.

**Grabs favour the one being grabbed** (per Lukas 2026-12-07, PVP lag). The server judges hits from where it last *heard* a player was, about one ping behind their own screen, so a player who had already stepped clear still got yanked back. Before a grab latches onto a **player**, `ServerScriptService.GrabFairness` also checks where they really are on their screen (position + their sideways movement x (half their ping + 0.03 s), capped at 0.25 s) and only takes them if they'd be caught there too, with 0.75 studs of slack for the grabber. Used by Bella's Q (enemy targets; she keeps leaping until she really catches them), Roran's E and Core Unbound E (`firstInPath`), Akhzarims Tenacity's Gut Punch and IllThorn's Thorn Burst. Monsters never lag, so nothing changes against them. Numbers: `ReplicatedStorage.GrabFairnessSettings`. Monster grabs on players (Brigand, Wyvern, Host, Abominable Akavish) don't use it yet.

## Aggro & combat tag
- **Aggro race:** the first hitter takes aggro; after that, whoever lands **5 hits** first takes or keeps it (`EnemyAggroManager`).
- **Combat tag:** while enemies that noticed you are alive, you can only **jump once a second** (`CombatTagManager` sets `InCombat`; the client's `CombatJumpCooldown` limits the jumps).
- **Leg i-frames:** from a jump until you land (max 2.5 s), your **legs can't be hit**: their CanTouch/CanQuery are switched off (`JumpLegIFrames`), so part-based enemy hitboxes miss them. Torso, arms and head still count, and attacks measured to the body's centre still land.

## Infestation (Story only) (`PlayerInfestation`)
- A hidden meter that hits from **Infected** enemies fill. It's shown as roots growing over the health bar.
- Each hit fills `12.5 × (100 / maxEssence)^0.5` (8 hits at 100 Essence, 16 at 400) and also by damage share (3× the share of health taken).
- It drains after 3 s without hits, faster with more Essence.
- When full, the player dies on the spot and becomes a **Host** (`HostSpawner`). Solo, that's game over. Zumin's brace blocks build-up.

## Hit feedback
Damage numbers (`DamageIndicator`), enemy overhead health (`EnemyOverheadUI`), status chips (`StatusOverheadClient`), screen shake (`ScreenShakeScript`; `CameraShakeState` shares the offset with `CameraLockOnScript`, so shakes also show under Shift Lock and lock-on), blood hit reactions (`BloodSplatterVFX`), the boss health bar (`BossHealthBar`: a skinny bar across the top in the same colour scheme as the other health bars: the enemy bar's fill, gradient and plum outline, read live from `StarterGui.EnemyHealthBar`, plus the player bar's groove colour and the pink damage trail. The boss name sits small and left-aligned above it, with health numbers below. No black strokes; the text uses a soft purple shadow instead. One decorative notch. Shows while a listed boss is awake), combat music.

- **Player overhead bars** (`PlayerOverheadBars`, tuning in `OverheadBarSettings`): every other player gets a live copy of your HUD health bar over their head (plate, groove, fills draining toward the crest, white damage chips) instead of Roblox's default bar. The red fill is the same for everyone; the **border** tells sides apart: allies keep the HUD's lavender border, enemy players (the other team in PVP) get it recoloured dark red (`enemyBorder`: every piece keeps its own light/dark shading, turned red). The groove behind the fill stays plum on both, so the health stays readable. **On death the bar breaks:** the whole bar flashes solid bright red once (0.1 s) and bursts straight from the red into 22 pieces in its own colours that fly out, spin, fall and fade (0.85 s) (`breakFlash*`, `shard*` knobs). Test dummies with attribute `PlayerStyleBar = "Enemy"` (TankDummy, BellaDummy) get this bar instead of the monster bar, and their break plays the PVP kill sound (`dummyBreakSound`) so a kill can be simulated in Studio. Restyling the HUD bar restyles these too.
- **Hitstop** (`HitStop`, tuning in `HitFeel`, lengths in `WeaponMoves` `HIT_STOPS`): once per swing, on the first real hit, the attacker's M1 track and the struck enemy's animations freeze, then play faster for `catchUpTime` to win the time back, so hitboxes, slice ends and cooldowns (all on CombatScript's clock) stay in sync. Server-side because M1 tracks are server-played. Ranged weapons have none; PVP victims and `noVictimFreeze` bosses don't freeze.
- **Hit flash** (`HitReaction` → `HitFeelEvent` → `HitFeelClient`): a short white Highlight on anything a player's hit lands on; throttled per enemy (`flashMinGap`) so DoT ticks don't strobe.
- **Feedback sounds**: `Dodge`, `ImbalanceFall`, getting hit plays an existing hit marker by damage type (Physical `HitBlade`, Magic `OpharimLanceImpact`, True `ThornBurstImpact`; `HURT_SOUNDS` in `PlayerFeedbackSounds`), `PlayerDown`, `EssenceAbsorb`, `SafeHavenHeal`; per-skill cast sounds via `ClassAbilities` `CAST_SOUNDS` (`AbilityCastSounds`).

## Run flourish (`RunFlourishClient`, tuning `MovementTuning.RunFlourish`)
- **Run pace:** the run plays faster the further your movement-speed buff is past its +20% trigger: `rate = 1 + (speed / triggerSpeed − 1) × rateScale`, capped at `maxRate` (`ClassAnimations` FAST_WALK; rateScale 1 keeps the legs in step with the ground). +30% → 1.08×, +40% → 1.17×, +60% → 1.33×, +100% → 1.6×. Footsteps follow automatically.
While a character's **run animation** plays (the shared fast walk, `ClassAnimations.GetFastWalk()`, swapped in by `ClassMovementAnimations` once the movement-speed buff passes its threshold; 3★ Souls have none unless they have **their own**, `CLASS_FAST_WALKS`, Roran first, whose playback follows real ground speed; `GetAllFastWalkIds`):
- its **arms and legs carry the dash's limb trails** (`BodyTrail`'s texture and lavender colour, a touch softer: 0.5 start transparency), on for as long as it runs and fading 0.25 s after;
- the body **leans a little into its turns** (2.2° per rad/s of turning) and toward sideways movement when strafing on lock-on (7° fully sideways), capped at **8°**, easing in and out.
- Every client draws it for every player character. The lean is a roll on the root joint's **C1**, so it never fights the air dash spin (which uses C0). "Moving" is read from the character's real speed, so other players' runs show too.
