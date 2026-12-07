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

| Zone | Base damage | Type | Stagger |
|---|---|---|---|
| Circle | 10 | Physical | 2 |
| Cone | 6 | Physical | 1 |

Base numbers are **PLACEHOLDER** (before stats). Example, Raam with no charms:

| Level | Circle | Cone |
|---|---|---|
| 1 | 11 | 6 |
| 10 | 23 | 14 |
| 20 | 40 | 24 |
