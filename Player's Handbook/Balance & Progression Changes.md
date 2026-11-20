Enchanting Overhauled 3.0.0 rebalances enchanting progression across the Anvil, Grindstone, vanilla enchantments, player experience curve, and Librarian Villager trading. Every major rule below can be tuned in **[Player Config](player-config)** or toggled via **[Built-In Resource Packs](built-in-resource-packs)**.

---

## Anvil & Grindstone Overhaul

### The Anvil is Mundane (by Default)
By default, the Anvil is severed from the arcane and serves as a pure physical tool for repairing and renaming equipment:

* **No Anvil Enchanting (`global.anvil.enchanting = false`):** You cannot combine `Enchanted Books`, `Enchanted Pages`, `Enchanted Tomes`, or transfer enchantments between gear on an Anvil—use the **[Enchanting Altar](the-enchant-menu)** or **[Lectern](scribing-&-lecterns)** instead.
* **No XP Cost (`global.anvil.xp_cost = false`):** Repairing and renaming items on the Anvil costs **0 XP levels**.
* **Configurable "Too Expensive!" Cap (`max_xp_cost`, default `40`):** If you re-enable Anvil XP costs, you can freely raise or remove the vanilla 40-level cap.
* **When Anvil Enchanting is Re-Enabled (`enchanting = true`):**
  * Fully supports **[Enchant Recipes](the-enchant-menu#enchant-recipes)** (`stored`, `applied`, and `void` transmutations).
  * Preserves **Persistent Sources** (`Enchanted Tomes` are never consumed in the second slot).
  * Preserves **overleveled enchantments** (e.g., Level IV from Tomes won't be downgraded back to III when repairing/combining).
  * Enforces the global `max_enchantment_amount` cap.

### Grindstone Reverse Transmutation & Curse Preservation
* **Reverse Transmutation:** Disenchanting any **[Enchant Recipe](the-enchant-menu#enchant-recipes)** output automatically reverts it back into its input item (e.g., `Enchanted Page` → `Paper`, `Enchanted Book` → `Book`, `Enchanted Golden Apple` → `Golden Apple`, `Bottle o' Enchanting` → `Splash Potion`).
* **Curse Preservation:** Curses (`#minecraft:curse`) can never be stripped by a Grindstone—even on reversed items, all curses are preserved onto the output!
* **Stored Source XP:** Properly awards disenchanting XP for custom stored-enchantment items like Enchanted Pages and Enchanted Tomes.

---

## Global Enchantment Cap & Adapted Vanilla Enchantments

### 3-Enchantment Cap
* Items can hold a maximum of **`3` enchantments** (`enchantment.override.max_enchantment_amount = 3`).
* **Curses do not count** toward this cap by default (`curses_count_toward_max_enchantment_amount = false`).

### All 42 Vanilla Enchantments Standardized to Max Level III
With the default-active **`adapted_enchantments`** built-in datapack (or the optional **`configurable_adapted_enchantments`** pack), **all 42 vanilla enchantments**—including formerly single-level enchantments like *Mending*, *Infinity*, *Silk Touch*, *Flame*, *Multishot*, *Channeling*, *Aqua Affinity*, and both Curses—are rebalanced to **Max Level `III`** with diminishing-returns scaling (and Level `IV` attainable via overleveled Tomes!).

*(Note: The legacy 2.1.6 `Physical Protection` and `Magic Protection` custom enchantments have been removed in 3.0.0 in favor of rebalanced vanilla `Protection`.)*

#### Major Category & Compatibility Changes
* **Chestplate-Only Stackable Protections:** `Protection`, `Fire Protection`, `Blast Protection`, and `Projectile Protection` can **only be applied to Chestplates**, and are now **mutually compatible** (you can combine multiple Protection types within your 3-enchantment cap). `Feather Falling` remains on Boots.
* **Unified Melee Compatibility (`#enchanting_overhauled:enchantable/all_melee`):** `Sharpness`, `Smite`, **`Extermination`** *(renamed from Bane of Arthropods)*, and `Impaling` can be applied to **all melee weapons** (Swords, Axes, Mining Tools, Tridents, and Maces) and are **mutually compatible** with each other! *(Mace-exclusive `Density` and `Breach` remain mutually exclusive.)*
* **Unified Ranged Compatibility (`#enchanting_overhauled:enchantable/all_ranged`):** `Power`, `Punch`, `Flame`, `Infinity`, `Multishot`, `Piercing`, and `Quick Charge` now work on **both Bows and Crossbows**!
* **New Compatibilities:**
  * `Infinity` + `Mending`
  * `Multishot` + `Piercing`
  * `Sharpness` + `Smite` + `Extermination` + `Impaling`
  * `Protection` + `Fire Protection` + `Blast Protection` + `Projectile Protection`

#### Notable Individual Enchantment Reworks (Max Level III)
| Enchantment | 3.0.0 Rework Highlights |
| :--- | :--- |
| **`Extermination`** *(Bane of Arthropods)* | Renamed to **Extermination**; fits all melee weapons and stacks with other damage enchants; scales bonus damage & Slowness across Levels I–III. |
| **`Infinity`** | Supports `#enchanting_overhauled:all_ammunition` (**Arrows AND Firework Rockets**!) on Bows and Crossbows; now grants a **probabilistic ammo-save chance** that scales with level (I–III) instead of unconditional free ammo; compatible with `Mending`. |
| **`Multishot`** | Works on Bows & Crossbows; adds **`level + 1` extra projectiles** (`+2 / +3 / +4`) gated by a level-scaling probability roll, with tighter spread at higher levels (`20° / 15° / 10°`); compatible with `Piercing`. |
| **`Quick Charge`** | Reduces draw/charge time on **both Bows and Crossbows** across Levels I–III. |
| **`Silk Touch`** | Scaled across Levels I–III with a **level-based success chance** (`enchanting_overhauled:silk_touch`). |
| **`Curse of Binding`** | Scaled across Levels I–III: still locks armor on, but gains **`enchanting_overhauled:binding_chance`**—a chance that bound armor **stays equipped with you when you die and respawn**! |
| **`Curse of Vanishing`** | Scaled across Levels I–III: gains **`enchanting_overhauled:vanishing_chance`**—a probabilistic chance to destroy the item on death rather than always vanishing at Level I. |
| **`Channeling`** | Scaled across Levels I–III with a level-based chance to call down lightning during thunderstorms. |
| **`Mending`** | Scaled across Levels I–III, multiplying durability repaired per XP point; compatible with `Infinity`. |
| **`Aqua Affinity` / `Flame` / `Frost Walker` / `Efficiency` / `Unbreaking` / `Thorns` / `Wind Burst`** | All rescaled across Levels I–III with diminishing-returns curves (`enchantment_core:diminishing_returns`) designed for the 3-level cap. |

---

## Experience Curve Overhaul

The vanilla steep XP curve is replaced by a gentler linear step-function curve (enabled by `global.experience.enable_xp_and_level_modifications = true`):

$$\text{XP for Next Level} = m \times \max\!\left(1,\; \left\lfloor \frac{\text{level}}{s} \right\rfloor\right) + b$$

* **Default Parameters:** Slope `m = 1` (`xp_growth_factor`), Bracket Size `s = 2` (`xp_level_bracket_size`), Initial Offset `b = 2` (`xp_growth_initial_value`).
  * Levels `0–3` require `3` XP; Levels `4–5` require `4` XP; Levels `6–7` require `5` XP; and so on—making reaching higher enchanting levels much smoother.
* **Maximum XP Level Cap:** Default **`474`** (`xp_max_level`, toggled by `cap_max_xp_level`).

---

## Librarian Villager Trade Overhaul

Librarian Villagers are integrated directly into the three-tier enchantment source progression (configurable under `global.trade.*`):

| Librarian Level | Trade Changes (Defaults) | Cost & Stock Rules |
| :--- | :--- | :--- |
| **Novice (Level 1)** | Vanilla `Enchanted Book` trade **removed**; **Enchanted Page** trade added (biome-aware, Level I enchantment). | `1–12` Emeralds *(doubled for treasure/double-price enchants, max 64)* + **`1× Paper`**; **`12` max uses**; **does NOT restock**. |
| **Apprentice (Level 2)** | **Enchanted Page** trade added alongside remaining vanilla trades. | Same Page pricing (`1–12` Emeralds + `1× Paper`), `12` max uses, **no restock**. |
| **Journeyman / Expert (Levels 3–4)** | Standard Librarian trades. | Configurable to add Pages/Tomes or strip Books at any level `1–5`. |
| **Master (Level 5)** | **Enchanted Tome** trade added (biome-aware, prioritizes special biome enchantments, holds up to `3` overleveled enchantments). | **`64` Emeralds** *(no secondary item by default)*; **`1` max use**; **does NOT restock**. |

*(Both `allow_enchanted_page_restock` and `allow_enchanted_tome_restock` default to `false`, turning Librarian Pages and Master Tomes into finite, high-value purchases unless changed in the config.)*

---

➡️ Next Page: **[Built-In Resource Packs](built-in-resource-packs)**
