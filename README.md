# Ones Servitude — Game Knowledge Base

Everything about **Ones Servitude**, a co-op, session-based roguelike action RPG on Roblox (Luau): the concept, the lore, the characters, weapons, items, enemies and how the systems work.

This repo is the **design reference**, not the code. The code lives in the two Roblox Studio places. When the game and this repo disagree, the game wins. Fix the doc when that happens.

> **The pitch:** You own *Souls* (characters) and *Weapons* permanently. You take one Soul and one matching weapon into a run through the North Forest. Along the way you build a temporary set of charms, level up, and fight toward the bosses. The build dies with the run; the collection stays.

## Where to start

| If you want… | Read |
|---|---|
| The idea, the core loop and the design rules | [concept/overview.md](concept/overview.md) |
| The world of Tzarot, its factions and its magic | [lore/world.md](lore/world.md) · [lore/characters.md](lore/characters.md) (novel characters) · [lore/game-dialogue.md](lore/game-dialogue.md) (every in-game line of the named characters) · [lore/hidden-lore.md](lore/hidden-lore.md) (spoilers) · [lore/glossary.md](lore/glossary.md) |
| Who you can play | [characters/README.md](characters/README.md) |
| What they fight with | [weapons/README.md](weapons/README.md) |
| Charms, materials and crafting | [items/charms.md](items/charms.md) · [items/materials.md](items/materials.md) |
| Tier-3 charm visuals (designs, build status) | [items/charm-visuals.md](items/charm-visuals.md) |
| Artifacts (the Armory, permanent) | [items/artifacts.md](items/artifacts.md) |
| Professions (trainers: temporary skill + passive) | [systems/professions.md](systems/professions.md) |
| Soul Mastery (per-Soul 0–10) | [systems/soul-mastery.md](systems/soul-mastery.md) |
| Settings menu | [systems/settings.md](systems/settings.md) |
| **UI look**: palette, fonts, panel/button recipes, screenshots | [style/README.md](style/README.md) |
| UI motion (fades, letter writing, card reveals) | [systems/ui-motion.md](systems/ui-motion.md) |
| What they fight | [enemies/README.md](enemies/README.md) |
| How stats, levels and damage work | [systems/stats-and-levels.md](systems/stats-and-levels.md) |
| How combat works (M1, abilities, stagger, status effects) | [systems/combat.md](systems/combat.md) |
| How a run is structured (paths, events, safe havens, economy) | [systems/run-structure.md](systems/run-structure.md) |
| PVP mode | [systems/pvp.md](systems/pvp.md) (live) · [systems/pvp-lanes.md](systems/pvp-lanes.md) (the replacement, steps 1–4 built) |
| Essence (premium currency): Convoke prices and what runs pay | [systems/economy.md](systems/economy.md) |
| Lobby: Convoke, Character Page, intro, matchmaking | [systems/lobby.md](systems/lobby.md) |
| Which script or module does what | [places/session-northforest.md](places/session-northforest.md) · [places/lobby-servitude.md](places/lobby-servitude.md) · [places/inbetween.md](places/inbetween.md) |
| Undecided design questions | [concept/open-questions.md](concept/open-questions.md) |
| What changed and when | [CHANGELOG.md](CHANGELOG.md) |

## Status labels used in these docs

- **Placeholder**: the number or behaviour exists in the game but isn't final balance.
- **Planned**: designed but not built yet.
- **Dev only**: test content that isn't part of the real game.

*Last full survey of both Studio places: 2026-10-23. Weapons, Bella, PVP weapon locks and Convoke re-checked 2026-10-27. Weapons, weapon skills, dodge/roll/air dash, level growth and Zumin re-checked against Studio 2026-11-10.*
