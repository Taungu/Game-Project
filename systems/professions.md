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
