# Code map: Inbetween (placeId 82140448247035)

The third place in the experience (same universe as the Lobby and the Session). Per Lukas (2026-12-21): **a combat arena**, an investment for future mechanics, and the home of the **first-join tutorial**. It only carries the kits and the combat. No paths, shops, Safe Havens, rewards, PVP or bosses.

## The world
A dark void: withered tree groves, giant stone pillars, invisible boundary walls, the glowing **forbidden tree** with its **forbidden fruit** (~(−68, 0, 490)), and **The Embracer** standing in the clearing (~(−183, 3, 40)). Spawn at (−132, −1, −89). `Workspace.Tutorial` holds the tutorial fight's spawn markers (`EnemySpawn1`, `EnemySpawn2`; invisible, move them freely) and the fight's enemies.

## What's in it (copied from the Session on 2026-12-21)
The Session's `ReplicatedStorage`, `ServerScriptService`, `StarterPlayerScripts`, `StarterCharacterScripts` and `StarterGui` were pasted in whole, then cut down to what the combat uses: a dependency trace from the combat's scripts (every name a script refers to, followed until nothing new turned up). That kept **208** pieces and removed **142**.

| Kept (combat) | Removed (run only) |
|---|---|
| `Script` (Soul/weapon equip on spawn), `CombatScript`, `AbilityScript`, `WeaponSkillScript`, `DodgeServerScript`, every kit (`BellaKit`, `ZuminKit`, `ZielKit`, `RoranKit`, `DanialKit`), stats, status effects, stagger, hit reactions, enemy AI support (`EnemyAggroManager`, `EnemyTactics`, `EnemyLevelState`, overhead bars), `SoulWhisper`, the client combat/VFX scripts, the HUD (`AbilityUI`, `HealthBarUI`, `BuffUI`, `CombatTagUI`, `FadeGui`, `DialogueUI`), all data modules and asset folders the combat reads (`Enemies`, `VFXModels`, `WeaponModels`, `ClassOutfits`, ...) | `PathProgressionScript`, `RunRewards`, shops, crafting, Safe Havens, items equip / inventory servers, PVP, the Soul pick, the Chastity's scenes, boss AIs (Rehem, Wyvern, the Chastity...), downed/death rules, the dev panel, music/ambience, the hotbar, settings menu |

Some run-side **modules** came along because the combat touches them (professions for trainer passives, `ArtifactLoadout` for the Apex Writ dodge burst, `PVPRules`, `PlayerSilverState`). They're harmless on their own.

**Its own copies.** The Inbetween now has its own copy of the combat code. A change to combat in the Session does **not** reach it by itself; mirror it by hand (like the Lobby/Session shared modules), or paste the changed scripts again.

Added for the Inbetween:
| Piece | What it does |
|---|---|
| `ServerScriptService.InbetweenSession` | What the Session's `SessionServerScript` used to set: Workspace `GameMode = "Story"`, `SessionModeResolved`, `Inbetween = true`, and each player's `InSession` (M1, dodge and abilities check it) |
| RemoteEvents `EssenceDropEvent`, `NPCDialogueEvent`, `NPCDialogueChoiceEvent`, `PathTransitionEvent` | Made by removed Session scripts; kept clients wait on them |
| `ReplicatedStorage.TutorialDefinitions` | The tutorial's steps, lines and numbers (data only) |
| `ServerScriptService.TutorialServer` | Runs the tutorial |

## The first-join tutorial
**Flow:** a brand-new player presses Play in the Lobby → the intro cutscene → the class selection scene with the Embracer → they choose their first Soul → the scene zooms into the Embracer's void and fades to black → the Lobby's `TutorialTeleport` sends them to the Inbetween (`TeleportData { tutorial = true }`) → the tutorial → saved as done (DataStore `TutorialProgress`, key `u_<userId>`) → back to the Lobby.

**Guide:** the player's **own Soul**, in Soul whispers (the side-path hints' voice), per Lukas. **All lines are placeholders.**

| Step | Line (placeholder) | Done when |
|---|---|---|
| intro | Your Soul stirs: you're awake. Good. | 6 s |
| move | Walk. W, A, S and D. | walked 25 studs |
| m1 | Strike. Left click. | 4 M1 swings |
| dodge | Don't take every blow. Right click to dodge. | 2 dodges (any kind) |
| e | Now something of mine. Press E. | E used |
| q | And Q. | Q used |
| f | Your weapon has a trick of its own. Press F. | the weapon skill used |
| r | And when I'm ready, everything at once. Press R. | the ultimate used (a charged one counts) |
| fight | Something's coming. Put it all together. | both Light Brigands dead (spawned at the markers, level 1) |
| end | Well fought. That will do, for now. | 6 s, then saved + back to the Lobby |

- Steps are watched straight off the combat's own remote events (`CombatEvent` "M1Attack", `DodgeEvent`, `AbilityEvent` slots), so no combat script was changed.
- A step that isn't done within `HINT_EVERY` (15 s) is whispered again (its `hint`, or the line). A step lasts at least `MIN_STEP_TIME` (4 s) so the queued whispers never lag behind.
- **Only players sent for it** get the tutorial (TeleportData `tutorial`); in Studio it always runs. In Studio nothing is saved and the trip back to the Lobby only prints.
- Lobby side: `ServerScriptService.TutorialTeleport` (called from `Script`'s "ChooseClass"), skipped for anyone already saved as done and in Studio.

**Not yet:** the real lines; charms, Silver and the Safe Haven (Lukas ticked them for the tutorial, but they're run mechanics the arena leaves out); a player who left mid-tutorial isn't sent back on their next join; the Embracer and the forbidden tree don't do anything yet.
