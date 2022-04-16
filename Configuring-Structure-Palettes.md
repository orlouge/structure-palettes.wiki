Configuration files are `.txt` files located in the `structurepalettes` config folder that consist of comments, transformations and palettes.

# Configuration DSL
## Whitespaces and comments
Empty lines and lines that begin with `//` are ignored by the mod. Redundant whitespace characters are also ignored.

    // this is a comment

## Transformations
To apply modifications to a structure, one or more _transformations_ for that structure must be defined. Transformations consist of a _palette group_ name and a
configured structure identifier (the ones used by the `/locate` command). For instance, the line:

    palettegroup => minecraft:village_plains

will transform every plains village using a random palette belonging to the group called `palettegroup`, which must be defined somewhere in the current configuration file or in any another one (see [Palettes](#palettes)). The command also accepts the identifiers of worldgen features like dungeons (`minecraft:monster_room`) instead of configured structures, though this is mostly untested since structures are the main focus of this mod.

If you don't want to always apply this transformation, you can specify the chance of the transformation being used:

    70% palettegroup => minecraft:village_plains

### Transformation groups
Transformations are not mutually exclusive unless you specify a _transformation group_ name (`transformgroup` in the following example):

    70% transformgroup: palettegroup1 => minecraft:village_plains
    90% transformgroup: palettegroup2 => minecraft:village_plains

At most one of these two transformations will be used for each village, selected at random. If the first one is selected first, there's a 70% chance the transformation will be applied, and a 30% chance the mod will try again with the second one. If that one also fails (10% chance), no transformation will be applied.

### Transformation order
The order in which transformations from different transformation groups are applied is undefined, unless you specify it after the transformation group name:

    70% transformgroup1:1 palettegroup1 => minecraft:village_plains
    90% transformgroup1:1 palettegroup2 => minecraft:village_plains
    transformgroup2:2 palettegroup3 => minecraft:village_plains
    50% :3 palettegroup2 => minecraft:village_plains

Any transformation from `transformgroup1` will be applied before `transformgroup2`, and the one with the anonymous (non-mutually exclusive) transformation group will be applied last. Note that `group:1` and `group:2` are two different groups (that is, the order is part of the name), and that `group:` is the same as `group:0`.

### Biome conditions
You can limit the scope of the transformation to a certain biome:

    palettegroup => minecraft:village_plains (minecraft:meadow)

This is merely a condition, it doesn't cause the village to be generated in the specified biome if it normally doesn't, as the proper way to do that is through tags. For convenience, the mod allows you to "fake" the list of biomes of the structure by adding a "+" to the biome identifier:

    palettegroup => minecraft:village_plains (minecraft:meadow)
    palettegroup => minecraft:village_plains (minecraft:forest+)
    palettegroup => minecraft:village_plains (minecraft:birch_forest+)

This feature doesn't always work properly. For instance, Overworld structures will spawn on the Nether roof if they're added to Nether biomes.

## Palettes
Regular palettes consist of a list of block replacements preceded by one or more palette group names to which the palette belongs to.

    palettegroup1:
    minecraft:cobblestone -> minecraft:andesite
    minecraft:mossy_cobblestone -> minecraft:andesite

    palettegroup1:
    minecraft:cobblestone -> minecraft:diorite
    minecraft:mossy_cobblestone -> minecraft:diorite

    palettegroup1,palettegroup2:
    minecraft:cobblestone -> minecraft:granite
    minecraft:mossy_cobblestone -> minecraft:granite

When a transformation with `palettegroup1` is defined for `minecraft:village_plains`, some of the villages will have all their cobblestone blocks replaced with andesite, some will have diorite and some will have granite. Andesite, diorite and granite blocks won't appear at the same time in the same village. If you want to mix different blocks in the same structure you have to define them in the block replacement instruction:

    palettegroup2:
    minecraft:cobblestone -> minecraft:stone_bricks,minecraft:cracked_stone_bricks
    minecraft:mossy_cobblestone -> minecraft:mossy_stone_bricks

### Weighted palettes

Normally, all the palettes from the same group have the same chance of being used. If you want some palettes to be used more frequently than others, you can specify their weight (the default weight is 1000):

    palettegroup1 => minecraft:village_plains

    1000 palettegroup1:
    minecraft:cobblestone -> minecraft:andesite
    minecraft:mossy_cobblestone -> minecraft:andesite

    // diorite villages are now twice as common as andesite and granite villages
    2000 palettegroup1:
    minecraft:cobblestone -> minecraft:diorite
    minecraft:mossy_cobblestone -> minecraft:diorite

    1000 palettegroup1, 2000 palettegroup2:
    minecraft:cobblestone -> minecraft:granite
    minecraft:mossy_cobblestone -> minecraft:granite

You can also specify weights for mixed block lists:

    500 palettegroup2:
    minecraft:cobblestone -> 70 minecraft:stone_bricks,30 minecraft:cracked_stone_bricks
    minecraft:mossy_cobblestone -> minecraft:mossy_stone_bricks

### Combined palettes
Unlike transformations, palettes from the same group are not always mutually exclusive. In particular, palettes are considered _compatible_ if **all** the blocks they replace are different (regardless of the conditions). When a palette is sampled from a group, the mod will continue sampling other palettes and combine them to fill the "holes" until there are no more compatible palettes left. This allows you to concisely define a large number of palettes by defining them partially and letting the mod construct all possible combinations for you. For instance:

    palettegroup1:
    minecraft:cobblestone -> minecraft:andesite
    minecraft:mossy_cobblestone -> minecraft:andesite

    palettegroup1:
    minecraft:cobblestone -> minecraft:diorite
    minecraft:mossy_cobblestone -> minecraft:diorite

    palettegroup1:
    minecraft:cobblestone -> minecraft:granite
    minecraft:mossy_cobblestone -> minecraft:granite

    palettegroup1:
    minecraft:oak_log -> minecraft:birch_log
    minecraft:oak_planks -> minecraft:birch_planks

    palettegroup1:
    minecraft:oak_log -> minecraft:spruce_log
    minecraft:oak_planks -> minecraft:spruce_planks

    palettegroup1:
    minecraft:oak_log -> minecraft:dark_oak_log
    minecraft:oak_planks -> minecraft:dark_oak_planks

    palettegroup1:
    minecraft:oak_log -> minecraft:bone_block
    minecraft:oak_planks -> minecraft:bone_block
    minecraft:cobblestone -> 70 minecraft:stone_bricks,30 minecraft:cracked_stone_bricks
    minecraft:mossy_cobblestone -> minecraft:mossy_stone_bricks

This defines 10 possible villages: andesite/birch, andesite/spruce, andesite/dark_oak, diorite/birch, diorite/spruce, diorite/dark_oak, granite/birch, granite/spruce, granite/dark_oak and bone/stonebricks.

Note that the weight of each palette is adjusted based on its completeness. In particular, the actual weight is the defined weight (1000 or the one you specified) multiplied by the number of replacement commands in the palette. This ensures that complete palettes (like the bone/stone one in the previous example) have the same chance of being used as combined ones if they're defined with the same weight.

You should avoid defining incomplete incompatible palettes for the same group, as this can lead to unexpected combinations with vanilla materials. For instance:

    birch_village_plains => minecraft:village_plains

    birch_village_plains:
    minecraft:oak_log -> minecraft:birch_log
    minecraft:oak_planks -> minecraft:birch_planks

    birch_village_plains: 
    minecraft:oak_log -> minecraft:stripped_birch_log

    birch_village_plains:
    minecraft:cobblestone -> minecraft:diorite

    birch_village_plains:
    minecraft:oak_planks -> minecraft:birch_planks
    minecraft:cobblestone -> minecraft:andesite

This will generate a village with oak planks if the second palette and the third palette are chosen first, because the resulting palette is not compatible with any other palette that replaces oak planks with birch planks.

### Virtual blocks
Just like transformations sample palettes from palette groups, palettes can also sample from other palette groups. To actually use them, those palettes
must define replacements for _virtual blocks_, whose names and identifiers begin with a `%`, instead of real ones. For instance:

    rocks:
    %solid -> minecraft:andesite
    %stairs -> minecraft:andesite_stairs
    %slab -> minecraft:andesite_slab
    %wall -> minecraft:andesite_wall

    rocks:
    %solid -> minecraft:stone_bricks
    %stairs -> minecraft:stone_brick_stairs
    %slab -> minecraft:stone_brick_slab
    %wall -> minecraft:stone_brick_wall

    rocks:
    %solid -> ?
    %stairs -> ?
    %slab -> ?
    %wall -> ?

    palettegroup1:
    minecraft:cobblestone -> %rocks:solid
    minecraft:cobblestone_stairs -> %rocks:stairs
    minecraft:cobblestone_slab -> %rocks:slab
    minecraft:cobblestone_wall -> %rocks:wall
    // etc.

    palettegroup2:
    minecraft:diorite -> %rocks:solid
    minecraft:diorite_stairs -> %rocks:stairs
    minecraft:diorite_slab -> %rocks:slab
    minecraft:diorite_wall -> %rocks:wall
    // etc.

Every time the palette from `palettegroup1` or the one for `palettegroup2` is chosen to be used for a transformation, a palette from `rocks` will also be selected to replace the virtual identifiers with `rocks` blocks (andesite, stone bricks or `?`). Replacing a block with `?` means that the
original block will be used (cobblestone for `palettegroup1` and diorite for `palettegroup2`).

### Replacement conditions
Using conditions, you can limit replacements to a certain biome, feature or jigsaw pool element, or to features and pool elements in general. The condition list is specified before the `->`:

    abc:def (condition1,condition2,...) -> aaa:bbb

The current possible conditions are:
* `feature`: the replacement is only applied inside a feature (e.g. the oak trees in a plains village)
* `feature=id`: the replacement is only applied inside a feature with the identifier "id"
* `poolelement`: the replacement is only applied inside a structure pool element (e.g. houses in a village)
* `poolelement=id`: the replacement is only applied inside a pool element with the identifier "id" (see [Village/Structure#All_structures](https://minecraft.fandom.com/wiki/Village/Structure#All_structures) for instance)
* `biome=id`: the replacement is only applied if the structure is inside of a "id" biome

You can invert conditions by prepending them with a `!`. For instance:

    palettegroup1:
    minecraft:oak_log (feature) -> minecraft:birch_log
    minecraft:oak_log (!feature) -> minecraft:stripped_birch_log
    minecraft:cobblestone (biome=minecraft:meadow) -> minecraft:andesite
