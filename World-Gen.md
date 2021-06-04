The worldgen directory houses various things controlling what happens during generation.  The only parts we need to worry about are `biome`, `configured_surface_builder` and `noise_settings`.

### Biome
A biome is a section of the world with it's own terrain generation, structures, mob spawns and other features. An example of a biome:
```json
{
  "scale": 0.2,
  "effects": {
    "mood_sound": {
      "sound": "minecraft:ambient.cave",
      "tick_delay": 6000,
      "block_search_extent": 8,
      "offset": 2.0
    },
    "particle": {
      "probability": 0.025,
      "options": {
        "type": "minecraft:falling_dust",
        "Name": "minecraft:sand"
     }
    },
    "sky_color": 11181659,
    "fog_color": 11574845,
    "water_color": 4159204,
    "water_fog_color": 329011
  },
  "surface_builder": "namespace:nope",
  "carvers": {},
  "features": [
    [],
    [],
    [],
    [],
    [],
    [],
    [],
    [],
    [],
    []
  ],
  "starts": [],
  "spawners": {
    "monster": [],
    "creature": [],
    "ambient": [],
    "underground_water_creature": [],
    "water_creature": [],
    "water_ambient": [],
    "misc": []
  },
  "spawn_costs": {},
  "player_spawn_friendly": false,
  "precipitation": "none",
  "temperature": 0.5,
  "downfall": 0.5,
  "category": "none",
  "depth": 0.1
}
```
`scale` - Used to determine how hilly the terrain is. Lower values produce flatter terrain. Not useful in our case.\
`effects` - Various aesthetic things in the dimension such as music, particles, mood sounds, foliage color, water color, grass color and so on.\
`surface_builder` - Resource location to a configured surface builder, located in data/\<namespace>/worldgen/configured_surface_builder. Here we use `nope`.\
`carvers` - Lists of terrain carvers. Used in world generation for caves and water/lava tunnels. Also not really used here.\
`features` - List of lists of various terrain features such as structures or terrain patterns, e.g. ore patterns, flower patches, trees etc. again not used here.\
`starts` - List of structures from the configured structure feature directory. Located in data/\<namespace>/worldgen/configured_structure_feature\
`spawners` - Used to control how often what mobs will spawn in this biome. Not used due to mob spawning being controlled elsewhere in the datapack.\
`spawn_costs` - Wiki doesn't say how this works... But it's probably in conjunction to values in the aforementioned `spawners` section.\
`player_spawn_friendly` - Wiki doesn't say what this does... But it's probably used to decide if this biome is suitable for players to spawn in for the first time(?).\
`precipitation` - Used to control the rain in this biome. Can be `rain`, `snow` or `none`. In this case we use `none`.\
`temperature` - Controls foliage and grass color, and whether snow golems take damage. \
`downfall` - Also controls foliage and grass color. Also makes fire go out faster when above 0.85.\
`category` - Wiki does not explain this either... But it's likely used to pair this biome with like-biomes.\
`depth` - Used in terrain generation, positive values are treated as land, negative values are treated as sea.\

---

### Configured Surface Builder
Surface builders are used to control the surface of the terrain and what blocks it generates with. Depending on what type you give it, certain patterns of blocks specified will generate. An example surface builder:
```json
{
  "type": "minecraft:nope",
  "config": {
    "top_material": {
      "Name": "minecraft:stone"
    },
    "under_material": {
      "Name": "minecraft:stone"
    },
    "underwater_material": {
      "Name": "minecraft:gravel"
    }
  }
}
```
`type` - What type of surface builder you're using. Here we set it to `nope`, which is used in void world generation.\
`config` - Configuration of materials used in surface building. Even though none of these are generating, the values need to be present.\
`top_material` - Topmost layer to generate.\
`under_material` - What generates below the top layers.\
`underwater_material` - What generates on the ocean floor.

---

### Noise Settings
Noise settings are used to control how the terrain generates throughout the dimension when the dimension is set to generate with the `noise` generator. An example of the noise settings:
```json
{
  "noise_caves_enabled": false,
  "deepslate_enabled": false,
  "ore_veins_enabled": false,
  "noodle_caves_enabled": false,
  "min_surface_level": 0,
  "disable_mob_generation": true,
  "aquifers_enabled": false,
  "default_fluid": {
    "Name": "minecraft:air"
  },
  "bedrock_roof_position": -2147483648,
  "bedrock_floor_position": -2147483648,
  "sea_level": 0,
  "structures": {
    "structures": {
      
    }
  },
  "noise": {
    "simplex_surface_noise": true,
    "island_noise_override": true,
    "size_vertical": 1,
    "density_factor": 0.0,
    "density_offset": 0.0,
    "top_slide": {
      "target": -3000,
      "size": 64,
      "offset": -46
    },
    "bottom_slide": {
      "target": -30,
      "size": 7,
      "offset": 1
    },
    "size_horizontal": 2,
    "min_y": 0,
    "height": 128,
    "sampling": {
      "xz_scale": 2.0,
      "y_scale": 1.0,
      "xz_factor": 80.0,
      "y_factor": 160.0
    }
  },
  "default_block": {
    "Name": "minecraft:air"
  }
}
```
`noise_caves_enabled` - Wiki is not clear on what this does, but we don't need it.\
`deepslate_enabled` - Should stone at the bottom of the world be replaced with deepslate. We don't need this.\
`ore_veins_enabled` - Not a word about this on the wiki. We don't need this.\
`noodle_caves_enabled` - Not a word about this on the wiki. We don't need this.\
`min_surface_level` - Not a word abotu this on the wiki. We don't need this.\
`disable_mob_generation` - Controls if mobs generate with the world.\
`aquifers_enabled` - Wiki is not clear on what this does, but we don't need it.\
`default_fluid` - Block used when lakes and oceans are generated. This is set to air since we don't need oceans or lakes.\
`bedrock_roof_position` - Sets where the bedrock ceiling generates. Set to a very negative value so we don't get it.\
`bedrock_floor_position` - Sets where the bedrock floor generates. Set to a very negative value so we don't get it.\
`sea_level` - Sets the sea level. We don't have a sea level.\
`structures` - Controls the spawning of structures throughout the whole dimension.\
`noise` - The actual beef of the dimension terrain generation. I wont cover the entirety of but [The Wiki](https://minecraft.fandom.com/wiki/Custom_world_generation#Noise_settings) has more information about it. However we don't need this for our purposes.
`default_block` - The default sorta-fallback block for terrain generation. This is set to air since we don't need terrain.