In Enchanting Overhauled 3.0.0, stored enchantments are organized into a three-tier hierarchy of **Enchantment Sources**—ranging from fleeting single-use scraps to permanent, overleveled relics—scattered across vanilla dungeons, Librarian trades, and two overhauled Overworld structures.

---

## The Three Tiers of Enchantment Sources

| Source Item | Tag / Durability | Enchantment Capacity | Consumption Behavior | Visibility (Default) |
| :--- | :--- | :--- | :--- | :--- |
| **Enchanted Page** (`enchanting_overhauled:enchanted_page`) | `#enchantment_source/fleeting` | 1 enchantment at **Level I** | **Fleeting:** Always consumed in full and reverts to `Paper` after a single use. | Obfuscated (SGA runes) |
| **Enchanted Book** (`minecraft:enchanted_book`) | *Untagged* | Up to `3` enchantments (configurable) | **Selective:** Removes only the specific enchantment transferred/upgraded; reverts to `Book` once empty. | Obfuscated (SGA runes) |
| **Enchanted Tome** (`enchanting_overhauled:enchanted_tome`) | `#enchantment_source/persistent` | Up to `3` enchantments, often **overleveled** (`Max + 1`, e.g., Level IV) | **Persistent:** Never consumed in Altars, Lecterns, or Anvils. Fire-resistant. | Clear & legible |

<p align="center">
  <img src="https://i.imgur.com/J0c51eh.png" alt="Enchanted Page Tooltip" width="260">&nbsp;&nbsp;&nbsp;
  <img src="https://i.imgur.com/suz2DSM.png" alt="Enchanted Book Tooltip" width="260">&nbsp;&nbsp;&nbsp;
  <img src="https://i.imgur.com/V6TBy0O.png" alt="Enchanted Tome Tooltip" width="280"><br>
  <em><strong>Figure 1:</strong> Tooltip comparison across the three Enchantment Source tiers, from left to right: (a) Enchanted Page, (b) Enchanted Book, and (c) Enchanted Tome, illustrating dynamic Theme/School naming, SGA obfuscation on non-persistent sources, and clear precise descriptions on persistent Tomes.</em>
</p>

