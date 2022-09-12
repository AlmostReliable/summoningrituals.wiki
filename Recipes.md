By default, the mod does not provide any recipes. Since Summoning Rituals is made for pack developers, you have to add recipes on your own.

You can do that with datapacks because all recipes are JSON-based or by using [KubeJS]. The mod ships with native integration for it.

# Starting a Recipe

In order to create a custom recipe, you have to use the `event.recipes.summoningrituals.altar` function inside your recipes event. It takes a single argument which is the [Catalyst](Explanation) which can be any `IngredientJS` so tags are also supported.

```js
onEvent('recipes', event => {
    event.recipes.summoningrituals.altar("iron_ingot")
        // more code
});
```

This example starts the altar recipe builder with an Iron Ingot as the [Catalyst](Explanation).

# Defining Outputs

A summon recipe can have two kinds of outputs: mob outputs and item outputs.<br>
They are not exclusive and a recipe can have both output types.

## Item Outputs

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

In case you want to adjust the [offset](Explanation), the [spread](Explanation) or the NBT for an item output in a different way, you need to use the item output builder:

```js
.itemOutput(
    SummoningOutput.item('3x sword')
        .offset(5, 2, 3)
        .spread(3, 0, 3)
        .data({ foo: 'bar' })
)
```

## Mob Outputs

There is also a simple form for adding a mob output but since [KubeJS] has no wrapper for entities, you need to use the mob output builder for more advanced information:

```js
// adds a single pig as output
.mobOutput('pig')
// adds a single Blizz from Thermal as output
.mobOutput('thermal:blizz')
```

The mob output builder also supports adjusting the count, the [offset](Explanation), the [spread](Explanation) and the NBT:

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

# Defining Inputs

Inputs refer to items that are placed on the Altar and consumed within the summoning ritual. They can be all kinds of `IngredientJS` so they also support tags.

```js
// adds 64 Stone as input
.input('64x minecraft:stone')
// adds 2 Stone Swords with specific NBT as input
.input(Ingredient.of('stone_sword', 2, { foo: 'bar' }))
// adds 10 Amethyst Shards as input
.input(Ingredient.of('amethyst_shard', 10))
// adds a single Glass Block from the glass tag as input
.input(Ingredient.of('#forge:glass'))
// the input function also supports varargs if you prefer that
.input('stone', '2x apple', 'thermal:blizz_powder')
```

# Defining Sacrifices

Sacrifices are mobs that are killed upon starting the ritual. You could also call them mob inputs. Sacrifices won't drop any loot when killed and will die instantly. They will only be used for the ritual if they are within the [Sacrifice Region](Explanation).

```js
// adds 3 Pigs as sacrifice
.sacrifice('pig', 3)
// adds a single Sheep as sacrifice
.sacrifice('sheep')
// adds a single Blizz from Thermal as sacrifice
.sacrifice('thermal:blizz')
```

## Sacrifice Region

The region of sacrifices can be altered per recipe as well.

By default, the region is 5x3x5 with the Altar being in the center.

```js
// this is the general format
.sacrificeRegion(width, height)
// sets the sacrifice region to 7x3x7 around the altar
.sacrificeRegion(5, 2)
```

# Adjusting the Recipe Time

The recipe time defines the number of ticks (20 ticks = 1 second) the ritual requires in order to finish. It's the duration between inserting the [Catalyst](Explanation) and the spawning of the outputs.

By default, the recipe time is 100 ticks (5 seconds).

```js
// sets the recipe time to 200 ticks (10 seconds)
.recipeTime(200)
```

# Setting Recipe Conditions

## Block Below

The block below defines the exact block that has to be below the altar in order to start the ritual. It also supports block states so you can also use blocks that have to be rotated in a specific direction or lit furnaces.

By default, it can be any block and it won't be displayed in JEI/REI.

```js
// sets the required block below to Stone
.blockBelow('minecraft:stone')
// sets the required block below to a lit Furnace, unlit won't work
.blockBelow('minecraft:furnace', { lit: true })
```

## Daytime

This defines whether it has to be day or night in order for the ritual to work. Valid values are `day` and `night` as strings, case insensitive.<br>
By default, the daytime is set to `any`.

```js
.dayTime('day')
// this works too
.dayTime('nIGhT')
```

## Weather

The weather condition defines the weather required in order for the ritual to work. Valid values are `clear`, `rain` and `thunder` as strings, case insensitive. `clear` refers to sunny aka not raining *and* not thundering.<br>
By default, the weather is set to `any`.

```js
.weather('clear')
.weather('rain')
.weather('thunder')
```

# Example Recipe

```js
event.recipes.summoningrituals
    .altar('iron_ingot')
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
    .dayTime('day');
    .weather('clear')
```

<!-- Links -->
[kubejs]: https://www.curseforge.com/minecraft/mc-mods/kubejs
