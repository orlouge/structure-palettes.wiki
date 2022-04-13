Configuration files are `.txt` files located in the `structurepalettes` config folder.

## Configuration DSL
### Whitespaces and comments
Empty lines and lines starting with `//` are ignored by the mod. Redundant whitespace characters are also ignored.

    // this is a comment

### Transformations
To apply modifications to a structure, a _transformation_ for that structure must be defined. Transformations consist of a _palette group_ name and a
configured structure identifier (the ones used by the `/locate` command). For instance, the line:

    palettegroup => minecraft:village_plains

will transform every plains village using a random palette belonging to the group called `palettegroup`, which must be defined somewhere in the current configuration file or in any another one. If you don't want to always apply this transformation, you can specify the chance of the transformation being used:

    70% palettegroup => minecraft:village_plains

Transformations are not mutually exclusive unless you define a _transformation group_:

    70% transformgroup: palettegroup1 => minecraft:village_plains
    90% transformgroup: palettegroup2 => minecraft:village_plains

Only one of these two transformations will be used for each village. The first one has a 30% chance of failing and the second one has a 10% chance of failing.
The order in which transformations from different transformation groups are applied is undefined, unless you specify it:

    70% transformgroup1:1 palettegroup1 => minecraft:village_plains
    90% transformgroup1:1 palettegroup2 => minecraft:village_plains
    transformgroup2:2 palettegroup3 => minecraft:village_plains
    50% :3 palettegroup2 => minecraft:village_plains

Any transformation from `transformgroup1` will be applied before `transformgroup2`, and the one with the anonymous (non-mutually exclusive) transformation group will be applied last. Note that `group:1` and `group:2` are two different groups, and that `group:` is the same as `group:0`.
You can also limit the scope of the transformation to a certain biome:

    palettegroup => minecraft:village_plains (minecraft:meadow)

This is merely a condition, it doesn't cause the village to spawn in the specified biome, as the proper way to do that is through tags. For convenience, the mod allows you to "fake" the list of biomes of the structure by adding a "+" to the biome identifier:

    palettegroup => minecraft:village_plains (minecraft:meadow)
    palettegroup => minecraft:village_plains (minecraft:forest+)
    palettegroup => minecraft:village_plains (minecraft:birch_forest+)

This feature doesn't always work properly. For instance, Overworld structures will spawn on the Nether roof if they're added to Nether biomes.