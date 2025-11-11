# How to Create a New Theme

To create a new theme, you must create a JSON file in `data/<your_namespace>/enchantment_theme/<your_theme_id>.json`.
For example, let's create a "Holy" theme in a mod with the namespace my_mod.

File: `data/my_mod/enchantment_theme/holy.json`

```json
{
  "name": {
    "text": "Holy",
    "italic": false,
    "color": "yellow"
  },
  "color_code": 16776960,
  "power_providers": [
    {
      "blocks": "minecraft:amethyst_block",
      "power": 2
    },
    {
      "blocks": "#minecraft:candles",
      "power": 0,
      "bonuses": [
        {
          "type": "add_if_block_state",
          "property": "lit",
          "value": "true",
          "bonus": 1
        },
        {
          "type": "multiply_by_block_state",
          "property": "candles",
          "bonus": 1
        }
      ]
    },
    {
      "blocks": "minecraft:chiseled_bookshelf",
      "power": 1,
      "bonuses": [
        {
          "type": "count_items_in_inventory",
          "items": "minecraft:enchanted_book",
          "bonus_per_item": 1
        }
      ]
    }
  ],
  "effects": {
    "iterations": 5,
    "chance": 10,
    "particle": {
      "effect": "minecraft:enchant",
      "velocity": [0.0, 0.1, 0.0],
      "velocity_variance": [0.05, 0.01, 0.05],
      "offset": [0.5, 0.8, 0.5],
      "offset_variance": [0.3, 0.1, 0.3]
    },
    "sound": {
      "effect": "minecraft:block.amethyst_block.chime",
      "volume": 0.5,
      "volume_variance": 0.1,
      "pitch": 1.2,
      "pitch_variance": 0.2
    }
  }
}
```