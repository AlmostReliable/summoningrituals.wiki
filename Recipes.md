By default, the mod does not provide any recipes. Since Summoning Rituals is made for pack developers, you have to add recipes on your own.

You can do that by using [KubeJS] or with datapacks because all recipes are JSON-based.

# KubeJS

This section explains how to add new recipes with [KubeJS]. The mod has native integration for it.

## Starting a Recipe

In order to create a custom recipe, you have to use the `event.recipes.summoningrituals.altar` function inside the `recipes` event. It takes a single argument which is the [Catalyst] which can be any `IngredientJS` which means tags are also supported.  The maximum amount is 1.

**1.18**
```js
onEvent('recipes', event => {
    // starts the altar recipe builder with an Iron Ingot as Catalyst
    event.recipes.summoningrituals.altar("iron_ingot")
        // more code
});
```
**1.19+**
```js
ServerEvents.recipes(event => {
    // starts the altar recipe builder with an Iron Ingot as Catalyst
    event.recipes.summoningrituals.altar("iron_ingot")
        // more code
});
```

## Defining Outputs

A summoning recipe can have two kinds of outputs: mob outputs and item outputs.<br>
They are not exclusive and a recipe can have both output types.

### Item Outputs

For a simple item output, you can append one of the following functions to the altar recipe builder:

```js
// adds 3 Gold Ingots as output
.itemOutput('3x gold_ingot')
// adds a single Diamond as output
.itemOutput('diamond')
// adds 2 Stone Swords with specific NBT as output
.itemOutput(Item.of('stone_sword', 2, { foo: 'bar' }))
// omitting the namespace uses minecraft by default, for modded items, use this
.itemOutput('5x quark:limestone')
```

The functions can be chained to add more outputs to the recipe. In general, they all accept every kind of `ItemStackJS`.

In case you want to adjust the [offset] or the [spread] for an item output, you need to use the item output builder:

```js
.itemOutput(
    SummoningOutput.item(Item.of('stone_sword', 2, { Damage: 5 }))
        .offset(5, 2, 3)
        .spread(3, 0, 3)
)
```

### Mob Outputs

There is also a simple form for adding a mob output but since [KubeJS] has no wrapper for entities, you need to use the mob output builder for more advanced information:

```js
// adds a single Pig as output
.mobOutput('pig')
// adds a single Blizz from Thermal as output
.mobOutput('thermal:blizz')
```

The mob output builder also supports adjusting the count, the [offset], the [spread] and the NBT:

```js
.mobOutput(
    SummoningOutput.mob('blaze')
        .count(3)
        .offset(5, 2, 3)
        .spread(3, 0, 3)
        // gives all three blazes 50 health
        .data({ Health: 50, Attributes: [{ Name: 'generic.max_health', Base: 50 }] })
)
```

## Defining Inputs

Inputs refer to items that are placed on the Altar and consumed within the summoning ritual. They can be all kinds of `IngredientJS` which means they also support tags.

```js
// adds 64 Stone as input
.input('64x minecraft:stone')
// adds 2 Stone Swords with specific NBT as input
.input(Item.of('stone_sword', 2, { Damage: 5 }).strongNBT())
// adds 10 Amethyst Shards as input
.input(Item.of('amethyst_shard', 10))
// adds a single Glass Block from the glass tag as input
.input(Ingredient.of('#forge:glass'))
// the input function also supports varargs if you prefer that
.input('stone', '2x apple', 'thermal:blizz_powder')
```

## Defining Sacrifices

Sacrifices are mobs that are killed upon starting the ritual. You could also call them mob inputs. Sacrifices won't drop any loot when killed and will die instantly. They will only be used for the ritual if they are within the [Sacrifice Region].

```js
// adds 3 Pigs as sacrifice
.sacrifice('pig', 3)
// adds a single Sheep as sacrifice
.sacrifice('sheep')
// adds a single Blizz from Thermal as sacrifice
.sacrifice('thermal:blizz')
```

### Sacrifice Region

The region of sacrifices can be altered per recipe as well but it is optional. If not present, the default region (5x3x5) will be used.

```js
// this is the general format
.sacrificeRegion(width, height)
// sets the sacrifice region to 7x3x7 around the altar
.sacrificeRegion(5, 2)
```

## Adjusting the Recipe Time

The recipe time defines the number of ticks (20 ticks = 1 second) the ritual requires in order to finish. It's the duration between inserting the [Catalyst] and the spawning of the outputs.

By default, the recipe time is 100 ticks (5 seconds).

```js
// sets the recipe time to 200 ticks (10 seconds)
.recipeTime(200)
```

## Setting Recipe Conditions

### Block Below

The block below defines the exact block that has to be below the altar in order to start the ritual. It also supports block states so you can also use blocks that have to be rotated in a specific direction or lit furnaces.

