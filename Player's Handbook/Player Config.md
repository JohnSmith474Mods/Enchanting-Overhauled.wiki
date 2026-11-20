Enchanting Overhauled 3.0.0 uses **Config Overhauled** (`config_overhauled`) to store and synchronize all settings.

* **Config Files:** `config/enchanting_overhauled/enchanting_overhauled-client.toml`, `config/enchanting_overhauled/enchanting_overhauled-global.toml`,
 `saves/<world>/serverconfig/enchanting_overhauled/enchanting_overhauled-level.toml`(generated automatically on first launch).
* **In-Game Config Screen:** Accessible directly in-game via **Mod Menu** (Fabric) or the native Mods screen (**Forge** and **NeoForge**).
* **Server Sync & Live Updates:**
  * Properties under **`Global`** and **`Enchantment`** are server-authoritative (`.globalSide()`) and synced automatically by Config Overhauled. Most take effect immediately at runtime.
  * Properties under **`Client`** are local visual preferences (`.clientSide()`).
  * Properties under **`Global → Built-in Resources`** (`global.resource.*`) are evaluated during startup/pack discovery and require restarting the game (or creating a new world).

---

## Global

Server-authoritative gameplay, combat, trade, structure pack, and progression rules.

### Enchanting Altar (`global.enchanting_table`)

| Property | Type | Default | Description |
| :--- | :--- | :---: | :--- |
| `arcane_retribution` | Boolean | `true` | Attempting to activate a dormant Altar with a Book, Book and Quill, Written Book, or Enchanted Book causes a Power `5.0` fiery explosion. |
| `activation_effects` | Boolean | `true` | Activating an Altar summons a lightning bolt, End Portal sound, Soul particles, and 30s Glowing on nearby entities. |
| `mineable_enchanting_table` | Boolean | `false` | If `false`, breaking an Activated Altar pops off its stored Tome and leaves a Disturbed Altar behind. If `true`, standard mining applies. |

### Enchant Menu (`global.enchant_menu`)

| Property | Type | Default | Range / Values | Description |
| :--- | :--- | :---: | :--- | :--- |
| `scroll_step_size` | Integer | `3` | `>= 1` | Rows scrolled per mouse-wheel tick when more than 3 actions are listed. |
| `upgrade_source_type` | Enum | `EQUAL` | `NONE`, `EQUAL`, `GREATER` | Catalyst level required in the Source slot to upgrade an existing enchantment. |
| `upgrade_priority_type` | Enum | `TRANSFER` | `TRANSFER`, `UPGRADE` | Behavior when Source level > Target level (`TRANSFER`: exact overwrite; `UPGRADE`: probabilistic upgrade roll). |
| `max_enchanting_power` | Integer | `50` | `>= 1` | Maximum enchanting power the Altar can utilize for slot eligibility and XP requirement discounts. |
| `enchant_power_halving_type` | Enum | `PER_SLOT` | `NONE`, `PER_TABLE_ROLL`, `PER_SLOT` | Controls whether available power is halved per occupied slot and/or per table roll. |

### Scribe Menu (`global.lectern`)

