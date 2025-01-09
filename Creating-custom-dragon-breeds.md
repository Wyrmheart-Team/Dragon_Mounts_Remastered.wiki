DMR allows creating custom dragon breeds with even support for custom models and animations.


> **To make the process of making custom breeds easier, there has been made a basic website to do the work for you, it can be found [Here](https://wyrmheart-team.github.io/dmr/)**
> > For now the website does not allow creating crafting recipes and support for variants is not yet implemented.



To add custom breeds you need to create a DataPack for adding the actual breed, its stats, and for adding stuff like recipes. To add the textures, models and sounds you need to make a Texture pack.

If you are playing on a server the Datapack only has to be installed on the server itself, and it is installed by going into the world save folder and adding the datapack folder into `datapacks`.

In this example setup Water dragon will be used as an example.

The files for the base breeds in the mod can be found [Here](https://github.com/Wyrmheart-Team/Dragon_Mounts_Remastered/tree/1.20.4/src/main/resources/data/dmr/dmr/breeds)

# Data pack
### File structure
The file structure of the datapack is as follows:
```
datapack/
├─ pack.mcmeta
├─ data/
│  ├─ dmr/
│  │  ├─ dmr/
│  │  │  ├─ breeds/
│  │  │  │  ├─ water.json
```
(*It is required to have the double `dmr` folder*)

The `pack.mcmeta` is the vanilla minecraft datapack file which has the following layout:

```json
{
  "pack": {
    "pack_format": 15,
    "description": "Water Dragon"
  }
}
```

### Breeds
In the `breeds` folder you can add one or more json files for adding different dragon breeds.

The following is a example of a breed file:

```json
{
  "accessories": [
    "tail_horns"
  ],
  "abilities": [
    {
      "type": "ender_cloak"
    },
    {
      "type": "void_walker"
    }
  ],
  "attributes": {
    "minecraft:generic.max_health": 75.0
  },
  "habitats": [
    {
      "type": "biome",
      "biome_tag": "minecraft:is_ocean"
    }
  ],
  "immunities": [
    "drown"
  ],
  "hatch_particles": {
    "type": "minecraft:sculk_charge_pop"
  },
  "primary_color": 856598,
  "secondary_color": 103061,
  "ambient_sound": "dmr:entity.dragon.breathe",
  "growth_time": 600,
  "hatch_time": 600,
  "animation_location": "dmr:animations/water_dragon.animation.json",
  "model_location": "dmr:model/water_dragon.geo.json",
  "loot_tables": [
    {
      "table": "minecraft:chests/ancient_city",
      "chance": 0.2,
      "min": 1,
      "max": 1
    }
  ],
  "taming_items": [
    "minecraft:coal"
  ],
  "breeding_items": [
    "minecraft:diamond"
  ]
}
```
Explanation of the different values:
- `accessories`: This is a list of parts on the model which will be hidden unless the specific breed using the model contains it in this list.
- `abilities`: Which abilities the dragon should have, data packs can **not** currently add new abilities but you can pick out of any of the existing abilities from other dragon breeds
- `attributes`: This is minecraft entity attributes for this breed, for example used to give Aether dragon higher flying speed, or end dragon more health. This is one way to semi add new abilities
- `habitats`: This is a list of criteria which is used for calculating the best fitting habitat for a dragon breed, this is used for randomizing the breeding offspring, where the best fitting dragon breed in the current enviorment/biome is added as a possible outcome to any breeding if the config is enabled.
- `immunities`: Any damage types the dragon should be completely immune to
- `hatch_particles`: The particle effect that should be used on the egg while it is hatching
- `primary_color` & `secondary_color`: The colors used for the spawn egg of the dragon breed. This does **not** change the actual egg color or the color of the dragon, **only** the creative mode spawn egg
- `ambient_sound`: The sound effect the dragon should use when idle
- `growth_time`: The amount of time in seconds it should take for the dragon to fully grow from a baby to an adult.
- `hatch_time`: The amount of time in seconds it takes for an egg of this breed to hatch
- `animation_location`: Which geckolib animation file should be used for this breed, the animation file requires having the same animation names as the default animations, look [here](https://github.com/Wyrmheart-Team/Dragon_Mounts_Remastered/blob/1.20.4/src/main/resources/assets/dmr/animations/dragon.animation.json) for the default animations. A texture pack is required for adding new animation files
- `model_location`: Which geckolib model file should be used for this breed. A texture pack is required for adding new model files
- `loot_tables`: A list of minecraft loot tables which should spawn dragon eggs of this breed, the `table` value can be any loot table in the game from chest and structure spawns to mob or block drops. The `chance` field is the chance of the egg spawning and goes from 0 (0% to spawn) to 1 (100% chance to spawn), the `min` and `max` values decide how many of the item can spawn when it spawns.
- `death_loot`: The loot table to use when the dragon dies
- `size_modifier`: The size modifier the dragon should have for this breed. When this is not included the `size_modifier` config value is used instead
- `riding_offset`: The vertical offset of the player when riding, the position can also be modified using the `rider` bone on the model.
- `taming_items`: A list of items that can be used to tame the dragon
- `breeding_items`: A list of items that can be used to breed the dragon

*All of the values are optional so only include those you want to use*

### Crafting recipes

If you want to add a crafting recipe for a dragon egg with a specific breed you can add recipe files here:

```
datapack/
├─ pack.mcmeta
├─ data/
│  ├─ dmr/
│  │  ├─ recipe/
│  │  │  │  ├─ egg_recipe.json
```
*(The file name in the recipes folder does not matter and can be anything aslong as its in snake case)*

Here is an example recipe file for adding a recipe that takes 9 eggs to make a water dragon egg:

```json
{
  "type": "minecraft:crafting_shaped",
  "category": "misc",
  "key": {
    "X": {
      "item": "minecraft:egg"
    }
  },
  "pattern": [
    "XXX",
    "XXX",
    "XXX"
  ],
  "result": {
    "item": "dmr:dragon_egg",
    "components": {
      "dmr:dragon_breed": "water"
    }
  }
}
```

To add crafting recipes for the armor its the same format as for the egg but it uses the component "dmr:armor_type" instead.

```json
{
  "type": "minecraft:crafting_shaped",
  "category": "misc",
  "key": {
    "X": {
      "item": "minecraft:iron_block"
    }
  },
  "pattern": [
    "XXX",
    "XXX",
    "XXX"
  ],
  "result": {
    "item": "dmr:dragon_armor",
    "components": {
      "dmr:armor_type": "iron"
    }
  }
}
```

# Texture pack
### File structure
The file structure of the texture pack is as follows:
```
texturepack/
├─ pack.mcmeta
├─ assets/
│  ├─ dmr/
│  │  ├─ animations/
│  │  │  ├─ water_dragon.animation.json
│  │  ├─ model/
│  │  │  ├─ water_dragon.geo.json
│  │  ├─ textures/
│  │  │  ├─ entity/
│  │  │  │  ├─ dragon/
│  │  │  │  │  ├─ water/
│  │  │  │  │  │  ├─ body.png
│  │  │  │  │  │  ├─ glow.png
│  │  │  │  │  │  ├─ saddle.png
│  │  ├─ lang/
│  │  │  ├─ en_us.json
```
The `pack.mcmeta` is the vanilla texture pack file and an example is as follows:

```json
{
  "pack": {
    "pack_format": 9,
    "description": "Textures for water dragon"
  }
}

```

The animations and model folder names and file name is just the same name as you set in the data pack.
The folder(s) in `textures/entity/dragon/` has to be the same name as the breed file (excluding the .json part) you added in the data pack.

### Textures
The 3 textures added for each dragon is the `body.png` file which is the default texture that is always shown, the `glow.png` is optional but is rendered ontop of the base texture with a glow in the dark effect.
Finally the `saddle.png` is only drawn when the dragon is tamed and has a saddle and will render ontop of the other two layers.

### Translation
The language file is added through the texture pack and uses the minecraft naming format so the name of the file corresponds to the language. So the default file is the following `lang/en_us.json`

The contents of the file is as follows:

```json
{
  "dmr.dragon_breed.water": "Water Dragon",
  "item.dmr.dragon_spawn_egg.water": "Water Dragon Spawn Egg",
  "block.dmr.dragon_egg.water": "Water Dragon Egg"
}
```
### Riding position
If you are using a custom model for the dragon breed, the riding position of the player can be changed by adding a new bone to the model called `rider`