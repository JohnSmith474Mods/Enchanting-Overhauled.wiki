# 1. Core Concepts

The API is split into two main data-driven parts:

1. **Enchantment Themes**: These are JSON files that define a theme. A theme consists of a name, a color, a list of blocks that provide power, and optional particle/sound effects.
    * **Registry**: minecraft:enchantment_theme
    * **Folder**: `data/<namespace>/enchantment_theme/`

2. **Theme Assignments**: These are JSON files that assign an existing theme to an existing enchantment. This allows you to map any enchantment (from vanilla or any mod) to any theme.
    * **Folder**: `data/<namespace>/enchantment_theme_assignments/`