| Property | Type | Default | Range / Values | Description |
| :--- | :--- | :---: | :--- | :--- |
| `lethal_scribing` | Boolean | `true` | — | Losing a Scribe game destroys the Lectern & target book in a Power `5.0` fiery explosion. |
| `abortion_refund_policy` | Enum | `UNTAGGED` | `NONE`, `UNTAGGED`, `FULL` | Controls when non-persistent sources are consumed (`NONE`: all on start; `UNTAGGED`: fleeting on start, untagged on win/loss; `FULL`: all refunded on abort). |
| `refund_enchant_fuel` | Boolean | `false` | — | If `true`, Lapis Lazuli fuel is refunded when aborting Scribe (only deducted on win/loss). |
| `scribe_fuel_cost_scalar` | Float | `1.0` | `0.0 – 1.0` | Multiplier converting Contradictions (mines) into Lapis cost (`0.0` = flat `1` Lapis). |
| `scribe_xp_reward_scalar` | Integer | `1` | `0 – 1000` | XP points awarded per Contradiction upon winning Scribe. |
| `scribe_mine_scalar` | Integer | `3` | `1 – 10` | Contradictions added per enchantment level currently on the target book (base `6`, capped at `72`). |
| `scribe_failure_display_time` | Integer | `10` | `1 – 60` | Seconds the failed grid is shown before detonation/reset. |
| `scribe_minigame_variant` | Enum | `SUPERPOSITION` | `CLASSIC`, `SUPERPOSITION` | `CLASSIC`: fixed Minesweeper board; `SUPERPOSITION`: quantum constraint solver forgiving unavoidable 50/50 guesses while punishing unforced guesses. |
| `tome_conversion_upgrade_condition` | Enum | `OVERLEVELED` | `NONE`, `CUSTOM`, `MAXED`, `OVERLEVELED`, `DISABLED` | Condition for an Enchanted Book on a Lectern to ascend into an Enchanted Tome when upgrading an enchantment. |
| `custom_tome_conversion_upgrade_level` | Integer | `3` | `>= 2` | Target level threshold when `tome_conversion_upgrade_condition = CUSTOM`. |
| `tome_conversion_append_condition` | Enum | `CAP` | `CUSTOM`, `CAP`, `DISABLED` | Condition for an Enchanted Book to ascend into an Enchanted Tome when appending a new enchantment. |
| `custom_tome_conversion_append_amount` | Integer | `3` | `>= 2` | Enchantment count threshold when `tome_conversion_append_condition = CUSTOM`. |

### Anvil (`global.anvil`)

| Property | Type | Default | Range | Description |
| :--- | :--- | :---: | :--- | :--- |
| `enchanting` | Boolean | `false` | — | Enables/disables enchanting and combining enchantments in an Anvil. |
| `xp_cost` | Boolean | `false` | — | Enables/disables Anvil XP level costs. |
| `max_xp_cost` | Integer | `40` | `>= 0` | Threshold for the "Too Expensive!" cap when `xp_cost = true`. |
| `max_item_repair_cost` | Integer | `4` | `1 – 64` | Maximum repair material items needed for a full durability repair. |
| `item_repair_bonus` | Integer | `12` | `0 – 100` | Extra durability percentage restored when combining two damaged items. |
| `anvil_break_chance` | Float | `0.12` | `0.0 – 1.0` | Probability that an Anvil degrades by one damage stage on use *(Fabric)*. |

### Trades (`global.trade`)

| Property | Type | Default | Range | Description |
| :--- | :--- | :---: | :--- | :--- |
| `enable_enchanted_tome_trades` | Boolean | `true` | — | Enables Librarian Enchanted Tome trades. |
| `enchanted_tome_trade_levels` | `List<Integer>` | `[5]` | `1 – 5` | Profession levels offering Enchanted Tomes. |
| `enchanted_tome_trade_xp` | `List<Integer>` | `[0, 0, 0, 0, 0]` | — | Villager XP gained per level (`index = level - 1`) for Tome trades. |
| `enchanted_tome_trade_min_cost_modifier` | Integer | `64` | `1 – 64` | Minimum base emerald cost for Tome trades. |
| `enchanted_tome_trade_max_cost_modifier` | Integer | `64` | `1 – 64` | Maximum base emerald cost for Tome trades. |
| `enchanted_tome_trade_demand_markup` | Float | `0.0` | `0.0 – 1.0` | Demand price multiplier for Tome trades. |
| `enable_enchanted_tome_trade_secondary_cost` | Boolean | `false` | — | Whether Tome trades require a secondary item. |
| `enchanted_tome_trade_secondary_cost` | Item | `minecraft:book` | — | Secondary item ID for Tome trades. |
| `enchanted_tome_trade_amount` | Integer | `1` | `>= 1` | Maximum stock uses before selling out. |
| `allow_enchanted_tome_restock` | Boolean | `false` | — | Whether Librarians can restock Tome trades. |
| `enable_enchanted_page_trades` | Boolean | `true` | — | Enables Librarian Enchanted Page trades. |
| `enchanted_page_trade_levels` | `List<Integer>` | `[1, 2]` | `1 – 5` | Profession levels offering Enchanted Pages. |
| `enchanted_page_trade_xp` | `List<Integer>` | `[2, 2, 2, 2, 2]` | — | Villager XP gained per level (`index = level - 1`) for Page trades. |
| `enchanted_page_trade_min_cost_modifier` | Integer | `1` | `1 – 64` | Minimum base emerald cost for Page trades. |
| `enchanted_page_trade_max_cost_modifier` | Integer | `12` | `1 – 64` | Maximum base emerald cost for Page trades. |
| `enchanted_page_trade_demand_markup` | Float | `0.05` | `0.0 – 1.0` | Demand price multiplier for Page trades. |
| `enable_enchanted_page_trade_secondary_cost` | Boolean | `true` | — | Whether Page trades require a secondary item. |
| `enchanted_page_trade_secondary_cost` | Item | `minecraft:paper` | — | Secondary item ID for Page trades. |
| `enchanted_page_trade_amount` | Integer | `12` | `>= 1` | Maximum stock uses before selling out. |
| `allow_enchanted_page_restock` | Boolean | `false` | — | Whether Librarians can restock Page trades. |
| `disable_enchanted_book_trades` | Boolean | `true` | — | Removes vanilla Enchanted Book trades at the levels listed below. |
| `enchanted_book_trade_disable_levels` | `List<Integer>` | `[1]` | `1 – 5` | Profession levels from which vanilla Enchanted Book trades are stripped. |

