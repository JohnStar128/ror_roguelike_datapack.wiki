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