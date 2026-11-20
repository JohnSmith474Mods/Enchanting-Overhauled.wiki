By default (with the built-in **[Enchanting Altar](built-in-resource-packs#gameplay--mechanics-packs)** pack active), the vanilla Enchanting Table recipe is replaced by the **Enchanting Altar**, a multi-state arcane focus that requires an **[Enchanted Tome](enchantment-sources-&-structures#enchanted-tomes)** to awaken.

---

## Crafting Your Altar

You can craft two dormant variants of the Enchanting Altar, both following the classic enchanting table silhouette with updated materials:

* **Enchanting Altar** (`enchanting_overhauled:deactivated_enchanting_table`):
  * **Recipe:** `1× Red Carpet` (top center), `2× Amethyst Shards` (middle left & right), `4× Obsidian` (center & bottom row).
  * Emits no light (`light level 0`).

<p align="center">
  <img src="https://i.imgur.com/zcwHxCw.png" alt="Enchanting Altar Crafting Recipe"><br>
  <em><strong>Figure 1:</strong> Crafting recipe for the Deactivated Enchanting Altar.</em>
</p>

* **Disturbed Enchanting Altar** (`enchanting_overhauled:disturbed_enchanting_table`):
  * **Recipe:** Identical pattern, replacing all `4× Obsidian` with `4× Crying Obsidian`.
  * Emits a soft purple glow (**light level `7`**).

<p align="center">
  <img src="https://i.imgur.com/0cnIXKi.png" alt="Disturbed Enchanting Altar Crafting Recipe"><br>
  <em><strong>Figure 2:</strong> Crafting recipe for the Disturbed Enchanting Altar using Crying Obsidian.</em>
</p>

> **Note:** Both dormant Altar variants require a **Diamond Pickaxe** (or better) enchanted with **Silk Touch** to drop themselves when mined. If the built-in `enchanting_altar` datapack is disabled, the base mod falls back to crafting an activated `minecraft:enchanting_table` directly from `1× Enchanted Tome`, `2× Diamonds`, and `4× Obsidian`.

---

## The Altar Lifecycle

An Enchanting Altar cycles through three states:

1. **Deactivated / Disturbed Altar (Dormant State)**
   * The block you craft or discover in ruins. It cannot be used for enchanting until bound to an Enchanted Tome.
2. **Activating the Altar (Binding a Tome)**
   * Obtain an **[Enchanted Tome](enchantment-sources-&-structures)** through exploration, Librarian trading, combat, or Lectern scribing.
   * Right-click a Deactivated or Disturbed Altar while holding the **Enchanted Tome** in your main hand to bind it atop the block.
   * **Stand back!** When `Spectacular Altar Activation` (`global.enchanting_table.activation_effects`) is enabled (default), activation summons a lightning bolt, plays an End Portal spawn sound, bursts 30 Soul particles, and inflicts **Glowing** for 30 seconds on all living entities within 3 blocks.
   * The Altar transforms into an activated **Enchanting Table** displaying a custom 3D floating **Enchanted Tome** with enchantment glint, and persists the exact Tome item stack (including its enchantments and name) inside the block entity's NBT (`enchanting_overhauled:tome_stack`).
   * Right-click the Activated Altar to open **[The Enchant Menu](the-enchant-menu)**.
3. **Deactivating the Altar (Reclaiming Your Tome)**
   * By default (`mineable_enchanting_table = false`), punching or breaking an Activated Altar instantly pops off the stored **Enchanted Tome** and reverts the block into a **Disturbed Enchanting Altar** (leaving the base intact without needing a pickaxe).
   * You can place the Tome back onto the Disturbed Altar at any time to reactivate it:

```text
Deactivated Altar ─(Add Tome)─▶ Activated Altar ─(Break / Remove Tome)─▶ Disturbed Altar ─(Add Tome)─▶ Activated Altar
```

<p align="center">
  <img src="https://i.imgur.com/VZbIjKm.png" alt="Deactivated Enchanting Altar" width="180">&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://i.imgur.com/ibsqs0S.png" alt="Activated Enchanting Altar" width="180">&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://i.imgur.com/qoWHEGQ.png" alt="Disturbed Enchanting Altar" width="180"><br>
  <em><strong>Figure 3:</strong> The Enchanting Altar lifecycle states, from left to right: (a) Deactivated Altar, (b) Activated Altar bound to an Enchanted Tome, and (c) Disturbed Altar following Tome removal.</em>
</p>

---

## Advancements

With the built-in `enchanting_altar` datapack enabled, vanilla's enchanting progression is extended with two advancements leading into `Enchanter`:

| Advancement | Parent | Condition | Hidden |
| :--- | :--- | :--- | :---: |
| **Enchanting Unlocked** (`story/find_tome`) | *Diamonds!* (`minecraft:story/mine_diamond`) | Acquire an **Enchanted Tome**. | No |
| **Look... Away...** (`story/activate_altar`) | *Enchanting Unlocked* | Activate an Enchanting Altar by placing an Enchanted Tome upon it. | Yes |
| **Enchanter** (`minecraft:story/enchant_item`) | *Look... Away...* | Enchant an item at the Activated Altar. | No |

---

## ⚠️ CRITICAL WARNING: Arcane Retribution ⚠️

The Enchanting Altar is a volatile arcane focus and **demands an Enchanted Tome**.

**DO NOT** right-click a Deactivated or Disturbed Altar with any of the following lesser books:
* `Book`
* `Book and Quill`
* `Written Book`
* `Enchanted Book`

When **Arcane Retribution** (`global.enchanting_table.arcane_retribution`) is enabled (default), attempting to activate an Altar with an invalid book consumes the book, vaporizes the Altar, and triggers a fiery **Power `5.0` explosion** (stronger than a Creeper and equal to a Wither skull blast). Attempting it with an **Enchanted Book** also unleashes a haunting screech and 1,500 Soul particles.

If you perish in the blast, your death message reads:
> *`<Player> messed around with the arcane.`*

*(If Arcane Retribution is disabled in the config, the Altar harmlessly displays `"The Enchanting Altar rejects your Catalyst."` on the action bar.)*

Keep children, pets, and stray reading material well away from dormant Altars to prevent spontaneous and violent disassembly of your base.

---

➡️ Next Page: **[Enchantment Sources & Structures](enchantment-sources-&-structures)**