### Entity (`global.entity`)

| Property | Type | Default | Range | Description |
| :--- | :--- | :---: | :--- | :--- |
| `enchanted_tome_hp` | Double | `40.0` | `>= 1.0` | Max HP of Enchanted Tome entities. |
| `enchanted_tome_armor` | Double | `12.0` | `>= 0.0` | Base armor of Enchanted Tome entities. |
| `enchanted_tome_armor_toughness` | Double | `0.0` | `>= 0.0` | Armor toughness of Enchanted Tome entities. |
| `enchanted_tome_flying_speed` | Double | `0.5` | `>= 0.0` | Flight speed of Enchanted Tome entities. |
| `enchanted_tome_movement_speed` | Double | `0.25` | `>= 0.0` | Movement speed of Enchanted Tome entities. |
| `enchanted_tome_follow_range` | Double | `32.0` | `>= 0.0` | Follow range of Enchanted Tome entities. |
| `enchanted_book_hp` | Double | `20.0` | `>= 1.0` | Max HP of Enchanted Book entities. |
| `enchanted_book_armor` | Double | `4.0` | `>= 0.0` | Base armor of Enchanted Book entities. |
| `enchanted_book_armor_toughness` | Double | `0.0` | `>= 0.0` | Armor toughness of Enchanted Book entities. |
| `enchanted_book_flying_speed` | Double | `0.5` | `>= 0.0` | Flight speed of Enchanted Book entities. |
| `enchanted_book_movement_speed` | Double | `0.25` | `>= 0.0` | Movement speed of Enchanted Book entities. |
| `enchanted_book_follow_range` | Double | `32.0` | `>= 0.0` | Follow range of Enchanted Book entities. |
| `enable_spell_area_clearance_checks` | Boolean | `false` | — | Makes flying books check for collateral entities within 4.5 blocks before casting (useful for third-party AI spells without built-in collateral filters). |
| `defensive_absorption_amount` | Integer | `4` | `>= 0` | Absorption HP granted when casting a defensive AI spell. |
| `weakness_cast_duration_ticks` | Integer | `600` | `>= 0` | Weakness duration (ticks) applied on hostile supportive casts. |
| `weakness_cast_level` | Integer | `1` | `0 – 255` | Weakness amplifier (`1` = Weakness II) on hostile supportive casts. |
| `resistance_cast_duration_ticks` | Integer | `600` | `>= 0` | Resistance duration (ticks) applied on allied supportive casts. |
| `resistance_cast_level` | Integer | `0` | `0 – 4` | Resistance amplifier (`0` = Resistance I) on allied supportive casts. |

### Experience Curve (`global.experience`)

