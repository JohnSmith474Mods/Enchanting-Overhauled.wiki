Right-clicking an Activated **[Enchanting Altar](the-enchanting-altar)** opens the **Enchant Menu**, your deterministic hub for applying new magic, transferring enchantments from catalysts, upgrading existing enchantments, and transmuting items via Enchant Recipes.

---

## GUI Layout

<p align="center">
  <img src="https://i.imgur.com/CCjwn4R.png" alt="Enchant Menu Layout Overview" width="245">&nbsp;&nbsp;
  <img src="https://i.imgur.com/R6bsQu4.png" alt="Enchant Menu Maxed Enchantment State" width="245">&nbsp;&nbsp;
  <img src="https://i.imgur.com/LZnMUHU.png" alt="Enchant Menu Overleveled Enchantment State" width="245"><br>
  <em><strong>Figure 1:</strong> The 3.0.0 Enchant Menu interface: (a) full layout with a Target sword, Enchanted Tome Source, Lapis Lazuli Fuel, and custom XP bar; (b) a maxed enchantment banner (<code>Smite III</code>); and (c) an overleveled enchantment banner (<code>Smite IV</code>).</em>
</p>

### Left Side — Input Slots & Controls
* **Target Slot (Top):** Place the tool, weapon, armor piece, or **[Enchant Recipe](#enchant-recipes)** input (such as `Book` or `Paper`) you want to enchant.
* **Source Slot (Bottom-Left):** Place an **[Enchanted Tome](enchantment-sources-&-structures#enchanted-tomes)**, **Enchanted Book**, or **Enchanted Page** here to expose its stored enchantments in the action list. *(Disabled when the Target slot holds a plain `Book`.)*
* **Fuel Slot (Bottom-Right):** Place **Lapis Lazuli** (`#enchanting_overhauled:enchanting_fuel`) to fuel enchanting and rerolling.
* **Turn a Page Button (Top-Left Book Icon):** Rerolls the Altar's offered table enchantments (see [Turn a Page](#4-turn-a-page-rerolling)).

### Right Side — Enchantment List & Navigation
* **3 Enchantment Rows:** Displays available **Source**, **Target**, and **Table** actions in that priority order. Long enchantment names automatically marquee-scroll so nothing is cut off.
* **Page Navigation (`<` / `>`):** Appears at the top right whenever more than 3 actions are available (e.g., if `max_enchantment_amount > 3` or when browsing a multi-enchantment Source). You can also scroll with the mouse wheel (`scroll_step_size`, default `3`).
* **Custom XP Bar:** Displays your current experience level and progress bar directly inside the menu.
* **Button States:**
  * **Available:** Clickable; displays Lapis/XP cost on the left and minimum XP level requirement on the right. Highlights **white** for *Apply*, **green** for *Upgrade*, and **gold** for *Transfer* on hover.
  * **Locked:** Missing required Lapis or XP level (dark gray), or missing a matching upgrade catalyst in the Source slot (purple).
  * **Maxed (Blue Banner):** Enchantment has reached its natural maximum level, framed in a blue, gold-trimmed banner.
  * **Overleveled (Ribboned Banner):** Enchantment exceeds its natural maximum level (e.g., Level IV transferred from a Tome), framed in a gold-bordered parchment banner with purple ribbons.

---

## Enchanting Power & Costs

### Calculating Enchanting Power
The Altar scans the standard 5×5×2 ring around it (with open `#minecraft:enchantment_power_transmitter` air blocks between the Altar and providers) and sums the highest power each surrounding block provides across all **[Enchantment Themes](enchantment-themes-&-magic-schools)**.

* **Item Enchantability Bonus:** The target item's base enchantability (or its `EnchantRecipe` enchantability, minimum `1`) is added directly to the Altar's power.
* **Maximum Power:** Capped by `max_enchanting_power` (default **`50`**, doubled from 2.1.6's cap).
* **Power Halving (`enchant_power_halving_type`):** Controls how available power diminishes across progressive slots on an item:
  * **`PER_SLOT` (Default):** Effective power is halved for each enchantment slot already occupied on the item *and* halved again after each table slot rolled.
  * **`PER_TABLE_ROLL`:** Effective power is only halved after each newly rolled Altar enchantment (unaffected by existing enchantments on the item).
  * **`NONE`:** Available power is never halved.

### Eligibility & XP Requirements
* **Table Eligibility:** An enchantment can appear as an Altar offer only if the slot's active enchanting power is at least `enchantment.getMinCost(1)`, it is compatible with all other enchantments on the item, and—if it belongs to a non-Common Theme—at least one matching Theme power provider is near the Altar. Active Themes also unlock `#minecraft:treasure` enchantments!
* **Deterministic XP Level Requirement:** Each slot combines:
  1. A **slot discount** based on how close your `power + enchantability` is to `max_enchanting_power` (higher Altar power dramatically lowers the required XP level).
  2. A **deterministic per-enchantment cost** rolled between the enchantment's `min_cost` and `max_cost` (clamped by global `min_cost` / `max_cost` config bounds) seeded by your player enchantment seed.
* **Lapis & XP Level Cost:** Each action costs `1–3` Lapis Lazuli and the same number of XP levels (`3` for single-level enchantments; `(weight % 3) + 1` for scalable enchantments). You must meet **both** the minimum XP level requirement and have enough Lapis and XP levels to pay the cost.

---

## Enchanting Actions

### 1. Apply (from the Altar)
When open enchantment slots remain (up to `max_enchantment_amount`, default `3`), the Altar proposes compatible enchantments based on its power and active **[Enchantment Themes](enchantment-themes-&-magic-schools)**.

* By default (`obfuscation_level = UNTAGGED`), Altar offerings are rendered in **Standard Galactic Alphabet** runes—decipher them carefully!
* **Bonus Level Roll:** Applying from the Altar starts at Level I and may roll bonus levels up to the enchantment's natural maximum based on the item's enchantability:

$$P(\text{bonus level}) = \min\!\left(1,\; 2 \cdot \left(\frac{\text{enchantability}}{50}\right)^2\right)$$

<p align="center">
  <img src="https://i.imgur.com/QN51BGz.png" alt="Enchant Menu Apply Offering" width="330">&nbsp;&nbsp;&nbsp;
  <img src="https://i.imgur.com/lbP1xpW.png" alt="Apply Offering Tooltip" width="290"><br>
  <em><strong>Figure 2:</strong> Applying a new enchantment from the Altar: (a) hovering an obfuscated table offering (white highlight) and (b) its accompanying <code>Apply:</code> tooltip showing Lapis Lazuli and XP level costs.</em>
</p>

### 2. Transfer (from Source)
Place an **Enchanted Tome**, **Enchanted Book**, or **Enchanted Page** in the Source slot to transfer its stored enchantments onto your target item.

* **Exact Level Transfer:** Transfers apply the catalyst's **exact level** without rolling bonus levels.
* **Overleveling (Once):** If your target item already has an enchantment at its natural max level (e.g. Level III) and your Source holds a higher level (e.g. Level IV on an Enchanted Tome), you can transfer it to push the item to **`Max + 1`**!

<p align="center">
  <img src="https://i.imgur.com/GZWuuWd.png" alt="Enchant Menu Transfer Action" width="330">&nbsp;&nbsp;&nbsp;
  <img src="https://i.imgur.com/LSvHuXx.png" alt="Transfer Action Tooltip" width="310"><br>
  <em><strong>Figure 3:</strong> Transferring an overleveled enchantment from an Enchanted Tome: (a) hovering a <code>Transfer</code> row (gold highlight) to raise <code>Smite III</code> to <code>Smite IV</code>, and (b) the dynamic <code>Transfer:</code> tooltip previewing the exact resulting stats and cost.</em>
</p>

### 3. Upgrade (Existing Enchantment)
Existing enchantments on your target item appear in the list so you can raise their level (e.g., `Sharpness I` → `Sharpness II`).

* **Upgrade Catalyst Requirement (`upgrade_source_type`):**
  * **`EQUAL` (Default):** Upgrading requires a matching enchantment in the Source slot whose level is **greater than or equal to** the target's current level.
  * **`GREATER`:** Requires a Source enchantment with a level **strictly greater than** the target's current level.
  * **`NONE`:** Allows upgrading directly at the Altar without any Source catalyst.
* **Transfer vs. Upgrade Priority (`upgrade_priority_type`):** When your Source holds a **higher** level than your target item (e.g., target has `Sharpness I`, Source has `Sharpness III`):
  * **`TRANSFER` (Default):** Deterministically overwrites the target with the Source's exact level (`Sharpness III`).
  * **`UPGRADE`:** Consumes the Source as a catalyst to perform a probabilistic Upgrade roll starting at `currentLevel + 1` (with bonus level chances from item enchantability).

<p align="center">
  <img src="https://i.imgur.com/rG5uNJh.png" alt="Upgrade Blocked Missing Catalyst" width="310">&nbsp;&nbsp;&nbsp;
  <img src="https://i.imgur.com/RcFQs5b.png" alt="Missing Catalyst Warning Tooltip" width="300"><br>
  <img src="https://i.imgur.com/SH8tiz9.png" alt="Upgrade Ready With Catalyst" width="310">&nbsp;&nbsp;&nbsp;
  <img src="https://i.imgur.com/s3HeJmL.png" alt="Upgrade Ready Tooltip" width="300"><br>
  <em><strong>Figure 4:</strong> Upgrading an existing enchantment: (a–b) blocked upgrade row (purple) with its missing-catalyst warning tooltip when no matching Source is supplied, versus (c–d) an available upgrade (green highlight) once a matching Enchanted Page is placed in the Source slot.</em>
</p>

### 4. Turn a Page (Rerolling)
Don't like the Altar's current offerings? Click the **Turn a Page** button (top-left book icon) to advance your enchantment seed and generate fresh table options.

* **Availability:** Only enabled when the target item has free enchantment slots, no Source enchantments are queued, and at least one Table offering is present.
* **Cost:** Costs **`(occupied cap slots + 1)`** in **both** Lapis Lazuli and XP levels (e.g. 1 Lapis & 1 XP level on an unenchanted item, 2 on a 1-enchant item, 3 on a 2-enchant item).

<p align="center">
  <img src="https://i.imgur.com/eVYBm5S.png" alt="Enchant Menu Turn a Page Hovered" width="330">&nbsp;&nbsp;&nbsp;
  <img src="https://i.imgur.com/g858anQ.png" alt="Turn Page Tooltip" width="185"><br>
  <em><strong>Figure 5:</strong> Rerolling table offerings: (a) hovering the <strong>Turn a Page</strong> button in the top-left corner and (b) its tooltip displaying the scaled Lapis Lazuli and XP level cost.</em>
</p>

---

## Selective Catalyst Consumption

When a **Transfer** or **Upgrade** consumes a catalyst from the Source slot (outside Creative mode):

* **Persistent Sources (`Enchanted Tome`):** **Never consumed.** Remains intact in the Source slot forever.
* **Fleeting Sources (`Enchanted Page`):** **Always consumed completely** and reverts into `minecraft:paper`.
* **Multi-Enchantment Books (`Enchanted Book`):** Only the **single transferred or upgraded enchantment** is stripped from the book! All other enchantments on the book remain intact until the final enchantment is used, at which point the empty book reverts into a plain `minecraft:book`.

---

## Enchant Recipes

Enchanting Overhauled introduces data-driven **Enchant Recipes** (`enchant_recipe`) that transmute mundane items when enchanted at the Altar (or Anvil, if Anvil enchanting is enabled):

| Input Item | Output Item | Attachment | Built-In Pack |
| :--- | :--- | :--- | :--- |
| `Book` | `Enchanted Book` | `stored` | Base Mod (always on) |
| `Paper` | `Enchanted Page` | `stored` | Base Mod (always on) |
| `Golden Apple` | `Enchanted Golden Apple` | `void` *(enchantment consumed)* | `enchantable_golden_apples` (Optional) |
| `Splash Potion` | `Bottle o' Enchanting` | `void` *(enchantment consumed)* | `enchantable_potions` (Optional) |

---

## Enchantment Tooltips & Obfuscation

Item and menu tooltips are powered by **Enchantment Core's** dynamic formatting engine:

* **Precise Dynamic Descriptions:** Enchantment descriptions dynamically evaluate live level-based values (damage, percentages, durations, chances) in real time and highlight numbers with theme and level colors.
* **Level Colors:** Level I (White), Level II (Yellow), Level III+ (Aqua), Overleveled (Light Purple).
* **Obfuscation (`obfuscation_level`, default `UNTAGGED`):** Enchanted Pages, Enchanted Books, and Altar table offerings display in Standard Galactic Alphabet runes, while persistent **Enchanted Tomes** and applied equipment tooltips remain clear.
* **Curse Concealment (`curse_concealment_mode`, default `APPLIED`):** Curses are hidden on applied gear tooltips by default, while remaining visible on stored Books, Pages, and Tomes so you know what you're transferring!
* **Section Headers:** Clearly separates `Applied Enchantments:` and `Stored Enchantments:` above enchantment lists.

All tooltip visuals, wrapping widths, obfuscation rules, and curse concealment modes can be tuned in **[Player Config](player-config)**.

---

➡️ Next Page: **[Scribing & Lecterns](scribing-&-lecterns)**
