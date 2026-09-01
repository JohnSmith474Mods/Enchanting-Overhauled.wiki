The API is split into four main data-driven parts:

1. **Enchantment Themes**: These are JSON files that define a theme. A theme consists of a name, a color, a list of blocks that provide power, and optional particle/sound effects.
    * **Registry**: minecraft:enchantment_theme
    * **Folder**: `data/<namespace>/enchantment_theme/`

2. **Theme Assignments**: These are JSON files that assign an existing theme to an existing enchantment. This allows you to map any enchantment (from vanilla or any mod) to any theme.
    * **Folder**: `data/<namespace>/enchantment_theme_assignments/`

3. **Enchantment Descriptions**: These are entries in standard language JSON files (`en_us.json`) that provide a description for an enchantment in the Altar's GUI.
    * **Folder**: `assets/<namespace>/lang/`

4. **Loot Tables**: These are JSON files which tell Enchanting Overhauled into which loot tables it should inject Enchanted Tomes with a flat percentage chance, which can be edited in the config file.
    * The NeoForge version uses Global Loot Modifiers:
        * **Folder**: `data/<namespace>/loot_modifiers/`
        * **File**: `data/neoforge/loot_modifiers/global_loot_modifiers.json`
    * The Fabric version implements a custom assignment map:
        * **Folder**: `data/<namespace>/loot_injections/`