### Enchanted Tomes
* **Essential:** At least one Enchanted Tome is required to activate an **[Enchanting Altar](the-enchanting-altar)**.
* **Persistent:** Unlike Books and Pages, a Tome is **never consumed** when placed in an Altar's Source slot, a Lectern's Scribe source slot, or an Anvil.
* **Overleveled Power:** Looted, traded, and bartered Tomes can hold enchantments **one level above their natural maximum** (e.g. Level IV on Level III enchantments) when `tomes_have_greater_enchantments` is enabled (default).
* **Ascension via Scribing:** While Tomes cannot be crafted on a crafting table, you can ascend a regular Enchanted Book into an Enchanted Tome through **[Scribing & Lecterns](scribing-&-lecterns)**, purchase one from a Master **[Librarian](balance-&-progression-changes#librarian-villager-trade-overhaul)**, or hunt a living **[Enchanted Tome](flying-books-&-arcane-combat#telekinetic-bartering)** in structures.

### Enchanted Pages
* **Fleeting Catalysts:** Enchanted Pages hold a single enchantment at its minimum level (`Level I`) and revert into ordinary `Paper` when used.
* **Scribing Fuel:** Pages are the primary building blocks for assembling custom multi-enchantment books and overleveled Tomes at a **[Lectern](scribing-&-lecterns)**, and can also be produced by enchanting plain `Paper` at an Altar or striking open **[Flying Books](flying-books-&-arcane-combat#cover-shielding-vs-open-pages-vulnerability)** in combat.

---

## Dynamic Arcane Naming

All **Enchanted Tomes**, **Enchanted Books**, **Enchanted Pages** (as well as living flying book entities) automatically generate colored names reflecting their dominant **[Enchantment Theme](enchantment-themes-&-magic-schools#the-12-enchantment-themes)** and **[School of Magic](enchantment-themes-&-magic-schools#schools-of-magic--magic-cycles)** (weighted by cumulative enchantment levels):

| Dominant Theme | Dominant School | Generated Name Pattern | Example |
| :--- | :--- | :--- | :--- |
| Special Theme (non-Common) | Standard School | `<Theme> <Item> of <School>` | *Infernal Enchanted Tome of Transmutation* |
| Common Theme | Standard School | `<Item> of <School>` | *Enchanted Book of Obliteration* |
| Special Theme | Aberration (unassigned) | `Aberrant <Theme> <Item>` | *Aberrant Arcane Enchanted Page* |
| Common Theme | Aberration (unassigned) | `Aberrant <Item>` | *Aberrant Enchanted Book* |

---

## Vanilla Structure Loot Injections

With the built-in `enchanted_tome_loot_injection` and `enchanted_page_loot_injection` datapacks active (default), Enchanted Tomes and Enchanted Pages are injected directly into vanilla treasure chests (both allowing `#minecraft:treasure` enchantments):

| Rarity Tier | Target Vanilla Chests | Enchanted Tome Chance | Enchanted Page Rolls |
| :--- | :--- | :---: | :---: |
| **Rare** | Ancient City, Bastion Treasure, Buried Treasure, End City Treasure, Jungle Temple, Stronghold Library, Woodland Mansion | **45%** (`9 / 20`) | **2–4 Pages** (100%) |
| **Uncommon** | Desert Pyramid, Simple Dungeon | **16.67%** (`1 / 6`) | **1–3 Pages** (100%) |

*(Two additional loot tables—`common` (`5%` Tome / `1` Page) and `epic` (`80%` Tome / `3–5` Pages)—are bundled in the packs for custom datapack use.)*

---

## Overworld Structures

Enchanting Overhauled adds two procedurally degraded Overworld structures, both generating across **Mountain**, **Hill**, and **Forest** biomes (`#minecraft:is_mountain`, `#minecraft:is_hill`, `#minecraft:is_forest`) with spacing `80` and separation `15`.

Every generated instance rolls one of **5 equal-weight procedural degradation states** (20% each):
1. **Pristine**
2. **Weathered**
3. **Damaged**
4. **Collapsed**
5. **Ruined**

As degradation increases, procedural gradient processors progressively weather deepslate roofs, crack stone brick walls into cobblestone and gravel, break architectural framing, and introduce moss and overgrowth.

---

### Enchanted Library (`enchanting_overhauled:enchanted_library`)

Reworked from the legacy *Library Ruins*, the **Enchanted Library** is a compact arcane sanctuary guarded by a resident flying **[Enchanted Tome](flying-books-&-arcane-combat)** mob (spawning naturally inside the structure's piece bounding box).

<p align="center">
  <img src="https://i.imgur.com/s4cOARA.png" alt="Enchanted Library Exterior" width="350">&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://i.imgur.com/IrKnufd.png" alt="Enchanted Library Interior Cutaway" width="350"><br>
  <em><strong>Figure 2:</strong> Isometric renders of the reworked Enchanted Library: (a) exterior structure and (b) interior cutaway showing the central Enchanting Altar, bookshelves, decorated pots, loot chest, and lectern.</em>
</p>

#### Altar & Lectern Survival Rates
Depending on the library's rolled degradation state, its centerpiece Enchanting Altar has a chance to still be **Activated** (already holding an Enchanted Tome you can claim!) rather than Deactivated:

| Degradation State | Activated Altar (Has Tome) | Deactivated Altar | Lectern Missing |
| :--- | :---: | :---: | :---: |
| **Pristine** | **80%** | 20% | 40% |
| **Weathered** | **50%** | 50% | 45% |
| **Damaged** | **20%** | 80% | 50% |
| **Collapsed** | **10%** | 90% | 55% |
| **Ruined** | **5%** | 95% | 60% |

#### Enchanted Library Chest Loot (`enchanting_overhauled:chests/enchanted_library`)
* **Treasure Pool (1 roll):** `16.67%` **Enchanted Tome** (treasure allowed), `33.33%` **Enchanted Golden Apple**, `50%` nothing.
* **Arcane Pool (6–15 rolls + 5 bonus rolls):** `16.67%` **Enchanted Book**, `33.33%` **Enchanted Page**, `33.33%` `1–9` Bottles o' Enchanting, `16.67%` nothing.
* **Scribe Supplies Pool (3–8 rolls):** Books, Ink Sacs, Feathers, Paper, and Lapis Lazuli.

---

### Scribe's Rise (`enchanting_overhauled:scribes_rise`)

**Scribe's Rise** is a towering, procedurally assembled multi-story spire built with Enchanting Overhauled's custom `updating_jigsaw` structure engine so stairs, walls, fences, and glass panes connect seamlessly across modular floors.

<p align="center">
  <img src="https://i.imgur.com/CBJyhJN.png" alt="Scribe's Rise Isometric Render" width="320"><br>
  <em><strong>Figure 3:</strong> Isometric render of a procedurally assembled Scribe's Rise tower from foundation to spire roof.</em>
</p>

#### Modular Tower Sections
Each tower assembles five vertical tiers matching its rolled degradation state:
1. **Foundation** (Entrance hall & outer walls)
2. **Balcony** (Exterior overlooks & lookout chests)
3. **Gallery** (Pillar halls & portal alcoves with high-value arcane chests)
4. **Habitat** (Living quarters with windows, balconies, and battlements)
5. **Roof** (Spire summit hiding top-tier treasure chests and supply barrels)

<p align="center">
  <img src="https://i.imgur.com/AJQ8iyJ.png" alt="Scribe's Rise Entrance Interior" width="220">&nbsp;&nbsp;
  <img src="https://i.imgur.com/BgQ9DWo.png" alt="Scribe's Rise Balcony Interior" width="220">&nbsp;&nbsp;
  <img src="https://i.imgur.com/UVqs9OI.png" alt="Scribe's Rise Gallery Interior" width="220"><br>
  <img src="https://i.imgur.com/lk6Z4Fh.png" alt="Scribe's Rise Habitat Interior" width="220">&nbsp;&nbsp;
  <img src="https://i.imgur.com/r4x2f1I.png" alt="Scribe's Rise Roof Interior" width="220"><br>
  <em><strong>Figure 4:</strong> Isometric interior cutaways of the five modular Scribe's Rise floor sections, from bottom to top: (a) Entrance, (b) Balcony, (c) Gallery, (d) Habitat, and (e) Roof loft.</em>
</p>

#### Scribe's Rise Loot Tables (7 Containers)

| Container | Notable Loot Highlights |
| :--- | :--- |
| **Gallery Chest** (`gallery_chest`) | **16.67% Enchanted Tome**, **33.33% Enchanted Golden Apple**; 6–15 rolls of **Enchanted Books**, **Enchanted Pages**, and Bottles o' Enchanting; Amethyst Shards, Paper, Lapis Lazuli. |
| **Roof Chest** (`roof_chest`) | **16.67% Enchanted Tome**, **33.33% Enchanted Golden Apple**; Bottles o' Enchanting, Amethyst Shards, **Diamonds**, Clocks, Books, plus **1–2 guaranteed Enchanted Pages**. |
| **Balcony Chest** (`balcony_chest`) | Books, Feathers, Ink Sacs, Glass Bottles; **Spyglass** or **Compass**; **20%** chance for an **Enchanted Page**. |
| **Entrance Chest** (`entrance_chest`) | Paper, Leather, String, Ink Sacs, Torches. |
| **Entrance Barrel** (`entrance_barrel`) | Wheat, Apples, Sticks, Coal. |
| **Entrance Pot** (`entrance_pot`) | **Emeralds**. |
| **Roof Barrel** (`roof_barrel`) | Bread, Apples, Paper, Ink Sacs, Feathers. |

---

➡️ Next Page: **[The Enchant Menu](the-enchant-menu)**
