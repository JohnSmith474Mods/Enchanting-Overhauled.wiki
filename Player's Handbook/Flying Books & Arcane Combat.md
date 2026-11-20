The ancient manuscripts of Minecraft are no longer content to gather dust on shelves. Enchanting Overhauled 3.0.0 introduces two autonomous flying hostile mobs—the **Enchanted Tome** and the **Enchanted Book**—complete with stealthy altar deception, armor pacification, cover shielding, telekinetic bartering, minion summoning, **Magic Missiles**, **Mirage** decoys, and School-based **AI Spellcasting**.

---

## Entity Overview & Stats

<p align="center">
  <img src="https://i.imgur.com/Krqcwrf.png" alt="Enchanted Tome Entity" width="210">&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://i.imgur.com/R8KhEoX.png" alt="Enchanted Book Entity" width="210"><br>
  <em><strong>Figure 1:</strong> Autonomous flying book entities: (a) Enchanted Tome and (b) Enchanted Book.</em>
</p>

| Property | Enchanted Tome (`enchanting_overhauled:enchanted_tome`) | Enchanted Book (`enchanting_overhauled:enchanted_book`) |
| :--- | :---: | :---: |
| **Max Health** | `40.0` (20 Hearts) | `20.0` (10 Hearts) |
| **Base Armor** | `12.0` (`20.0` when cover closed) | `4.0` (`12.0` when cover closed) |
| **Flight / Move Speed** | `0.5` / `0.25` | `0.5` / `0.25` |
| **Follow Range** | `32` blocks | `32` blocks |
| **Immunities** | Fire, Explosions, Fall, Freezing, Magic Missiles, Poison, Regeneration, Oozing, Infested | Fall, Freezing, Magic Missiles, Poison, Regeneration, Oozing, Infested |
| **Persistence** | **Permanent** (never despawns naturally) | Despawns naturally unless named; summoned minions shelve back into bookshelves after 60s |
| **Spawn Egg** | Deep Plum & Arcane Purple | Leather Brown & Crimson |

