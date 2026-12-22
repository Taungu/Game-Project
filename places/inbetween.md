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

**Place settings must match the Session's:** `StarterPlayer.EnableMouseLockOption = false`. With Roblox's own Shift Lock on, Shift is eaten by it, the game's own Shift Lock (CameraLockOnScript) never turns on, and dodging (a Shift Lock move) can't happen. Fixed 2026-12-21. (`Workspace.StreamingEnabled` also differs: on in the Session, off here.)

**Its own copies.** The Inbetween now has its own copy of the combat code. A change to combat in the Session does **not** reach it by itself; mirror it by hand (like the Lobby/Session shared modules), or paste the changed scripts again.

Added for the Inbetween:
| Piece | What it does |
|---|---|
| `ServerScriptService.InbetweenSession` | What the Session's `SessionServerScript` used to set: Workspace `GameMode = "Story"`, `SessionModeResolved`, `Inbetween = true`, and each player's `InSession` (M1, dodge and abilities check it) |
| RemoteEvents `EssenceDropEvent`, `NPCDialogueEvent`, `NPCDialogueChoiceEvent`, `PathTransitionEvent` | Made by removed Session scripts; kept clients wait on them |
| `ReplicatedStorage.TutorialDefinitions` | The tutorial's steps, lines and numbers (data only) |
| `ServerScriptService.TutorialServer` | Runs the tutorial |

## The first-join tutorial
**Flow:** a brand-new player presses Play in the Lobby → the intro cutscene → the class selection scene with the Embracer → they choose their first Soul → the scene zooms into the Embracer's void and fades to black → the Lobby's `TutorialTeleport` sends them to a **reserved** Inbetween server of their own (`TeleportData { tutorial = true }`) → the tutorial → saved as done (DataStore `TutorialProgress`, key `u_<userId>`) → back to the Lobby.

**Guide:** the player's **own Soul**, in Soul whispers. Lines from Lukas (2026-12-21), all listed in [lore/game-dialogue.md](../lore/game-dialogue.md); numbers are placeholders (`ReplicatedStorage.TutorialDefinitions`).

