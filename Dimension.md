The Dimension directory holds the definitions for each dimension. Each map should get it's own dimension, unless we want two maps to share the same aesthetic. An example of a dimension:

```json
{
  "type": "namespace:desert",
  "generator": {
    "biome_source": {
      "seed": 0,
      "type": "minecraft:fixed",
      "biome": "namespace:desert"
    },
    "seed": 0,
    "settings": "namespace:desert",
    "type": "minecraft:noise"
  }
}
```

`type` - Pulls various rules and settings for the dimension from the [Dimension Type](https://github.com/JohnStar128/ror_roguelike_datapack/wiki/Dimension-Type) defined in data/\<namespace>/dimension_type\
`generator` - Generator settings for the dimension. Here the only thing we want to provide is the biome source since the worlds are going to be void worlds anyway.\
`biome_source` - How [Biomes](https://github.com/JohnStar128/ror_roguelike_datapack/wiki/World-Gen#biome) will generate. Here we're using a `minecraft:fixed` biome type, so the dimension will be only one biome. Biomes are pulled from data/\<namespace>/worldgen/biome\
`seed` - Seed used in conjunction with the world seed to decide how stuff generates. Somewhat irrelevant here.\
`settings` - [Noise settings](https://github.com/JohnStar128/ror_roguelike_datapack/wiki/World-Gen#noise-settings) used to generate the terrain for this dimension. We copy the vanilla void world noise settings in these worlds. Noise settings can be defined in this file, or in their own file in /data/\<namespace>/worldgen/noise_settings\
`type` - Type of generation to use in the generator. We use noise here because we're using noise settings.