By default, it can be any block and it won't be displayed in JEI/REI.

```js
// sets the required block below to Stone
.blockBelow('minecraft:stone')
// sets the required block below to a lit Furnace, unlit won't work
.blockBelow('minecraft:furnace', { lit: true })
```

### Daytime

This defines whether it has to be day or night in order for the ritual to work. Valid values are `day` and `night` as strings, case insensitive.<br>
By default, the daytime is set to `any`.

```js
.dayTime('day')
// this works too
.dayTime('nIGhT')
```

### Weather

The weather condition defines the weather required in order for the ritual to work. Valid values are `clear`, `rain` and `thunder` as strings, case insensitive. `clear` refers to sunny aka not raining *and* not thundering.<br>
By default, the weather is set to `any`.

```js
.weather('clear')
.weather('rain')
.weather('thunder')
```

## Example Recipe

```js
event.recipes.summoningrituals
    .altar(Ingredient.of("#forge:ingots"))
    .itemOutput('3x gold_ingot')
    .itemOutput('diamond')
    .mobOutput('wolf')
    .mobOutput(
        SummoningOutput.mob('blaze')
            .count(5)
            .offset(0, 3, 0)
            .spread(4, 0, 4)
            .data({ Health: 50, Attributes: [{ Name: 'generic.max_health', Base: 50 }] })
    )
    .input('64x minecraft:stone')
    .input('5x prismarine_shard')
    .input('10x amethyst_shard')
    .input(Ingredient.of('#forge:glass'))
    .sacrifice('pig', 3)
    .sacrifice('sheep')
    .sacrifice('cow')
    .sacrificeRegion(3, 3)
    .recipeTime(200)
    .blockBelow('minecraft:furnace', { lit: true })
    .dayTime('day')
    .weather('clear');
```

![](images/example-recipe.png)

# Datapack

This section won't explain how to create datapacks or where to store them. Please read the Minecraft wiki to learn how to create them.

## General Format

The most important thing is that the recipe type needs to be `summoningrituals:altar`.

Here is a brief overview of how a recipe could look:
```jsonc
{
    "type": "summoningrituals:altar",
    "catalyst": { "tag": "forge:ingots" },
    "outputs": [
        { "item": "minecraft:gold_ingot", "count": 3 },
        { "item": "minecraft:diamond" },
        { "mob": "minecraft:wolf" },
        {
            "mob": "minecraft:blaze",
            "count": 5,
            "data": "{Attributes:[{Base:50.0d,Name:\"generic.max_health\"}],Health:50.0d}",
            "offset": { "x": 0, "y": 3, "z": 0 },
            "spread": { "x": 4, "y": 0, "z": 4 }
        }
    ],
    "inputs": [
        { "ingredient": { "item": "minecraft:stone" }, "count": 64 },
        { "ingredient": { "item": "minecraft:prismarine_shard" }, "count": 5 },
        { "ingredient": { "item": "minecraft:amethyst_shard" }, "count": 10 },
        { "tag": "forge:glass" }
    ],
    "sacrifices": {
        "mobs": [{ "mob": "minecraft:pig", "count": 3 }, { "mob": "minecraft:sheep" }, { "mob": "minecraft:cow" }],
        "region": { "x": 3, "y": 3, "z": 3 }
    },
    "recipe_time": 200,
    "block_below": { "block": "minecraft:furnace", "properties": { "lit": "true" } },
    "day_time": "DAY",
    "weather": "CLEAR"
}
```

This example will result in the following recipe:<br>
![](images/example-recipe.png)

## Defining a Catalyst

The [Catalyst] can be any `Ingredient` which means tags are also supported. The maximum amount is 1.

```jsonc
// any ingot as catalyst
"catalyst": { "tag": "forge:ingots" }
// iron ingot as catalyst
"catalyst": { "item": "minecraft:iron_ingot" }
```

## Defining Outputs

A summoning recipe can have two kinds of outputs: mob outputs and item outputs.<br>
They are not exclusive and a recipe can have both output types.

Outputs need to be grouped inside a JSON array:

```jsonc
"outputs": [
    // your item and mob outputs here
]
```

### Item Outputs

For a simple item output, you can use one of the following snippets:

```jsonc
// adds 3 Gold Ingots as output
{ "item": "minecraft:gold_ingot", "count": 3 }
// adds a single Diamond as output
{ "item": "minecraft:diamond" }
```

In case you want to adjust the [offset], the [spread] or the NBT for an item output in a different way, you can use additional properties:

```jsonc
{
    "item": "minecraft:iron_sword",
    "count": 8,
    "nbt": "{Damage:0}",
    "offset": { "x": 0, "y": 3, "z": 0 },
    "spread": { "x": 4, "y": 0, "z": 4 }
}
```

