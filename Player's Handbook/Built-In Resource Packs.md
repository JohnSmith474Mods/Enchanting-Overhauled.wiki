Enchanting Overhauled 3.0.0 decouples its features into **13 modular built-in data packs** and **1 built-in resource pack**. You can toggle them per world through Minecraft's standard Data Pack / Resource Pack screens, or control their global default activation behavior under **`Global → Built-in Resources`** (`global.resource.*`) in **[Player Config](player-config#built-in-resources-globalresource)**.

---

## Pack Inclusion Modes (`PackInclusionType`)

Every built-in pack is controlled by a `PackInclusionType` property with three states *(changes take effect on game restart / world creation)*:

* **`OPTIONAL`:** Available in the Data/Resource Pack menu, but disabled by default until manually enabled by the player or modpack creator.
* **`ACTIVE`:** Enabled automatically for new worlds (and auto-injected on the client for resource packs), but players may still disable it manually.
* **`REQUIRED`:** Forced active on all worlds and cannot be disabled.

---

## Built-In Resource Pack (1)

| Pack ID | Display Name | Default | Config Key (`global.resource.*`) | Contents |
| :--- | :--- | :---: | :--- | :--- |
| `enchanting_overhauled:assets/enchanting_altar` | **Enchanting Altar Assets** | **`ACTIVE`** | `enchanting_altar_pack_inclusion_type` *(shared with data pack)* | Replaces vanilla Enchanting Table textures with Enchanting Overhauled's crying obsidian, amethyst corner, and crimson carpet Altar visuals. Auto-enabled on client launch whenever `enchanting_altar_pack_inclusion_type != OPTIONAL`. |

---

## Built-In Data Packs (13)

### Gameplay & Mechanics Packs

| Pack ID | Display Name | Default | Config Key (`global.resource.*`) | Contents |
| :--- | :--- | :---: | :--- | :--- |
| `enchanting_overhauled:data/enchanting_altar` | **Enchanting Altar Data** | **`ACTIVE`** | `enchanting_altar_pack_inclusion_type` | Replaces the vanilla Enchanting Table crafting recipe with Deactivated & Disturbed Altars, adds the `Enchanting Unlocked` and `Look... Away...` advancements, and updates Enchanted Library processors to place Deactivated Altars instead of removing broken tables. |
| `enchanting_overhauled:data/scribe_menu` | **Scribe Menu Data** | **`ACTIVE`** | `scribe_menu_pack_inclusion_type` | Adds `minecraft:enchanted_book` and `enchanting_overhauled:enchanted_tome` to `#minecraft:lectern_books`, enabling **[Scribing & Lecterns](scribing-&-lecterns)**. |
| `enchanting_overhauled:data/adapted_enchantments` | **Adapted Enchantments Pack** | **`ACTIVE`** | `adapted_default_enchantments_pack_inclusion_type` | Rebalances all 42 vanilla enchantments to Max Level III with diminishing-returns scaling, Chestplate-only stackable protections, unified melee/ranged compatibility, and dynamic tooltip pointers. |
| `enchanting_overhauled:data/configurable_adapted_enchantments` | **Configurable Enchantments Pack** | **`OPTIONAL`** | `configurable_adapted_default_enchantments_pack_inclusion_type` | Identical 42 adapted vanilla enchantments, but powered by **Enchantment Core's** configurable codecs—exposing every enchantment's `max_level`, `weight`, `anvil_cost`, costs, supported items, slots, and effect scaling directly inside the in-game **`Enchantment`** config category! |
| `enchanting_overhauled:data/enchantable_golden_apples` | **Enchantable Golden Apples Pack** | **`OPTIONAL`** | `enchantable_golden_apples_pack_inclusion_type` | Adds an Enchant Recipe turning `Golden Apple` → `Enchanted Golden Apple` (`attachment: "void"`). |
| `enchanting_overhauled:data/enchantable_potions` | **Enchantable Potions Pack** | **`OPTIONAL`** | `enchantable_potions_pack_inclusion_type` | Adds an Enchant Recipe turning `Splash Potion` → `Bottle o' Enchanting` (`attachment: "void"`). |

### Themes, Schools & AI Packs

| Pack ID | Display Name | Default | Config Key (`global.resource.*`) | Contents |
| :--- | :--- | :---: | :--- | :--- |
| `enchanting_overhauled:data/default_enchantment_themes` | **Default Enchantment Themes Data** | **`ACTIVE`** | `default_enchantment_themes_pack_inclusion_type` | Defines all 12 built-in Enchantment Themes (`common`, `alpine`, `arcane`, `arthropod`, `corrupted`, `fortune`, `infernal`, `kinetic`, `marine`, `numinous`, `ominous`, `volatile`) and their vanilla enchantment assignment tags. |
| `enchanting_overhauled:data/default_enchantment_schools` | **Default Enchantment Schools Data** | **`ACTIVE`** | `default_enchantment_school_pack_inclusion_type` | Assigns all vanilla enchantments into the 9 Schools of Magic via `#enchanting_overhauled:school/*` tags. |
| `enchanting_overhauled:data/ai_spells` | **AI Spells Data** | **`ACTIVE`** | `ai_spells_pack_inclusion_type` | Defines the 9 default School-based AI spells (`detonate`, `deflect_projectiles`, `heal`, `hold`, `illusory_copy`, `forecast_lightning`, `gust`, `icy_tomb`, `sinkhole`) and the 3 Magic Cycle tags (`vitality`, `cognition`, `material`). |

### Worldgen & Loot Injection Packs

| Pack ID | Display Name | Default | Config Key (`global.resource.*`) | Contents |
| :--- | :--- | :---: | :--- | :--- |
| `enchanting_overhauled:data/enchanted_library_structure` | **Enchanted Library Structure Data** | **`ACTIVE`** | `enchanted_library_pack_inclusion_type` | Adds the **Enchanted Library** worldgen structure (5 degradation variants, loot table, and resident Enchanted Tome spawn override). |
| `enchanting_overhauled:data/scribes_rise_structure` | **Scribe's Rise Structure Data** | **`ACTIVE`** | `scribes_rise_pack_inclusion_type` | Adds the **Scribe's Rise** multi-story tower worldgen structure (5 degradation variants, modular sections, and 7 container loot tables). |
| `enchanting_overhauled:data/enchanted_tome_loot_injection` | **Enchanted Tome Loot Injection Data** | **`ACTIVE`** | `enchanted_tome_loot_injection_pack_inclusion_type` | Injects **Enchanted Tomes** into vanilla dungeon and treasure chests (`rare` 45% and `uncommon` 16.67%). |
| `enchanting_overhauled:data/enchanted_page_loot_injection` | **Enchanted Page Loot Injection Data** | **`ACTIVE`** | `enchanted_page_loot_injection_pack_inclusion_type` | Injects **Enchanted Pages** into vanilla dungeon and treasure chests (`rare` 2–4 pages and `uncommon` 1–3 pages). |

---

## Automatic Pack Load Ordering

When both `enchanted_library_structure` and `data/enchanting_altar` are enabled, Enchanting Overhauled automatically ensures `data/enchanting_altar` loads **after** `enchanted_library_structure` (`PackRepositoryMixin`). This guarantees that damaged Enchanted Libraries properly swap broken Enchanting Tables into **Deactivated Enchanting Altars** instead of air.

---

➡️ Next Page: **[Player Config](player-config)**
