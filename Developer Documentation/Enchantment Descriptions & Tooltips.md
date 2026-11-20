In Enchanting Overhauled 3.0.0, enchantment descriptions have been completely rebuilt atop **Enchantment Core's** [`EnchantmentTooltipFormatter`](https://github.com/JohnSmith474Mods/Enchantment-Core/wiki/tooltip-formatting) and [`DynamicDescriptionFormatter`](https://github.com/JohnSmith474Mods/Enchantment-Core/wiki/dynamic-descriptions) APIs.

> **Breaking Change from 2.1.6:** The old `.desc` language key suffix is **no longer used**! Enchanting Overhauled 3.0.0 resolves `.description.precise` first and falls back to `.description.vague`.

---

## 1. Translation Key Format

For any enchantment with resource ID `<namespace>:<path>`, `OverhauledTooltipFormatter` looks up two keys in `assets/<namespace>/lang/en_us.json` (or any loaded language file):

| Priority | Translation Key | Purpose |
| :---: | :--- | :--- |
| **1 (Primary)** | `enchantment.<namespace>.<path>.description.precise` | Dynamic description using Enchantment Core value pointers (`<val:key>`) and formatting/style tags to display live numbers for the item's current level. |
| **2 (Fallback)** | `enchantment.<namespace>.<path>.description.vague` | Static qualitative fallback used when `.description.precise` is omitted or untranslated. |

If neither key is present (or both resolve to empty strings), no description lines are rendered beneath the enchantment.

---

## 2. Wiring Dynamic Pointers & Context Styles

### Step 1: Tag Your Enchantment's Curves with `enchantment_core:pointer`
In your enchantment JSON (`data/<namespace>/enchantment/<path>.json`), wrap any `LevelBasedValue` with `enchantment_core:pointer` (or provide explicit entries in `enchantment_core:description_args`) so Enchantment Core automatically exports its live runtime value at load time:

```json
{
  "type": "enchantment_core:pointer",
  "id": "holy_smite.bonus_damage",
  "value": {
    "type": "enchantment_core:diminishing_returns",
    "base": 4.5,
    "decrement": 1.5,
    "minimum": 1.5
  }
}
```

*(See Enchantment Core's [Dynamic Descriptions](https://github.com/JohnSmith474Mods/Enchantment-Core/wiki/dynamic-descriptions) guide for full details on pointers and `/enchantment_core generate_description_keys`.)*

### Step 2: Author `.description.precise` and `.description.vague` in `en_us.json`

In addition to all of Enchantment Core's built-in value modifiers (`<val:key>`, `<array:key>`, `<int:...>`, `<percent:...>`, `<roman:...>`, `<div:d:...>`, `<add:o:...>`, `<ceil:...>`, `<floor:...>`, `<fixed:d:...>`) and style modifiers (`<obf:...>`, `<sga:...>`, `<rgb=#RRGGBB:...>`), Enchanting Overhauled registers **two mod-specific context style tags**:

| Style Tag | Behavior |
| :--- | :--- |
| `<theme:content>` | Colors `content` using the enchantment's resolved **Enchantment Theme** color (respects the player's `theme_coloring` mode; curses remain Red under `ENCHANTMENT`). |
| `<level:content>` | Colors `content` using the enchantment's **Level** color (`1` = White, `2` = Yellow, `3+` = Aqua, overleveled = Light Purple; respects `level_coloring`). |

### Example: `assets/my_mod/lang/en_us.json`

```json
{
  "enchantment.my_mod.holy_smite": "Holy Smite",
  "enchantment.my_mod.holy_smite.description.vague": "Deals bonus radiant damage to undead foes and has a chance to heal the wielder.",
  "enchantment.my_mod.holy_smite.description.precise": "Deals <level:+<fixed:1:<val:holy_smite.bonus_damage>>> <theme:radiant> damage to undead with a <level:<percent:<val:holy_smite.heal_chance>>> chance to heal."
}
```

At Level II (assuming `bonus_damage = 7.5` and `heal_chance = 0.35`), this renders cleanly wrapped and indented beneath the enchantment name as:
> *Deals **+7.5** **radiant** damage to undead with a **35%** chance to heal.*

---

## 3. Obfuscation, Concealment & Formatter Priority

* **Obfuscation:** When an item or Altar slot is obfuscated by `enchantment.tooltip_modification.obfuscation_level`, both the enchantment name and its formatted description automatically switch to the Standard Galactic Alphabet font (`minecraft:alt`).
* **Curse Concealment:** Enchantments tagged `#minecraft:curse` are suppressed when matching `enchantment.tooltip_modification.curse_concealment_mode` (`APPLIED` by default).
* **Custom Tooltip Coexistence:** `OverhauledTooltipFormatter` is registered in Enchantment Core's `TooltipFormatterRegistry` at configurable priority `enchantment.tooltip_modification.formatter_priority` (default `0`). Addon mods registering higher-priority formatters can override specific enchantments while falling through to Enchanting Overhauled for everything else.

---

➡️ Next Section: **[API Reference](api-reference)**
