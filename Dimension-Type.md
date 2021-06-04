Dimension types are essentially rules for how a dimension behaves. For example, water evaporates in the nether, piglins transform into zombie pigmen in the overworld, beds explode in the end/nether but respawn anchors explode in the overworld. This is where those settings are controlled. An example of a dimension type:
```json
{
  "name": "risk_of_rain:desert",
  "ultrawarm": false,
  "natural": false,
  "coordinate_scale": 1.0,
  "piglin_safe": true,
  "respawn_anchor_works": true,
  "bed_works": true,
  "has_raids": false,
  "has_skylight": true,
  "has_ceiling": false,
  "fixed_time": 10000,
  "ambient_light": 0.1,
  "logical_height": 256,
  "infiniburn": "minecraft:infiniburn_end",
  "effects": "minecraft:overworld",
  "height": 256,
  "min_y": 0
}
```
`name` - Resource location for the dimension type. I don't think this is necessary here.\
`ultrawarm` - Controls if water evaporates, sponges dry, lava moves faster, etc.\
`natural` - Controls things like compass spazzing out, beds working, and whether portals spawn pigmen.\
`coordinate_scale` - The coordinate multiplier applied when entering the dimension\
`piglin_safe` - Controls if piglins turn into pigmen\
`respawn_anchor_works` - Controls respawn anchors working.\
`bed_works` - Controls beds working.\
`has_raids` - Controls if players can start a raid with bad omen.\
`has_skylight` - Whether the dimension has skylight access. \
`has_ceiling` - Whether the dimension has a bedrock ceiling.\
`fixed_time` - Set the time the dimension should always stay at.\
`ambient_light` - Controls the passive light of a dimension.\
`logical_height` - Used with chorus fruit and nether portals, controls the maximum height chorus fruit can grow and nether portals can teleport you to.\
`infiniburn` - The [Block Tag](https://github.com/JohnStar128/ror_roguelike_datapack/wiki/Tags) in the datapack to control what blocks can always be on fire. Tags located in data/\<namespace>/tags/blocks\
`effects` - Controls things like clouds or the sky effect in The End.\
`height` - Max build limit for the dimension.\
`min_y` - Minimum build height.\