| Property | Type | Default | Range | Description |
| :--- | :--- | :---: | :--- | :--- |
| `enable_xp_and_level_modifications` | Boolean | `true` | — | Enables the linear step-function XP curve and level cap. |
| `xp_growth_factor` | Integer | `1` | `>= 0` | Slope `m` in `m × max(1, ⌊level / s⌋) + b`. |
| `xp_level_bracket_size` | Integer | `2` | `>= 1` | Bracket width `s` (`1` disables step plateaus). |
| `xp_growth_initial_value` | Integer | `2` | `>= 1` | Base offset `b` added to XP needed per level. |
| `cap_max_xp_level` | Boolean | `true` | — | Caps player XP level at `xp_max_level`. |
| `xp_max_level` | Integer | `474` | `>= 0` | Maximum attainable player XP level. |

### Built-in Resources (`global.resource`)

All 13 keys accept `PackInclusionType`: `REQUIRED`, `ACTIVE`, or `OPTIONAL` (see **[Built-In Resource Packs](built-in-resource-packs)** for full details):

| Property | Default |
| :--- | :---: |
| `enchanting_altar_pack_inclusion_type` *(controls both data & assets packs)* | `ACTIVE` |
| `default_enchantment_themes_pack_inclusion_type` | `ACTIVE` |
| `enchanted_tome_loot_injection_pack_inclusion_type` | `ACTIVE` |
| `enchanted_page_loot_injection_pack_inclusion_type` | `ACTIVE` |
| `enchanted_library_pack_inclusion_type` | `ACTIVE` |
| `scribes_rise_pack_inclusion_type` | `ACTIVE` |
| `scribe_menu_pack_inclusion_type` | `ACTIVE` |
| `default_enchantment_school_pack_inclusion_type` | `ACTIVE` |
| `ai_spells_pack_inclusion_type` | `ACTIVE` |
| `adapted_default_enchantments_pack_inclusion_type` | `ACTIVE` |
| `configurable_adapted_default_enchantments_pack_inclusion_type` | `OPTIONAL` |
| `enchantable_golden_apples_pack_inclusion_type` | `OPTIONAL` |
| `enchantable_potions_pack_inclusion_type` | `OPTIONAL` |

---

## Client

Client-side GUI, grid color, and tooltip appearance settings.

### Enchant Screen (`client.enchant_screen`)

| Property | Type | Default | Values | Description |
| :--- | :--- | :---: | :--- | :--- |
| `use_plain_background` | Boolean | `false` | — | Uses plain enchantment button backgrounds instead of textured hidden-message variants. |
| `format_application_mode` | Enum | `ALL` | `NONE`, `WIDGET`, `TOOLTIP`, `ALL` | Where custom formatting applies inside the Enchant Menu. |
| `theme_coloring` | Enum | `ENCHANTMENT` | `NONE`, `ENCHANTMENT`, `CURSE`, `ALL` | Controls Theme coloring of enchantment names in the Enchant Menu. |
| `level_coloring` | Enum | `ENCHANTMENT` | `NONE`, `ENCHANTMENT`, `CURSE`, `ALL` | Controls level numeral coloring in the Enchant Menu. |
| `show_first_level` | Boolean | `false` | — | Displays `I` on level-1 scalable enchantments in the Enchant Menu. |

### Scribe Screen (`client.scribe_screen`)

| Property | Type | Default | Values | Description |
| :--- | :--- | :---: | :--- | :--- |
| `unrevealed_color` | ARGB Color | `0x203E2613` | — | ARGB border color of unrevealed Scribe grid cells. |
| `revealed_color` | ARGB Color | `0x00FFFFFF` | — | ARGB color of revealed Scribe grid cells. |
| `scribe_failure_progress_color` | RGB Color | `0xFF4444` | — | RGB color of the failure countdown progress bar. |
| `format_application_mode` | Enum | `ALL` | `NONE`, `WIDGET`, `TOOLTIP`, `ALL` | Where custom formatting applies inside the Scribe Menu. |
| `theme_coloring` | Enum | `ENCHANTMENT` | `NONE`, `ENCHANTMENT`, `CURSE`, `ALL` | Controls Theme coloring of enchantment names in the Scribe Menu. |
| `level_coloring` | Enum | `ENCHANTMENT` | `NONE`, `ENCHANTMENT`, `CURSE`, `ALL` | Controls level numeral coloring in the Scribe Menu. |
| `show_first_level` | Boolean | `false` | — | Displays `I` on level-1 scalable enchantments in the Scribe Menu. |

### Tooltip Formatting (`client.tooltip_formatting`)

