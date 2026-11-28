# Danial: "Inquisitor" (dev spec)

- Lukas's **second dev spec**, like Authan: Personal tier, granted only to his account (`PERSONAL_CLASSES` in the Lobby's `ServerScriptService.Script`), never in Convoke.
- **Affinity:** Gauntlet (his silver gauntlet), but like Authan he has **no weapon lock** (`anyWeapon = true`): he can equip any owned weapon.
- **Becomes him completely:** `SpecialCharacterLooks` with `full = true`. Unlike Authan (outfit only, own hair and skin kept), *everything* comes from his rig: every accessory is removed (hair too), his Body Colors replace the player's skin, the player's face is removed, and his head (invisible head + FakeHead mesh, Pure White Hood, The Savior's Mask) and all welded gear go on.
- **Rig:** `ReplicatedStorage.ClassOutfits.Danial` (both places), copied from the Session's Navat Safe Haven Danial NPC (`Danial(CraftsMan)`). Session `SoulPreviewModels.Danial` is the same rig. Lobby `Workspace.Danial` + `DanialsCamera` is his Character Page preview.
- **Stats:** Fahlon's (placeholder, `BASE_STATS.Danial = table.clone(BASE_STATS.Fahlon)`).
- **Animations:** Ziel's idle, walk and jump (both are Cleansers). Not Ziel's prayer (that's his passive's).

## Kit (placeholder)
- A **copy of Fahlon's kit** (Sharp Eyes included). His own copy in the Session, so editing it doesn't touch Fahlon. Tooltips, charm recommendations and the crafting-book section follow Fahlon's.

## Lore
See [lore/characters.md](../lore/characters.md#da-at-rav) and [hidden lore](../lore/hidden-lore.md#danial). In Story he is also the Navat Safe Haven's craftsman (second stage), there to inspect the corrupted phenomenon.
