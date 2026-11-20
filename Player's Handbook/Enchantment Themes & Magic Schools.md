In Enchanting Overhauled 3.0.0, every enchantment is classified along **two orthogonal axes**:

1. **Enchantment Themes (12 built-in):** Environmental power catalysts placed around an **[Enchanting Altar](the-enchanting-altar)** that unlock themed (and `#minecraft:treasure`) enchantments, boost enchanting power, color enchantment names, and emit ambient particles & sounds.
2. **Schools of Magic (9 built-in + Aberration fallback):** Arcane disciplines grouped into **3 Magic Cycles** that drive dynamic item/entity naming (`<Theme> <Item> of <School>`) and govern which spells living **[Flying Books](flying-books-&-arcane-combat)** cast and inherit.

---

## How Enchantment Themes Work

Sometimes an enchantment you want will never appear at your Altar, no matter how many times you click **Turn a Page**. That is because themed enchantments require at least one matching **Power Provider** block placed around the Altar inside the vanilla bookshelf ring (**5×5 perimeter, 2 blocks high**, with open `#minecraft:enchantment_power_transmitter` air space between the Altar and the block).

* **Altar Power Cap:** Increasing total enchanting power raises the maximum enchantment cost tier available per slot and drastically lowers XP level requirements (default cap: **`50`** via `max_enchanting_power`).
* **Treasure Bypass:** Placing a non-Common Theme's power provider unlocks even `#minecraft:treasure` enchantments belonging to that Theme directly at the Altar! *(The `Common` Theme does **not** bypass Treasure status.)*
* **Ambient Effects:** When a player stands within 3 blocks of an activated Altar, the single **dominant Theme** (highest cumulative power among nearby blocks with ambient effects) emits custom particles and sounds from both the Altar and its provider blocks.
* **Creative Debug Catalyst:** Placing a `minecraft:structure_void` in the bookshelf ring grants full `max_enchanting_power` and activates **every Theme simultaneously** for testing.

<p align="center">
  <img src="https://i.imgur.com/hJ20VdR.png" alt="Themed Enchanting Altar Setup Animation" width="420"><br>
  <em><strong>Figure 1:</strong> Animated isometric render of an Enchanting Altar surrounded by themed power providers—including a Chiseled Bookshelf with Enchanted Books, lit Purple Candles, TNT, Heavy Core, Blue Ice, Brewing Stand, Cobweb, Sponge, Potted Torchflower, and Potted Wither Rose—channeling arcane runes into the Altar.</em>
</p>

---

## The 12 Enchantment Themes

*(Defined by the default-active `default_enchantment_themes` built-in datapack.)*

### Common (`enchanting_overhauled:common`)
The baseline Theme for standard enchantments. Any enchantment not tagged into a specific Theme automatically falls back to `Common`. Does not bypass `#minecraft:treasure`.

* **Vanilla Enchantments:** `Protection`, `Sharpness`, `Efficiency`, `Unbreaking`, `Power`, `Mending`, `Curse of Binding`, `Curse of Vanishing` *(plus any untagged modded enchantments)*.
* **Power Providers:**
  * `Bookshelf`: **+1** power
  * `Chiseled Bookshelf`: **+1** base power, plus **+2** per `Enchanted Book` stored inside *(max **+13**)*
  * `Candle` (`#minecraft:candles`): **+1** per candle in the cluster (`1–4`), plus **+1** if lit *(max **+5**)*

---

### Alpine (`enchanting_overhauled:alpine`) — `#00FFFF`
* **Enchantments:** `Frost Walker`, `Silk Touch`
* **Power Providers:**
  * `Blue Ice`: **+3** power
* **Ambient Effects:** `minecraft:snowflake` particles & snow step chimes.

---

### Arcane (`enchanting_overhauled:arcane`) — `#FF00FF`
* **Enchantments:** `Thorns`
* **Power Providers:**
  * `Deactivated Enchanting Altar` / `Disturbed Enchanting Altar`: **+1** power
  * `Brewing Stand`: **+2** power
  * `Ender Chest`: **+3** power
* **Ambient Effects:** `minecraft:enchanted_hit` particles & respawn anchor hums.

---

### Arthropodan (`enchanting_overhauled:arthropod`) — `#C3C3C3`
* **Enchantments:** `Extermination` *(Bane of Arthropods)*, `Feather Falling`
* **Power Providers:**
  * `Cobweb`: **+1** power
  * `Infested Stone` variants & `Infested Deepslate`: **+2** power
  * `Bee Nest` & `Honey Block`: **+3** power
* **Ambient Effects:** Cobweb particles & cobweb rustling sounds.

---

### Corrupted (`enchanting_overhauled:corrupted`) — `#64776A`
* **Enchantments:** `Swift Sneak`
* **Power Providers:**
  * `Sculk Catalyst`: **+9** power
* **Ambient Effects:** `minecraft:sonic_boom` particles & faint Warden sonic booms.

---

### Fortunate (`enchanting_overhauled:fortune`) — `#F7E476`
* **Enchantments:** `Fortune`, `Looting`, `Infinity`
* **Power Providers:**
  * `Potted Torchflower`: **+6** power
  * `Beacon`: **+100** power
* **Ambient Effects:** `minecraft:wax_off` sparkles & amethyst chimes.

---

### Infernal (`enchanting_overhauled:infernal`) — `#FF3F00`
* **Enchantments:** `Fire Aspect`, `Fire Protection`, `Flame`
* **Power Providers:**
  * `Ancient Debris`: **+1** power
  * `Netherite Block`: **+36** power
