# /isorender

The `/isorender` command is the core of this mod. It can launch all rendering operations the mod is currently capable of and also serves to change some options in the runtime config.

This page lists the basic subcommands and what they do.

***
### `/isorender item`
Opens the rendering screen for the item you provide as argument (supports NBT). You can omit this argument to render the item you're currently holding.

Examples:

`/isorender item minecraft:diamond`

`/isorender item minecraft:diamond_sword{Enchantments:[{id:"sharpness",lvl:10}]}`

***
### `/isorender block`
Opens the rendering screen for the block you provide as argument (supports both NBT and BlockState data). You can omit this argument to render the block you're currently looking at.

Examples:

`/isorender block minecraft:cobblestone`

`/isorender block minecraft:furnace[lit=true]`

`/isorender block minecraft:furnace[facing=west]{Items:[{Slot:0b, Count: 1b, id: "minecraft:coal"}]}`

***
### `/isorender entity`
Opens the rendering screen for the entity you provide as argument. You can specify an NBT tag as a second argument.

Examples:

`/isorender entity minecraft:blaze`


`/isorender entity minecraft:zombie {IsBaby:1b}`

***
### `/isorender area`
Takes two coordinate arguments and renders the area between those. For the sake of simplicity, this is currently not culled, meaning that rendering a few thousand blocks and over will start to lag.

Example: 

`/isorender area 3 63 -120 8 66 -123`

***
### `/isorender creative_tab`
This is used to render all the items or blocks contained in a creative tab. The first argument will the name of that tab, the second will be either `atlas` or `batch`

 - `atlas` will render an atlas (or overview if you will) of all items in that tab
 - `batch` takes another argument `blocks` or `items`, and will automagically export all blocks or items in that tab into separate images

Examples:

`/isorender creative_tab brewing atlas`

`/isorender creative_tab redstone batch blocks`