# Artifacts (the Armory)

**Permanent** owned items, the third collectable next to Souls and weapons. Like charms, they give stats (and on 3★ a small passive), but they're **kept forever and weaker**. In lore, "a great enough forging of steel of essence is an artifact" ([world](../lore/world.md)).

Data: `ReplicatedStorage.ArtifactDefinitions` in **both** places (keep identical). All numbers are placeholders.

## Rules (decided)
| | |
|---|---|
| Rarity | 1★ to 3★ (like weapons) |
| Loadout | **4 slots, one universal loadout** shared by every Soul; one copy of each Artifact per loadout |
| Where you equip | Lobby, Inner Core page, new **Armory** tab (next to Soul and Weapon) |
| Where you get them | **Only from Story run rewards.** Not in Convoke (no third thing to spend premium currency on) |
| PVP | **Off** (they do nothing in PVP) until weapons, Souls and charms are balanced |
| Duplicates | Sold automatically for Essence: 1★ 10, 2★ 30, 3★ 100 |
| Bad-luck protection | Across runs: a 2★+ within every **6** rolls, a 3★ within **25** |
| Strength | **Scaling stats** (per Lukas 2026-12-16, "about 10%"): main stats are percentages, worth the same at every level. **1★ +1%, 2★ +2%, 3★ +3%** per stat. A full loadout is roughly a +10% edge over a naked Soul all run. 3★s add a **build-defining passive** |
| Percent stats | PhysDmg / MagicDmg → % more damage dealt of that type · PhysRes / MagicRes → % less damage taken of that type · Health → % more max Health |
| Flat stats | Crit, Armor Pen, CDR, Move Speed, Attack Speed stay flat charm units (10 = 1%) |
| 3★ passives | **Make Souls versatile** (per Lukas 2026-12-16): each opens a build the Soul doesn't normally have (an AP Roran, a physical Hayut, a tank that hits hard, speed as damage). Not useful on every Soul, so picking one is a real build choice |
| Exclusive | The two **ability conversions** (First Edge, Unwritten Glyph) can't be equipped together: equipping one swaps the other out (`ArtifactDefinitions.EXCLUSIVE`, Lobby `ArtifactService`) |
| Descriptions | History, not looks (same as charms) |

## Artifact rolls (Story rewards)
Each roll becomes one Artifact, shown on the Results screen and claimed in the Lobby like Essence. Rolls already earned are kept on defeat.

| Source | Rolls | Base odds 1★ / 2★ / 3★ |
|---|---|---|
| The Rehem | 1 | 75 / 22 / 3 |
| Wyvern, Abominable Akavish | 1 each | 70 / 25 / 5 |
| Elite kill (Sufferer, Dohv(Corrupted), Host) | 10% chance of 1 | 80 / 18 / 2 |
| The Chastity (North Forest cleared) | 2 | 40 / 45 / 15 |

**Run quality raises the odds:** flawless boss → that roll's 3★ weight ×2; depth → 0.5 of 1★ weight moves to 2★ per overall path (max 20); level reached → +0.1 3★ weight per level on the Chastity's rolls. A full clear ≈ 5 rolls.

## Where they show
- **Inner Core → Armory tab:** 4 slots on top, owned Artifacts below sorted by star; hover tooltip like charms (plus passive and lore).
- **Session HUD:** 4 small locked icons next to the charm hotbar (can't be sold, crafted or moved), hoverable.
- **Party staging:** each member's 4 icons in the ready list.
- **Results screen:** a small reveal per Artifact earned.

## Starter set (3★ passives and stat scaling locked in 2026-12-16; numbers are placeholders)
| ★ | Artifact | Section | Stats | Passive |
|---|---|---|---|---|
| 1 | Whetstone of the North Gate | Power | +1% Physical dmg dealt | |
| 1 | Witch's Ash Vial | Destruction | +1% Magic dmg dealt | |
| 1 | Wanderer's Patch | Invulnerability | +1% max Health | |
| 1 | Outskirt Courier's Sandals | Momentum | 15 MoveSpd | |
| 2 | Pardian Mint Die | Power | +2% Physical dmg dealt, 3% Crit | |
| 2 | Lumet Chalk | Destruction | +2% Magic dmg dealt, 3% CDR | |
| 2 | Cleanser's Gorget | Invulnerability | +2% max Health, -2% Physical dmg taken | |
| 2 | Kanin Runner's Ribbon | Momentum | 20 MoveSpd, 20 AtkSpd | |
| 3 | Inquisitor's First Edge | Power | +3% Physical dmg dealt, 5% Armor Pen | **Physical builds for casters:** your class abilities scale with Physical Damage (when it's higher than your Magic) and deal Physical damage; weapon hits +5% Armor Pen |
| 3 | The Unwritten Glyph | Destruction | +3% Magic dmg dealt, 5% CDR | **AP builds for physical Souls:** your class abilities scale with Magic Damage (when it's higher than your Physical) and deal Magic damage (e.g. an AP Roran) |
| 3 | Living Root Ward | Invulnerability | +3% max Health, -3% Physical and -3% Magic dmg taken | **Tank damage:** your hits deal bonus damage equal to 2% of your max Health, healing you for 25% of it |
| 3 | Apex Bounty Writ | Momentum | +3% Physical dmg dealt, 2% MoveSpd | **Speed as damage:** every 1% Move/Attack Speed above your base gives +0.5% damage; a dodge gives +20% of both for 2 s |

## Built
- Lobby: saving (`ArtifactService`, DataStore `PlayerArtifactData`), the Inner Core **Armory tab** (equip/unequip, stats preview). Studio shows every Artifact as owned for testing.

## In the Session (Story only)
`ServerScriptService.ArtifactLoadout` reads the equipped 4 from `PlayerArtifactData` on join (nothing in PVP). Studio test: set the workspace attribute `DevArtifacts` to a comma list of ids (Studio only).

| Piece | Hook |
|---|---|
| % damage dealt | `PlayerDamageBonus` typed source `Artifacts_<type>` (every hit through `ApplyDamageBonus`) |
| % damage taken | `PlayerDamageReduction.ApplyToDamage` (after DR) |
| % max Health | `PlayerCoreStats.GetMaxHealth`; heals by the gain when the loadout arrives |
| Flat stats | `PlayerUniqueStats` flat item points, re-added after each class seed |
| First Edge / Glyph conversion | `PlayerCoreStats.AbilityDamageType`: `ApplyAbilityDamageBonus`, every kit's `dealDamage`, `AbilityScript`'s 4 hitboxes. Weapon hits never convert. Converts only while the artifact's stat is the higher one |
| First Edge weapon pen | `PlayerUniqueStats.GetWeaponPenetrationPercent` (CombatScript + WeaponSkillScript) |
| Living Root Ward | `ItemPassives` handler: bonus Physical hit (through resistance), once per target per 0.15 s, heals 25% |
| Apex Bounty Writ | `ItemPassives` target multiplier `1 + 0.5 × speed above base`; dodge burst in `ArtifactLoadout.OnDodge` (any dodge or roll) |

## Not built yet
HUD icons (the player attribute `Artifacts` lists the equipped ids), the in-run stats panel showing the % bonuses, party icons, Results reveal, art.