| # | Stage | What happens |
|---|---|---|
| 1 | Wake | A dark purple, half see-through **aura** (highlight + faint purple light, `AURA`) so they can see in the dark; it **bursts and vanishes when they take the fruit**. No weapon (player attribute `TutorialWeapon = ""`). The Soul sends them to the tree. No walking lesson |
| 2 | Echoes | **Halfway** to the tree (`ECHO_TRIGGER_SHARE`, once the Soul has finished talking; never later than `ECHO_TRIGGER_DISTANCE` 120 studs from it) they're held still, turned round and the camera swings over their shoulder: 3 **echoes** (Deceased turned **dark purple neon**, `ECHO_COLOR`; **harmless**: their swings do no damage and no infestation (`Harmless` attribute, read by `EnemyHitHooks` and DeceasedAI); they fight with the **Brigand minds** like in the Session (a knife echo can still grab, harmlessly); **4x health**, `ECHO_HEALTH_MULT`; their rise animation + ground impact) climb out of the ground behind them |
| 3 | Weapon | **From the halfway point until the weapon is in hand and "You've got taste" has been read, the player is held still and can't fight** (M1, abilities and dodge off: `InSession` false), and the echoes wait. Beats in `WEAPON_BEATS`. The Soul conjures it: its **icon flashes on screen** (its 3D model, framed like the Character Page's weapon slots, gold light, a white flash; `WEAPON_FLASH`), then it's in their hands. A random **3★ weapon of their Soul's weapon type** (lent for the tutorial only, `KEEP_WEAPON = false`) |
| 4 | Lessons | The first fight: M1, F, E, Q, R, one whispered lesson at a time (each moves on when done, or after 14 s). The echoes die like any enemy (lessons stop when they're dead), and the **player can't die in the echo fight** (health stops at 20%, `ECHO_FIGHT_HEALTH_FLOOR`) |
| 5 | Fruit | Echoes gone → the red fruit gets a "Take" prompt |
| 6 | Tree | Cutscene: everything of the tree turns black and fades away, leaving the **black orb** that was inside it (Waste Walker's core). The orb throbs, then his body appears folded round it and **Lukas's formation animation** (`rbxassetid://116905940681188`, "Waste Walker formation" in monster animations) unfolds him into a kneeling, twisted heap; he holds its last frame and **slowly returns to his idle** (3 s). The screen **rumbles** a little while he forms; once he's done the camera **pushes in on his head**, holds, fades to black, and the fight starts as it comes back. (A boss with no orb, like the stand-in, climbs out of the ground instead.) |
| 7 | Waste Walker (**not a fight**) | The player stays **frozen from taking the fruit until they dodge** (through the cutscene, the close-up and his stomp). He charges a **stomp**; at its top he and the player **freeze** (colour drains) until they dodge (right click works without Shift Lock here: `DodgeWithoutShiftLock`); the stomp lands where they stood. Then he **walks slowly at them** while his **core charges**: white charge lines (Danial's R charge-up texture) pour into his orb, more and faster, the orb swells and glows, the ground rumbles harder (`BOSS_SCENE`, `CORE_CHARGE`) |
| 8 | The blow | Out of nowhere it **blows**: a white burst and straight into black (the player is killed behind it). **"COME HOME"** shakes violently (white, Fondamento, big), then a white flash out of the darkness and they're standing at the spawn, respawned (a scene will go here later); then saved and back to the Lobby (`COME_HOME`). The "won" ending (`END_TEXT.won`) can't happen any more |

| Piece | Role |
|---|---|
| `ReplicatedStorage.TutorialDefinitions` | Every line, number and position |
| `ServerScriptService.TutorialServer` | Runs the stages, spawns the echoes and boss, the dodge pauses, save + teleport |
| `StarterPlayerScripts.TutorialClient` | The look-behind camera, the tree cutscene camera, the end fade + text (`RemoteEvent TutorialEvent`) |
| `Script` (edited) | Honours the `TutorialWeapon` attribute; `ServerScriptService.RefreshWeaponVisual` (BindableEvent) re-applies the weapon |
| `WeaponDefinitions.GetTier` (new, Inbetween only) | A weapon's star tier |

**The boss: Waste Walker** (`ReplicatedStorage.Enemies["Waste Walker"]`, 37 studs tall, unique like Valrek but with a real AI).
| Piece | Role |
|---|---|
| `ReplicatedStorage.WasteWalkerDefinitions` | Animation slots for attacks/death (empty until animated), walk speed 7, attacks, the walk's numbers (`PROCEDURAL`) |
| `ServerScriptService.WasteWalkerAI` (+ `WasteWalkerBrain` in the model) | Slow lumbering walk to his target, plants and attacks. Placeholder moveset: **Swipe** / **Slam** in turn, **Stomp** when you're under him. Red ground warning while he winds up: **off** (`TELEGRAPH = false`). Sets `ActiveAttack`; the windup clock stops while `TutorialPaused` |
| `StarterPlayerScripts.WasteWalkerProceduralAnim` | **His walk + idle, done in code: LOCKED IN (2026-12-21)** (slumped, slow heavy steps, arms hanging and swinging loose; his body sits exactly as low as the standing leg reaches, heel or toe, so a foot is always on the ground and he sinks onto each footfall). Client-side because `Motor6D.Transform` doesn't replicate. Steps aside while an attack is playing (`ActiveAttack`). Joints it never poses (hands, fingers) are eased back to rest after an animation, so none stay in its last frame. `PROCEDURAL.ENABLED = false` hands walking back to `ANIMS.Walk`/`Idle` clips |
| **Stomp (code-made, 2026-12-21)** | `WasteWalkerDefinitions.PROCEDURAL_ATTACKS.Stomp`: keyframes layered on his idle. Weight onto the left leg, right leg up ~7 studs with arms out (0–0.82 s, a beat at the top), slammed down at 1.0 s (= hitAt) with the whole upper body dropping ~6 studs, holds, settles by 1.8 s. Dust/debris (`GroundImpact`) at the foot, and a short camera shake for players within 60 studs. Any attack with an empty `anim` and a `PROCEDURAL_ATTACKS` entry is done this way |
| `ServerScriptService.WasteWalkerPreview` | **Studio only**: one Waste Walker (no AI) pacing in front of the spawn, while the script's `On` attribute is true |
| `EnemyDefinitions["Waste Walker"]` | Health 900, damage 90, stagger 8, exp 0 (placeholders) |

Orb entrance: Waste Walker is placed at the tree before it fades, held on frame 0 of the formation animation (orb ~11.5 studs up, inside the trunk), everything hidden except his orb (`TutorialDefinitions.ORB_PARTS`). His model's `Forming` attribute is true while the animation has him; then `ReturnTime` tells his code idle to blend from the animation's held last frame into the idle. Timing: `RUMBLE_STRENGTH`/`RUMBLE_SPEED`, `HEAD_PUSH`/`HEAD_HOLD`/`HEAD_DISTANCE`, `FIGHT_FADE_OUT`/`FIGHT_BLACK`/`FIGHT_FADE_IN`, `ORB_HOLD`, `ORB_PULSE`, `REVEAL_TIME`, `FORMATION_SPEED` (1 = as animated, 1.95 s), `FORMATION_RETURN_TIME`. The animation has to be owned by the game's owner (user/group) to load on live servers.

Rig fixes made on 2026-12-21: his HumanoidRootPart faced **backwards** (he'd have walked backwards), so it was turned 180° (the body didn't move); the Humanoid is set to **R15** with HipHeight 20.95 (his legs aren't R6 "Left/Right Leg"); each lower arm had two Motor6Ds (from the shoulder *and* from the welded upper-arm bone): the bone ones are **disabled** (attribute `Note`), as two motors on one part fight when animated.

- Steps are watched straight off the combat's own remote events (`CombatEvent` "M1Attack", `DodgeEvent`, `AbilityEvent` slots).
- **The Soul's pacing** (tutorial only): lines hold `WHISPER_HOLD` (2.2 s, elsewhere 4.5) and dissolve faster; a line gives way early (after 0.8 s) when the next one is waiting, so the Soul keeps up with the scenes; lines in a row follow once the last has been read (`WHISPER_MIN_GAP` + length / `WHISPER_READ_SPEED`). Done through an optional `opts` on `SoulWhisper.SayText` (Inbetween copy) and `SoulWhisperClient`. "That's..." comes the moment Waste Walker is standing (end of the return to idle), right before the close-up on his head.
- **Cutscene cameras vs Shift Lock:** TutorialClient sets the LOCAL player's `InCutscene` while it has the camera, which pauses CameraLockOnScript's Shift Lock / lock-on camera (the Session's cutscenes do the same), and hands back the camera type it found (Shift Lock runs as Scriptable).
- **Studio testing:** tick `SkipToFruit` on `ServerScriptService.TutorialServer` to start armed by the tree (skips the walk and the echoes). Holding the player still marks their character `InCutscene`, so FreezeWatchdog leaves them alone.
- In Studio it always runs; nothing is saved and the trip back to the Lobby only prints. The tree only comes back when the server restarts (every tutorial has its own server).

**Not yet:** the real lines and end text; Waste Walker's attack animations and real moveset; keeping the weapon; charms, Silver and the Safe Haven; a player who left mid-tutorial isn't sent back on their next join; the Embracer doesn't do anything yet.