| Property | Type | Default | Range / Values | Description |
| :--- | :--- | :---: | :--- | :--- |
| `enchantment_header_mode` | Enum | `ALL` | `NONE`, `APPLIED`, `STORED`, `ALL` | Controls display of `Applied Enchantments:` and `Stored Enchantments:` tooltip headers. |
| `header_color` | ARGB Color | `0xFFFFFF55` | — | ARGB color of enchantment section headers. |
| `theme_coloring` | Enum | `ENCHANTMENT` | `NONE`, `ENCHANTMENT`, `CURSE`, `ALL` | Controls Theme coloring of enchantment names on item tooltips. |
| `level_coloring` | Enum | `ENCHANTMENT` | `NONE`, `ENCHANTMENT`, `CURSE`, `ALL` | Controls level numeral coloring on item tooltips. |
| `show_first_level` | Boolean | `false` | — | Displays `I` on level-1 scalable enchantments on item tooltips. |
| `enable_description` | Boolean | `true` | — | Renders dynamic enchantment descriptions beneath enchantment names. |
| `description_color` | ARGB Color | `0xFFAAAAAA` | — | Base ARGB color of description text. |
| `description_max_line_width` | Integer | `40` | `10 – 100` | Maximum character width before wrapping tooltip descriptions. |
| `description_indentation_depth` | Integer | `2` | `0 – 10` | Leading spaces prepended to wrapped description lines. |

---

## Enchantment

Server-authoritative enchantment limits, tooltip visibility rules, and dynamic per-enchantment overrides.

### Override (`enchantment.override`)

| Property | Type | Default | Range | Description |
| :--- | :--- | :---: | :--- | :--- |
| `normalize_max_level` | Boolean | `false` | — | Forces all scalable enchantments (`naturalMax > 1`) to return `max_level`. |
| `max_level` | Integer | `3` | `1 – 3999` | Global max level applied when `normalize_max_level = true`. |
| `max_enchantment_amount` | Integer | `3` | `>= 1` | Maximum enchantments an item can hold across Altars, Lecterns, and Anvils. |
| `curses_count_toward_max_enchantment_amount` | Boolean | `false` | — | Whether curses count toward `max_enchantment_amount`. |
| `tome_enchantment_amount` | Integer | `3` | `>= 1` | Enchantment count rolled on randomly generated Enchanted Tomes (bounded by `max_enchantment_amount`). |
| `tomes_have_greater_enchantments` | Boolean | `true` | — | Allows generated and scribed Enchanted Tomes to hold enchantments at `Max + 1`. |
| `min_cost` | Integer | `0` | `>= 0` | Global lower bound clamping every enchantment's `min_cost` and `max_cost`. |
| `max_cost` | Integer | `2147483647` | `>= 0` | Global upper bound clamping every enchantment's `min_cost` and `max_cost`. |

### Tooltip Modification (`enchantment.tooltip_modification`)

| Property | Type | Default | Values | Description |
| :--- | :--- | :---: | :--- | :--- |
| `enable` | Boolean | `true` | — | Master toggle for Enchanting Overhauled's `OverhauledTooltipFormatter`. |
| `formatter_priority` | Integer | `0` | Any integer | Execution priority inside Enchantment Core's `TooltipFormatterRegistry` (higher runs earlier). |
| `obfuscation_level` | Enum | `UNTAGGED` | `NONE`, `FLEETING`, `UNTAGGED`, `FULL` | Controls Standard Galactic Alphabet obfuscation on stored sources & Altar offers. |
| `curse_concealment_mode` | Enum | `APPLIED` | `NONE`, `APPLIED`, `STORED`, `ALL` | Controls where `#minecraft:curse` enchantments are concealed on tooltips. |

### Per-Enchantment Groups (`enchantment.<enchantment_id>.*`)

When you enable the optional **`Configurable Enchantments Pack`** (`configurable_adapted_enchantments`), **42 additional groups** (one per vanilla enchantment) appear automatically under the **`Enchantment`** category—allowing you to edit every enchantment's `max_level`, `weight`, `anvil_cost`, `min_cost`/`max_cost` curves, `supported_items`, `primary_items`, `slots`, and diminishing-returns scaling values directly from the in-game config menu!
