# Small inventory: materials & edibles

A separate small inventory holds crafting materials and edibles (`SmallInventoryItemDefinitions`).

| Item | Category | Buy | Sell | Use / source |
|---|---|---|---|---|
| Wood | Material | 16 | 16 | Tier-1 recipes. Dropped by Imbedded Tree Totems (1, plus a 50% chance of a second). |
| Rock | Material | 10 | 10 | Tier-1 recipes. |
| Hide | Material | 20 | 20 | Tier-1 recipes. Zev drop 1, Dohv drop 3. |
| SilverOre | Material | 50 | 50 | Tier-1 recipes. Named this way so it isn't confused with Silver (the currency). Materials themselves aren't craftable (SilverOre from Rock was removed). |
| BeastHeart | Material | — | 50 | Sell item. Zev 10%, Dohv 20%. |
| HolySupper | Edible | 30 | 15 | Eat: +150 Essence, +60 HP ("a modest, blessed meal"). |

## Drops (`EnemyDropDefinitions`)
- **Silver**: every enemy with an EXP value drops Silver worth a multiple of its EXP (e.g. Light Brigand 30–60, Heavy 68–135, Zev 23–45, Dohv 90–180, Totem 30–60). In co-op every member gets the full drop.
- **Brigands** (all variants): 30% Pardian Coin, 30% Training Sword (separate rolls), plus their own charm: Light **15% Ankle Weight**, Medium **15% Royal Tailor's Thimble**, Heavy **20% Leather Wrap**.
- **Zev:** 1 Hide + 10% Beast Heart + **10% Ankle Weight**. **Dohv:** 3 Hide + 20% Beast Heart + **15% Vitality Charm** + **15% Leather Wrap**. **Totem:** 1–2 Wood + **15% Essence Bark**.
- **Rare tier 2s from normal enemies**: Light Brigand **4% Kanin Field Knife**, Medium **4% Forest Cairn Stone**, Heavy **4% Iron-Willed Plate**, Zev **3% Fever of the Hunt**, Dohv **3% Dohv-Hide Harness**, Totem **4% Pentagon Pendant**.
- **Elites drop a tier 2** (20% each): Dohv(Corrupted) **Dohv-Hide Harness** (plus the Dohv's Hide and Beast Heart), Sufferer **Forest of Life Salve**, Host **Cleanser's Mantle**.
- Charm drops were added 2026-12-21 (per Lukas: charms only from shops felt too mechanical). All chances are placeholders. Item drops go to whoever lands the killing blow. Tier 3s never drop; the strongest are sealed behind bosses ([charms.md](charms.md#tier-rules)).
