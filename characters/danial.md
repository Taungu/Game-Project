# Danial: "Inquisitor" (dev spec)

- Lukas's **second dev spec**, like Authan: Personal tier, granted only to his account (`PERSONAL_CLASSES` in the Lobby's `ServerScriptService.Script`), never in Convoke.
- **Affinity:** Gauntlet (his silver gauntlet), but like Authan he has **no weapon lock** (`anyWeapon = true`): he can equip any owned weapon.
- **Becomes him completely:** `SpecialCharacterLooks` with `full = true`. Unlike Authan (outfit only, own hair and skin kept), *everything* comes from his rig: every accessory is removed (hair too), his Body Colors replace the player's skin, the player's face is removed, and his head (invisible head + FakeHead mesh, Pure White Hood, The Savior's Mask) and all welded gear go on.
- **Rig:** `ReplicatedStorage.ClassOutfits.Danial` (both places), copied from the Session's Navat Safe Haven Danial NPC (`Danial(CraftsMan)`). Session `SoulPreviewModels.Danial` is the same rig. Lobby `Workspace.Danial` + `DanialsCamera` is his Character Page preview.
- **Stats:** Fahlon's (placeholder, `BASE_STATS.Danial = table.clone(BASE_STATS.Fahlon)`).
- **Animations:** Ziel's idle, walk and jump (both are Cleansers). Not Ziel's prayer (that's his passive's).

## Kit (placeholder)
- A **copy of Fahlon's kit** (Sharp Eyes included). His own copy in the Session, so editing it doesn't touch Fahlon. Tooltips, charm recommendations and the crafting-book section follow Fahlon's.

## Passives (per Lukas, 2026-11-29)

Data: `ClassAbilities` `ABILITIES.Danial.Passive` (replaces Fahlon's, so Danial no longer has Royal Bargain / Deadly Precision).

| Passive | Effect | Where |
|---|---|---|
| **Absolute Essence** | Physical and Magic Damage **are** his Essence capacity (replaced, not added). Damage charms add nothing; Essence capacity raises both. | `PlayerCoreStats` (`absoluteEssence`) |
| **Lands Shepherd** | The first time any living being (enemy, NPC, player) comes within 40 studs (PLACEHOLDER), **all** its stats are added to his for the rest of the session: max Health (heals by the gain), damage, resistances, Essence capacity, regens, and for players every flat Unique stat too (crit, attack/move speed, CDR, pens). Each being counts once (players by account, others per body). Absorbed damage rides on top of Absolute Essence. A class change starts it over. | `ServerScriptService.DanialShepherd` + `PlayerCoreStats.AddShepherdStats`; player attribute `ShepherdEncounters` |
| **One In Trinity** | Every stat merges: the sum of all of them (max Health, Physical/Magic Damage, both resistances, both regens, CDR, movement and attack speed, crit chance and damage, armor and magic pen), each as it would be without this passive, **x (1 + Essence capacity / 100)** becomes every one of them. Essence capacity stays out of the pool (it's the buff). Game caps kept (`oneInTrinity.caps`, stat points): CDR 99%, attack speed 90%, crit chance 100%, pens 100%, and movement speed +100% (new; movement had no cap). Max Health and WalkSpeed follow live (healed by any gain). Example: raw stats totalling 502.5 with 100 Essence = 1005 in every stat. | `ServerScriptService.OneInTrinity`, hooked into `PlayerCoreStats` / `PlayerUniqueStats` |

## E: "The Benevolent's Treasury" (per Lukas 2026-12-05)

An **overwhelming** take on the Opharim's M1 lances (DivineServant). Numbers in `ClassAbilities` `ABILITIES.Danial.E` (his own table; it used to share Fahlon's).
- **Press E:** all **50** lances appear within **0.5 s** in a halo above and around him (5 arcs of 10 across 300 degrees, a gap in front, rising and widening: 5 to 20 studs out, 9 to 20 up; spawn order shuffled), hovering and pointing where you aim. Held up to 4 s, then they go anyway.
- **Let go:** they launch **one by one, 0.04 s apart** (all 50 in 2 s), each at **wherever the mouse is the moment it launches**, so the flurry follows the cursor. 220 studs/s, aim pulled in to 150 studs, walls stop them (bodies don't).
- **Each lance:** 30 base **Magic** (PLACEHOLDER; the Opharim's M1 lances are 14-25) to everyone within 6 studs of where it lands, 1 stagger. 50 of them = 1500 base if all land. Cooldown 8 s (starts on release), 20 Essence (PLACEHOLDERS).
- Server `DanialKit.E` (AbilityScript routes his E there); client `StarterPlayerScripts.DanialKitClient` draws them for everyone ("SpawnAll" staggers the 50 itself) and sends his mouse point / the let-go on `ReplicatedStorage.DanialLanceEvent`. Visuals reuse `VFXModels.DivineServantFX` (lance, spell flash, impact) at x1.4. Sounds are thinned: every 6th appear, 2nd launch, 3rd impact.
- No cast animation yet. Mobile: no key release to read, so the lances go after the 4 s hold.

## Ultimate (R): "Radiant Light"
- His own R (`ServerScriptService.DanialKit`, hooked in AbilityScript before the kit modules); E/Q stay Fahlon's. A plain press. Cooldown 120 / Essence 40 (placeholders), no damage yet.
- **Visuals:** Lukas's Moon file *I Am Atomic* (anime moves place), effects only (no character, no camera), recoloured to the divine light palette. Model `ReplicatedStorage.VFXModels.DanialUltimateVFX` (its `Tracks` module = every Moon key, generated), played on every client by `ReplicatedStorage.DanialUltimateFX` at the cast spot.
- **Screen effects** (players within 400 studs): the Moon ColorCorrection + Lighting brightness tracks; the six recoloured **impact frames** ([assets/danial-ultimate](../assets/danial-ultimate)) one per frame at 2059-2064; **rising light streaks** up the screen at frames 1804-1963 (a real screen effect replacing the camera-glued beam).
- Tune in `DanialUltimateFX.SETTINGS`: start/end frame, speed, scale (the effect is map-sized as authored: 257-stud explosion sphere), impact image ids, streaks. Studio preview: Workspace bool attribute `PreviewDanialUltimate`.
- **Damage** (`DanialKit`, numbers in `ClassAbilities` `ABILITIES.Danial.Ultimate`, all PLACEHOLDER): **True damage scaled on Magic** (the usual magic ability scaling, then dealt as True, so no resistance). The server follows the clients' timeline and the beam's live radius (`DanialUltimateFX.SecondsTo` / `BeamAt`), following Danial like the visuals.

| Hit | When | Base | Notes |
|---|---|---|---|
| Burst | frame 2063, ~13 s after the cast (the ball bursts into the beam) | 60 | Panic (no dodge or parry), 1 s warning, 3 stagger |
| Beam | every **0.1 s**, frames 2070-3400 (~13.1-19.4 s) | 4 per tick (~63 ticks) | no crit |

- **Later visual passes:** follows Danial; his glow and wisps are the first build-up and fade as the world goes dark (~1681); the energy-ball build-up stays dark (the brightness track also pulls down ambient, sky light, sun rays, atmosphere, exposure); bloom only inside the beam. Beam area x0.4 (sideways only), energy ball x0.4 (evenly), white lines wrapped on the beam's live surface, breaking-ground rings instead of the crater, force field/dome/floor disc removed, the inner plasma hidden once the beam plays.

## Lore
See [lore/characters.md](../lore/characters.md#da-at-rav) and [hidden lore](../lore/hidden-lore.md#danial). In Story he is also the Navat Safe Haven's craftsman (second stage), there to inspect the corrupted phenomenon.
