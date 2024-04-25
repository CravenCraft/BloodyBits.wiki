# Config System
Bloody Bit's has a fairly in depth configuration system. It's broken up into two parts: The **Common Config** for changes related to the server and client, and the **Client Config** for changes just related to the client.

## Common Config
This config mainly controls the amount of blood entities allowed at any given time, their despawn time, how close they have to be to any given player to trigger, and what entities do not bleed.
* `despawn_time` How many ticks (20 ticks = 1 second) until a blood spatter/chunk will fully disappear. **NOTE**: spatters and chunks will slowly fade away or shrink based on this time. So, setting it as longer or shorter will increase or decrease this fade/shrink time respectively.
* `max_spatters` How many blood spatters can be in a given world at once. This is determined per world, **NOT** per player. So, having a relatively large number will make sense. The default is **2000**.
* `show_blood_chunks` Determines whether or not the mod should replace an entity's death poof particles with a spray of blood chunks. This could potentially be heavier on the server since it's introducing more entities. So, I left this as optional. This is on by default.
* `max_chunks` Similar to the above `max_spatters` in that it determines the max amount of chunks allowed to exist in a given world at once. This can be lower since these only spawn whenever an entity dies, and not when its damaged. The default is **1000**.
* `distance_to_players` How close in blocks an entity has to be to a player in order for it to spray blood when damaged.
* `solid_entities` A list that determines what entities do not bleed. This generally includes entities like `skeletons` and the `wither`. 
Any modded entity can also be added to the list. Just make sure to include the mod prefix (e.x., `alexsmobs:bison`). 