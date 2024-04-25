# Config System
Bloody Bit's has a fairly in depth configuration system. It's broken up into two parts: The **Common Config** for changes related to the server and client, and the **Client Config** for changes just related to the client.

## Common Config
This config mainly controls the amount of blood entities allowed at any given time, their despawn time, how close they have to be to any given player to trigger, and what entities do not bleed.
* `despawn_time` How many ticks (20 ticks = 1 second) until a blood spatter/chunk will fully disappear. **NOTE**: spatters and chunks will slowly fade away or shrink based on this time. So, setting it as longer or shorter will increase or decrease this fade/shrink time respectively.
* `max_spatters` How many blood spatters can be in a given world at once. This is determined per world, **NOT** per player. So, having a relatively large number will make sense. The default is **2000**.
* `show_blood_chunks` Determines whether or not the mod should replace an entity's death poof particles with a spray of blood chunks. This could potentially be heavier on the server since it's introducing more entities. So, I left this as optional. This is on by default.
* `max_chunks` Similar to the above `max_spatters` in that it determines the max amount of chunks allowed to exist in a given world at once. This can be lower since these only spawn whenever an entity dies, and not when its damaged. The default is **1000**.
* `distance_to_players` How close in blocks an entity has to be to a player in order for it to spray blood when damaged.
* `solid_entities` A list that determines what entities do not bleed. This generally includes entities like `skeletons` and the `wither`. Any modded entity can also be added to the list. Just make sure to include the mod prefix (e.x., `alexsmobs:bison`). 

## Client Config
This config controls whether or not mobs should show damage. 
* `show_mob_damage` On by default. Will show damage on a mob in the form of bloodying the model of the mob based on the amount of missing health it has. Out of the box this should be supported for all vanilla entities and _most_ modded entities. Certain modded mobs won't be supported (**yet**) as they use different rendering methods than Minecraft does. Some examples of mods that won't show entity damage are `Epic Fight`, `DoomMC`, and `Ice and Fire` (Mainly just the dragons in that mod). But don't worry. You can leave this as true if you're still using those mods. Their entities will simply just retain their normal models.
* `entity_damage_percent` How much of the entity should be covered in blood based on its current damage. If this is 100%, then when an entity is at 5% health it will have 95% of its model covered in blood.

## Blood Colors
There is an additional folder that will be generated whenever the mod is first loaded in. That is the `bloodybits_colors` folder, and within that folder with be a JSON file titled `blood_mobs.json`. This JSON file will contain arrays that have hex color values for particular mobs. Any additional hex color with a list of mobs can be added to this file.

Example:
```
  "#c832ff": [
    "minecraft:enderman",
    "minecraft:shulker",
    "minecraft:ender_dragon",
    "minecraft:endermite",
    "minecraft:pillager"
  ]
```
* `"#c832ff"` Represents the hex color value for the array. You can easily figure out what hex values are for what colors using any color picker online to generate a hex value ([example](https://www.google.com/search?q=hex+color+picker&oq=hex+color+p&gs_lcrp=EgZjaHJvbWUqDQgAEAAYgwEYsQMYgAQyDQgAEAAYgwEYsQMYgAQyBggBEEUYOTIHCAIQABiABDIKCAMQABixAxiABDIGCAQQBRhAMgYIBRBFGDwyBggGEEUYPDIGCAcQRRg80gEINDY2NGowajeoAgCwAgA&sourceid=chrome&ie=UTF-8))
* `"minecraft:enderman"` Is one of the items in the array. It represents the vanilla Minecraft Enderman, but you can add any modded entity to this list so long as you remember to include the mod's prefix (e.x., `"alexsmobs:tiger"`).