### Mob Outputs

You can simply add a mob as output by using the following snippets:

```jsonc
// adds a single pig as output
{ "mob": "minecraft:pig" }
// adds a single Blizz from Thermal as output
{ "mob": "thermal:blizz" },
```

If you want to edit the count, the [offset], the [spread] and the NBT:

```jsonc
{
    "mob": "minecraft:blaze",
    "count": 5,
    "data": "{Attributes:[{Base:50.0d,Name:\"generic.max_health\"}],Health:50.0d}",
    "offset": { "x": 0, "y": 3, "z": 0 },
    "spread": { "x": 4, "y": 0, "z": 4 }
}
```

## Defining Inputs

Inputs refer to items that are placed on the Altar and consumed within the summoning ritual. They can be `Ingredient`s so they also support tags.

Inputs need to be grouped inside a JSON array:

```jsonc
"inputs": [
    // your inputs here
]
```

You can simply add an item input by using the following snippets:

```jsonc
// adds 64 Stone as input
{ "ingredient": { "item": "minecraft:stone" }, "count": 64 }
// adds a single Stone as input
{ "item": "minecraft:stone" }
// adds 10 Amethyst Shards as input
{ "ingredient": { "item": "minecraft:amethyst_shard" }, "count": 10 }
// adds a single Glass Block from the glass tag as input
{ "tag": "forge:glass" }
// adds 10 Glass Blocks from the glass tag as input
{ "ingredient": { "tag": "forge:glass" }, "count": 10 }
```

## Defining Sacrifices

Sacrifices are mobs that are killed upon starting the ritual. You could also call them mob inputs. Sacrifices won't drop any loot when killed and will die instantly. They will only be used for the ritual if they are within the [Sacrifice Region].

The sacrifices need to be grouped inside a JSON array within a JSON object:

```jsonc
// this JSON object holds all information regarding sacrifices
// optional | if not present, the ritual will not require sacrifices
"sacrifices": {
    "mobs": [
        // this JSON array holds the sacrifices
    ]
}
```

You can simply add a sacrifice by using the following snippets:

```jsonc
// adds 3 Pigs as sacrifice
{ "mob": "minecraft:pig", "count": 3 }
// adds a single Sheep as sacrifice
{ "mob": "minecraft:sheep" }
// adds a single Blizz from Thermal as sacrifice
{ "mob": "thermal:blizz" }
```

### Sacrifice Region

The region of sacrifices can be altered per recipe as well but it is optional. If not present, the default region (5x3x5) will be used.

```jsonc
"sacrifices": {
    "mobs": [],
    "region": { "x": 3, "y": 3, "z": 3 }
}
```

## Adjusting the Recipe Time

The recipe time defines the number of ticks (20 ticks = 1 second) the ritual requires in order to finish. It's the duration between inserting the [Catalyst] and the spawning of the outputs.

By default, the recipe time is 100 ticks (5 seconds).

```jsonc
// sets the recipe time to 200 ticks (10 seconds)
"recipe_time": 200
```

## Setting Recipe Conditions

### Block Below

The block below defines the exact block that has to be below the altar in order to start the ritual. It also supports block states so you can also use blocks that have to be rotated in a specific direction or lit furnaces.

By default, it can be any block and it won't be displayed in JEI/REI.

```jsonc
// sets the required block below to Stone
"block_below": { "block": "minecraft:stone" }
// sets the required block below to a lit Furnace, unlit won't work
"block_below": { "block": "minecraft:furnace", "properties": { "lit": "true" } }
```

### Daytime

This defines whether it has to be day or night in order for the ritual to work. Valid values are `day` and `night` as strings, case insensitive.<br>
By default, the daytime is set to `any`.

```jsonc
"day_time": "day"
// this works too
"day_time": "nIGhT"
```

### Weather

The weather condition defines the weather required in order for the ritual to work. Valid values are `clear`, `rain` and `thunder` as strings, case insensitive. `clear` refers to sunny aka not raining *and* not thundering.<br>
By default, the weather is set to `any`.

```jsonc
"weather": "clear"
"weather": "rain"
"weather": "thunder"
```

<!-- Links -->
[catalyst]: https://github.com/AlmostReliable/summoningrituals-forge/wiki/Explanation#catalyst
[offset]: https://github.com/AlmostReliable/summoningrituals-forge/wiki/Explanation#offset
[spread]: https://github.com/AlmostReliable/summoningrituals-forge/wiki/Explanation#spread
[sacrifice region]: https://github.com/AlmostReliable/summoningrituals-forge/wiki/Explanation#sacrifice-region
[kubejs]: https://www.curseforge.com/minecraft/mc-mods/kubejs
