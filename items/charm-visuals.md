# Tier-3 charm visuals

Visuals for tier-3 charm passives, so the player can feel they've become stronger. Decided section by section with Lukas, then built one at a time.

Three kinds: **when the passive fires** (most), **stacks / building up**, and a few **always-on marks**. Keep always-on auras rare so four tier-3s don't become visual soup. Everyone sees the visuals (in PVP they tell you what an opponent carries) unless a row says owner-only.

## Power (locked in and built 2026-12-08)

**All seven built.** Server-side passives call `charmVisual(kind, ...)` in `ItemPassives` (fires `CharmVisualEvent` to every client). Code: `StarterPlayerScripts.CharmVisualsClient` draws every player's charm visuals from the attributes `ItemPassives` already sets on the Player; tuning numbers in `ReplicatedStorage.CharmVisualSettings`.

| Charm | Passive | Visual |
|---|---|---|
| **Executioner's Split** (built) | Executes enemies under 4% | **The guillotine (per Lukas).** Owner only, while your **next hit would execute** a target (another hit the size of its last one would leave it under 4%; never above 35% health): its **whole health bar** is marked (black plate, bright red rim; the enemy bar gets a full-width black track behind its red sliver) with a **white blade line** standing down its middle (through the PVP bar's crest). On the execute **everyone** sees the bar **cut** along that line: the blade flashes, sparks burst from the cut, the two halves snap apart (a clean gap at the cut) and drop away, the left a beat before the right; the normal death burst is skipped. (No tilt: nothing clips once rotated in a world billboard, tested; tilted halves each showed the whole bar.) the body gets the cut and dark flash too. Built: `CharmVisualsClient` restyles its own copy of `EnemyOverheadUI`'s `EnemyHealthBar` or `PlayerOverheadBars`' `PlayerOverheadBar`, and on `charmVisual "Execute"` copies the bar into two clipping halves; both bar scripts skip their burst when the humanoid has `Executed`. A PVP player with no bar on your screen gets a thin line down the body. |
| **Leviathan** (built) | +30% to enemies under 50% | Hits on enemies under 50% raise a deep-blue undertow swirl at their feet ("it only has to tire"). Built: two `Wave3` swirls (abyss blue on Glass, darkened per Lukas; then a slightly lighter inner one) spinning backwards and pulling inward as they fade over 0.55 s, over `GroundFogAir`'s flat wind spirals tinted blue; sized to the enemy; at most one every 0.15 s per enemy. |
| **SkyShatterer** (built) | First attack on each enemy +50% | **Ash shatter.** f0–4: the struck enemy flickers dark greys and dark powder blue. f4–14: that shell shatters into ashy black and powder-blue shards that crumble to ash. f10–40: ash-black tethering nerves (the Panic warning's crimson tethers, recoloured, moving frantically) whip around the target, then thin out. No lasting scar. Built: the passive fires `charmVisual "Shatter"` on each first hit; a Highlight flickers through the greys and powder blues for 4 frames, 16 slate wedge shards fly out and fall for 10 frames, each crumbling into an ash puff; at f10 the nerves are `PanicWarning.Play` with a new optional `look` (ash colours, no flicker, silent, 1.6× shake, thinning out over the last 0.25 s) for 30 frames. Skipped if a real Panic warning is playing on the enemy, so the tell is never cut off. |
| **Suit of Kanins** (built) | Weapon hits stack +5% to +30%, reset after 3 s | **Fading from sight.** Body AND weapon flicker between solid and translucent; more stacks = faster flicker and deeper fades, capped at 50% transparency (PVP readability). While translucent, thin anime flash-step lines streak inside the silhouette (along movement; down the body when standing), more and longer with stacks. On reset it calms back to solid. Everyone sees it, the player included. Built: reads `KaninsStacks` (0–6); the fade is noise sharpened into dips (1.5 to 7 flickers/s with stacks) on every part and decal's `LocalTransparencyModifier` (skipped when your own camera is zoomed right in); the streaks are stretched sparkle particles on the torso and limbs, pulled behind the movement (or down), only while faded. |
| **Dragon Slayer** (built) | +20% damage to beasts | **Beast fury.** A fire aura flickers up once you hit a beast and stays while you keep hitting beasts (fades ~4 s after the last beast hit). Each hit on a beast flashes it red. Beasts = exactly the enemies the +20% applies to (`IsBeast`: Zev, Dohv, Corrupted Dohv). Built: the passive stamps `BeastFuryAt` on the player and fires `CharmVisualEvent` "BeastFlash" each beast hit; the client lights fire on the torso, head and limbs (Roblox's fire and spark textures) with a warm light, and flashes the beast with a red Highlight (0.22 s fade). |
| **Reflector of Light** (built) | After 5 s without attacking, the next attack deals True damage | **Light passing through.** Gathering (changed per Lukas: an outline, not a line on the weapon): a white outline stroke builds around the whole player, weapon included, over the 5 s. Ready: the stroke is fully drawn, with a quiet pulse. The strike: an **impact frame** inspired by SilverFlash's mode, a few frames of half-inverted world in cold white (not its yellow) with the target's outline flashed white, snapping straight back (no long wash, it can fire every few seconds); on the attacker's screen, and the target's too if a player. No impact burst: a clean white line passes straight through the target, with a bright flare out the far side. Built: the passive stamps `ReflectorChargeAt` on every attack (the client builds a white Highlight outline from it, no fill); when a strike starts it notes the striker, and `MarkTrueStrike` fires `charmVisual "TrueStrike"` (target, striker) once per target per strike. The impact frame is a ColorCorrection (contrast -1.35, saturation -0.85, cold-white tint) for 0.08 s; the target gets a white Highlight, a neon line runs through it along the striker's direction, and white sparks flare out the far side. |
| **Yosher's Memorial** (built) | Damage taken stored as up to +20% damage, fades 5 s after last hit taken | Raam's R aura (`OverloadingEssence`), **recoloured pale ash grey** so it doesn't look like Raam's R. Appears once any bonus is stored, grows with it to full at +20%, fades with it. Built: reads the Player's `MemorialEssence` (0–20); the two crimson `Aura` emitters become ash grey (LightEmission 0.35); emitter rates scale from 30% at the smallest bonus to 100% at +20%. |

## Still to decide

Destruction, Invulnerability and Momentum. First suggestions (not locked):

| Charm | Suggestion |
|---|---|
| Angel Flames | White-gold burn bound by thin chain-like bands of light |
| Idol's Stamp | Faint seal on the casting hand; magic hits sometimes stamp it at the impact |
| Ishdam's Scriptures | Script lines orbiting slowly, more as Essence capacity grows |
| Needle and Bloom | Under 50% HP, petals bloom on you; magic hits leave small blooms |
| Opharim's Blessing | While charged, a small Opharim light at your shoulder; released on the next magic attack |
| Witch's Eye | Eye sigil blinks on the ability icon and at the character's eyes on the fast refresh |
| Ziel's Thrash | Cloudy-yellow mark fills on the target during the window, then pops |
| Chieftain's Marking | War paint, one new mark per boss slain |
| Fathering Wrath | (no suggestion yet) Per 20% health lost: +15% PhysRes, +10% damage |
| Cursed Plates | Ghostly plates fade on when a resistance doubles (violet magic, rusted grey physical) |
| Divine Restraints | Chains of light lash out to the enemies it burns |
| Living Roots | Roots whip to the attacker on a reflect; bark flecks block a lifesteal |
| Sturla's Rehem | Earth and roots grip the feet for the 1 s root, dull impact flash |
| Cleansing's Way of Flash | White glint on the weapon while primed; flash streak and afterimage on the empowered M1 |
| Core Outbreak | Heartbeat glow in the chest, brighter and faster per Essence tier |
| Embracer's Contract | Wisp from each kill into you (red phys / blue magic); shadow double on big feeds |
| Thrill's Desire | Gold sparks on high rolls, dull grey whiff on misses |
