# API Reference

EnchantmentTheme (`data/<namespace>/enchantment_theme/<id>.json`)
This file defines the theme itself.
|       Field       |         Type         | Description |
|-------------------|----------------------|-------------|
| `name`            | Text                 |The display name of the theme.|
| `color_code`      | Optional<Integer>    |An optional integer color code (e.g. `16777088` for yellow) used by the enchantments name in the GUI. If omitted, the name is not colored by the theme, allowing the GUI to control it. |
| `power_providers` | List<PowerProvider>  |A list of objects that define which blocks grant enchanting power for this theme.|
| `effects`         | Optional<EffectData> |An optional object that defines the particle and sound effects for this theme.|

_Hint: The JSON file formatdoes not accept hexadecimal integers. It is recommended to convert a hexadecimal_ `0xFFFF80` _representations to a decimal_ `16777088` _representations._