* **Ambient Effects:** `minecraft:lava` sparks & lava hiss sounds.

---

### Kinetic (`enchanting_overhauled:kinetic`) — `#F99252`
* **Enchantments:** `Projectile Protection`, `Piercing`, `Punch`
* **Power Providers:**
  * `Fletching Table`: **+3** power
  * `Target`: **+6** power
* **Ambient Effects:** `minecraft:crit` sparks & arrow twangs.

---

### Marine (`enchanting_overhauled:marine`) — `#6DF7C1`
* **Enchantments:** `Aqua Affinity`, `Channeling`, `Depth Strider`, `Impaling`, `Luck of the Sea`, `Lure`, `Loyalty`, `Respiration`, `Riptide`
* **Power Providers:**
  * `Sponge`: **+3** power
  * `Wet Sponge`: **+6** power
* **Ambient Effects:** `minecraft:bubble_pop` particles & bubble pops.

---

### Numinous (`enchanting_overhauled:numinous`) — `#57D5E6`
* **Enchantments:** `Soul Speed`, `Smite`
* **Power Providers:**
  * `Soul Lantern`: **+2** power
  * `Potted Wither Rose`: **+3** power
  * `Wither Skeleton Skull` / `Wall Skull`: **+4** power
* **Ambient Effects:** `minecraft:soul` wisps & escaping soul whispers.

---

### Ominous (`enchanting_overhauled:ominous`) — `#7B7672`
* **Enchantments:** `Breach`, `Density`, `Wind Burst`, `Quick Charge`, `Multishot`, `Sweeping Edge`
* **Power Providers:**
  * `Heavy Core`: **+20** power
* **Ambient Effects:** `minecraft:small_gust` swirls & Breeze wind audio.

---

### Volatile (`enchanting_overhauled:volatile`) — `#606C81`
* **Enchantments:** `Blast Protection`, `Knockback`, `Punch` *(shared with Kinetic)*
* **Power Providers:**
  * `TNT`: **+2** power
  * `Creeper Head` / `Wall Head`: **+6** power
* **Ambient Effects:** `minecraft:explosion` puffs & distant muffled detonations.

---

## Schools of Magic & Magic Cycles

*(School definitions live in base mod data; vanilla enchantment assignments live in the default-active `default_enchantment_schools` datapack, and cycle tags live in `ai_spells`.)*

Every enchantment also belongs to one of **9 Schools of Magic**, organized into **3 Magic Cycles** of three sibling schools each. Schools color the suffix of arcane items (e.g., *Infernal Enchanted Tome of Transmutation*), determine a flying book's primary **`3×`** AI spell affinity, and govern sibling **`2×`** spell affinity & minion inheritance across the same Magic Cycle.

| Magic Cycle | School of Magic | Color | Assigned Vanilla Enchantments | Signature AI Spell |
| :--- | :--- | :---: | :--- | :--- |
| **Vitality** (`#cycle/vitality`) | **Abjuration** | `#5555FF` (Blue) | `Protection`, `Blast Protection`, `Fire Protection`, `Projectile Protection`, `Feather Falling` | `deflect_projectiles` |
| **Vitality** (`#cycle/vitality`) | **Obliteration** | `#FF5555` (Red) | `Sharpness`, `Smite`, `Extermination`, `Impaling`, `Power`, `Piercing`, `Sweeping Edge`, `Density`, `Breach` | `detonate` |
| **Vitality** (`#cycle/vitality`) | **Perpetuation** | `#55FF55` (Green) | `Unbreaking`, `Mending`, `Infinity`, `Respiration`, `Soul Speed` | `heal` |
| **Cognition** (`#cycle/cognition`) | **Deception** | `#5555FF` (Blue) | `Swift Sneak`, `Curse of Vanishing` | `illusory_copy` |
| **Cognition** (`#cycle/cognition`) | **Coercion** | `#FF5555` (Red) | `Knockback`, `Punch`, `Loyalty`, `Thorns`, `Curse of Binding` | `hold` |
| **Cognition** (`#cycle/cognition`) | **Divination** | `#55FF55` (Green) | `Fortune`, `Looting`, `Luck of the Sea`, `Lure` | `forecast_lightning` |
| **Material** (`#cycle/material`) | **Conjuration** | `#5555FF` (Blue) | `Channeling`, `Frost Walker`, `Multishot` | `icy_tomb` |
| **Material** (`#cycle/material`) | **Translation** | `#FF5555` (Red) | `Depth Strider`, `Riptide`, `Quick Charge`, `Wind Burst` | `gust` |
| **Material** (`#cycle/material`) | **Transmutation** | `#55FF55` (Green) | `Efficiency`, `Silk Touch`, `Aqua Affinity`, `Fire Aspect`, `Flame` | `sinkhole` |

### Aberration (Fallback School)
Any enchantment not assigned to any registered School tag—such as newly installed modded enchantments without a compatibility datapack—defaults to **Aberration** (`enchanting_overhauled:aberration`, `#FFAA00` Gold). Items dominated by Aberration receive the **`Aberrant`** prefix (e.g., *Aberrant Enchanted Book*).

When a server operator (permission level `2+`) logs in or runs `/reload`, `AdminSchoolValidator` automatically checks all loaded enchantments and alerts operators in chat if any enchantment is unassigned (`Aberrant`) or assigned to conflicting Schools.

---

➡️ Next Page: **[Flying Books & Arcane Combat](flying-books-&-arcane-combat)**
