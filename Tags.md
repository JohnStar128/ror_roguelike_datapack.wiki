Interactables like chests and shops use block tags to decide if they're in a valid spawning position. To add a valid spawning block, add your block to `risk_of_rain/tags/blocks/map_blocks.json`. If there's a collection of like-blocks, you can put them in their own tag and add that block tag to map_blocks. These custom made block tags should go in the `minecraft` namespace.\
Example:
`risk_of_rain:map_blocks.json`:
```json
{
    "values": [
        "minecraft:dirt",
        "#minecraft:base_stone_overworld",
        "#risk_of_rain:sandstones"
    ]
}
```
`minecraft:sandstones.json`:
```json
{
    "values": [
        "minecraft:sandstone",
        "minecraft:cut_sandstone",
        "minecraft:chisleled_sandstone"
    ]
} 
```