# Blood Spatters
## Custom Colors
An entity will leave different colored blood spatters depending on its defined blood color. Out of the box all entities will default to a red color (this includes most modded entities as well), but any entity can be configured to have any blood type. In the mod's config there will be some default overrides such as spider blood being green and enderman blood being purple.
![blood_spatters](https://github.com/CravenCraft/BloodyBits/assets/51929356/a891ffdd-e0b5-4f17-b465-7e026ae0d00c)
## Spatter Sliding
Blood spatters will slowly slide down when on a wall.
![spatter_slide](https://github.com/CravenCraft/BloodyBits/assets/51929356/0e822031-7d26-4b6e-863b-df4df7a9326f)
## Dripping
When blood spatters on the ceiling it will begin to drip.
![blood_drip](https://github.com/CravenCraft/BloodyBits/assets/51929356/32659368-2fdf-45db-9713-6584eeb85372)
## Washing Away
When a blood spatter comes into contact with water (rain or a body of water) it will wash away.
![rain_wash](https://github.com/CravenCraft/BloodyBits/assets/51929356/fae0c091-71b2-4b4d-b78c-b81c0036f54e)
![water_wash](https://github.com/CravenCraft/BloodyBits/assets/51929356/f07062a5-eba4-46f4-b76a-345424b0d3b7)





# Entity Damage
Entities now display damage in the form of texturing based on their blood types. I've implemented this in a way where it should support **_almost all modded entities_** as well! If a modded entity does not display textured damage, then it's likely that it either uses multiple texture atlases or a different method of rendering (which makes the `Epic Fight Mod` currently incompatible with this feature as of now).
## Mobs With Blood
![pillager_damage](https://github.com/CravenCraft/BloodyBits/assets/51929356/9e616f00-ae72-4fb4-8fc5-f383ddb8864b)
![spider_damage](https://github.com/CravenCraft/BloodyBits/assets/51929356/85e67530-9e3a-4409-a854-98209b86d62c)
## Mobs Without Blood
Mobs that don't bleed will instead crumble away by removing pixels from the model. This includes mobs such as the skeleton and wither skeleton out of the box, but others can also be added to a list in the `Common Config`.
![broken_skeleton](https://github.com/CravenCraft/BloodyBits/assets/51929356/75885dae-9dc4-4cdc-a26e-0925597fc772)