*(All base attributes are configurable under `global.entity.*` in **[Player Config](player-config#entity-globalentity)**.)*

### Where They Spawn
* **Enchanted Libraries:** Resident **Enchanted Tomes** spawn naturally inside the structure bounding box (density-gated so no more than 3 unnamed Tomes crowd a 48×32×48 volume).
* **Stronghold Libraries:** Both **Enchanted Tomes** (weight `2`, group `1`) and **Enchanted Books** (weight `12`, group `1–3`) spawn inside Stronghold Library rooms and near bookshelves/lecterns within Strongholds.
* **Natural Biome Spawns:** **Enchanted Books** can also spawn naturally as monsters (weight `5`, group `1–4`) in biomes added to the `#enchanting_overhauled:spawns_enchanted_book` biome tag.
* **Summoned Minions:** Enchanted Tomes summon **Enchanted Book** minions directly out of nearby bookshelves!

---

## Behavior & Interactions

### Armor Pacification
Unprovoked flying books recognize fellow practitioners of the arcane: if you are wearing **at least one piece of enchanted armor** (in any armor slot), unprovoked Enchanted Tomes and Enchanted Books will **ignore you**!

Attacking a book provokes it for **30 seconds (`600` ticks)** and rallies all allied flying books (`#enchanting_overhauled:enchanted_tome_allies`) within 16 blocks.

### Roosting & Altar Deception
When idle, flying books seek perches within 24 horizontal / 12 vertical blocks according to strict priority:
1. **Altar Vigil (Tomes Only):** Idle Enchanted Tomes roost atop a **Deactivated** or **Disturbed Enchanting Altar**, opening and turning their pages to **disguise themselves as an ordinary activated table book** whenever a player approaches within 3 blocks!
   * While disguised, the Tome will not attack immediately. However, if a Survival player lingers within 3 blocks for **60 seconds (`1200` ticks)**, its patience runs out—it abandons the Altar for 30 seconds and becomes hostile!
2. **Empty Lecterns:** Idle Tomes and Books perch neatly atop empty Lecterns, aligning with the Lectern's facing direction.
3. **Bookshelf Perusal:** Books rest with closed covers atop Bookshelves and Chiseled Bookshelves.

### Cover Shielding vs. Open-Pages Vulnerability
Pay close attention to whether a flying book's covers are **closed** or **wide open**:

* **Closed Cover Shielding:** While resting, scouting, dashing, or closed between casts, flying books gain **`+8` bonus Armor** (total 20 on Tomes, 12 on Books), **deflect arrows and projectiles** back at half velocity for **0 damage**, and take **50% reduced damage** from all other hits!
* **Open-Pages Vulnerability & Page Shedding:** Every hit against a flying book has a chance to knock loose an **[Enchanted Page](enchantment-sources-&-structures#enchanted-pages)** (`yield = damage × 0.05 + lootingLevel × 0.15`). Striking a book while its **pages are wide open** (such as while chanting a spell or summoning minions) **doubles (`2×`) the Page shedding yield**!

### Death Drops
* **Equipped Book / Tome:** **`18%` chance** to drop the entity's actual **Enchanted Tome** or **Enchanted Book** (carrying the exact Theme, School, and enchantments that defined its identity and name).
* **Shed Enchanted Pages:**
  * **Enchanted Tome:** Drops `1–3` Enchanted Pages (`+ 0..Looting`).
  * **Enchanted Book:** Drops `1` Enchanted Page (`+ 0..Looting`).

### Minion Summoning
An **Enchanted Tome** near any Bookshelf, Chiseled Bookshelf, or Lectern (`#enchanting_overhauled:enchanted_book_idle_target`) can fly over and chant for 2–3 seconds to summon **`1–3` Enchanted Book minions** (capped at 3 active minions within 28 blocks):
* **Theme Inheritance:** `72%` chance to share the Tome's Enchantment Theme (otherwise random).
* **Cycle Inheritance:** `75%` chance to belong to the same **Magic Cycle** as the Tome's School (otherwise random).
* Once combat ends and 60 seconds pass without a target, surviving minions gracefully fly back and **shelve themselves** into a nearby bookshelf.

---

## Telekinetic Bartering

Unprovoked **Enchanted Tomes** can be bartered with to enchant gear or conjure themed Pages, Books!

1. Ensure the Tome is **not provoked** (wear a piece of enchanted armor if needed).
2. Deliver **two items**—either by **right-clicking the Tome** directly or **dropping them within `6` blocks** so the Tome pulls them in telekinetically:
   * **1× Fuel:** `Lapis Lazuli` (`#enchanting_overhauled:enchanting_fuel`).
   * **1× Catalyst:** Either an **[Enchant Recipe](the-enchant-menu#enchant-recipes)** input (`Paper`, `Book`, or optional `Golden Apple` / `Splash Potion`) OR any unenchanted enchantable tool, weapon, or armor piece.
3. The Tome waits up to **10 seconds (`200` ticks)** for the second item, then channels for **3 seconds (`60` ticks)** before dropping the result:
   * **`Paper` → `Enchanted Page`** matching the Tome's enchantments / Theme & School.
   * **`Book` → `Enchanted Book`** holding 1–2 enchantments matching the Tome's Theme & School.
   * **`Golden Apple` / `Splash Potion`** *(if optional packs enabled)* → **`Enchanted Golden Apple`** / **`Bottle o' Enchanting`**.
   * **Unenchanted Gear → Enchanted Gear** imbued from the Tome's held enchantments (or a Theme/School match at Level I).

If the Tome cannot find any compatible enchantment for the catalyst, it spits both items back out and enters a 15-second cooldown.

<p align="center">
  <img src="https://i.imgur.com/yllnICg.png" alt="Enchanted Tome Telekinetic Bartering Animation" width="320"><br>
  <em><strong>Figure 2:</strong> Animated isometric render of an Enchanted Tome mid-barter, orbiting a Lapis Lazuli fuel item and a Netherite Sword catalyst.</em>
</p>

---

## Combat Mechanics: Magic Missiles, Mirages & AI Spells

### Magic Missiles (`enchanting_overhauled:magic_missile`)
Offensive projectile spells are delivered via gravity-free **Magic Missiles** that lead moving targets and deploy their impact spell field on hit.

* **Damage by Difficulty:** Easy **`2.0`** · Normal **`4.0`** · Hard **`6.0`**.
* **Headshot Critical Hits (`1.5×`):** A Magic Missile striking the upper head region of a target (`height >= 0.8` blocks) lands a critical hit for **Easy `3.0` / Normal `6.0` / Hard `9.0`** damage with crit particles!
* **Death Message:** *`<Player> thought the sword was mightier than the pen.`*
* Flying books (`#enchanting_overhauled:immune_to_magic_missile`), Creepers, and allied Mirages are immune to Magic Missiles.

### Mirage Decoys (`enchanting_overhauled:mirage`)
Summoned by the Deception spell `illusory_copy` (or custom datapacks using `enchanting_overhauled:summon_mirage`), **Mirages** form a spinning orbital ring (`1.65`-block radius around flying books) that perfectly mirrors the caster's 3D model and animations.

* **Aggro Redirection:** Hostile mobs within 16 blocks targeting the caster are redirected to attack a random Mirage instead.
* **Fragile Illusions:** Mirages have `1.0` HP and shatter instantly on any damage into poof & Standard Galactic Alphabet rune particles.

### AI Spellcasting & The 9 Default Spells
In combat (on Easy, Normal, or Hard), flying books chant for **2 seconds (`40` ticks)** before casting spells weighted by their School and Theme affinities:
* **Primary School Match:** **`3×` weight**
* **Same Magic Cycle Sibling:** **`2×` weight**
* **Exact Non-Common Theme Match:** additional **`3×` weight** (up to `9×` total)
* **Role Bonuses:** Casting a **Defensive** spell grants **`+4` Absorption HP**; casting a **Supportive** spell inflicts **Weakness II** (30s) on hostiles or grants **Resistance I** (30s) to allies.

*(Defined in the default-active `ai_spells` datapack.)*

| Spell ID | Magic School | Role & Delivery | Min Difficulty | `mobGriefing` | Effect Summary |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`detonate`** | *Obliteration* | Offensive · Projectile | Normal | No | Lingering 3.2s blast zone pulsing non-destructive explosions (radius 3 on Normal, 5 on Hard); spares allies/neutrals. |
| **`hold`** | *Coercion* | Offensive · Projectile | Easy | No | 4-block sphere lasting 3s applying extreme Slowness, Mining Fatigue, Weakness, and **Absolute Stasis**. |
| **`gust`** | *Translation* | Offensive · Projectile | Hard | No | 3-block wind vortex pulsing radial knockback (`strength 8.0`) and `2.0` wind charge damage for 3.4s. |
| **`deflect_projectiles`** | *Abjuration* | Defensive · Self | Normal | No | 30-second self-aura (6-block cube) repelling incoming `#minecraft:impact_projectiles` away from the caster. |
| **`illusory_copy`** | *Deception* | Defensive · Self | Easy | No | Summons **3 orbital Mirage decoys** for 30 seconds that redirect nearby mob aggro. |
| **`icy_tomb`** | *Conjuration* | Defensive · Direct | Hard | No | Encases the target in temporary Powder Snow, Packed Ice, and Ice for 6–8 seconds before melting away. |
| **`heal`** | *Perpetuation* | Supportive · Ally | Easy | No | Restores **`12.0` HP** (6 Hearts) to allied flying books and non-hostiles in a 2-block area. |
| **`forecast_lightning`** | *Divination* | Supportive · Direct | Easy | **Yes** | 3.2s pulsing 4-block storm granting **Speed I** & **Strength I** to allies while calling down **Lightning Strikes** on enemies. |
| **`sinkhole`** | *Transmutation* | Supportive · Direct | Hard | No | Temporarily opens a 16-block-deep pit beneath the target for 3 seconds before the terrain restores itself. |

---

➡️ Next Page: **[Balance & Progression Changes](balance-&-progression-changes)**
