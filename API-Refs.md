# API Reference

EnchantmentTheme (`data/<namespace>/enchantment_theme/<id>.json`)
This file defines the theme itself.
|       Field       |         Type         | Description |
|-------------------|----------------------|-------------|
| `name`            | Text                 |The display name of the theme.|
| `color_code`      | Optional<Integer>    |An optional integer color code (e.g. `16777088` for yellow) used by the enchantments name in the GUI. If omitted, the name is not colored by the theme, allowing the GUI to control it. |
| `power_providers` | List<PowerProvider>  ||
| `effects`         | Optional<EffectData> ||

_Hint: The JSON file formatdoes not accept hexadecimal integers. It is recommended to convert a hexadecimal `0xFFFF80` representation to a decimal `16777088` represenetation._