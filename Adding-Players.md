## Loading the library into your mod:
Obtain the lua file and bundle it with your mod. In your main.lua, after where you register your mod, input this:
```Lua
local yourmodhere = RegisterMod("mymod", 1)
local costumeProtector = include("character_costume_protector") --The path to the file
costumeProtector:Init(yourmodhere)
```
The yourmodhere variable and using "mymod" as its name is purely an example. Make sure to use your own mod's RegisterMod with custom names.

***

## Adding your character to the library:
Putting your character into the system involves calling a function inside a player init callback. These are the only requirements for the library to add your character. A clear example shown below:
```Lua
local PLAYER_EEVEE = Isaac.GetPlayerTypeByName("Eevee", false)
local COSTUME_EEVEE_FLIGHT = Isaac.GetCostumeIdByPath("gfx/characters/costume_eevee_flight.anm2")

function mod:PlayerInit(player)
    costumeProtector:AddPlayer(
        player, --Required that you pass EntityPlayer
        PLAYER_EEVEE, --Your character's PlayerType
        "gfx/characters/costumes/character_eevee.png", --Your character's spritesheet
    )
end
mod:AddCallback(ModCallbacks.MC_POST_PLAYER_INIT, mod.PlayerInit)
```
There's also room to optionally add a normal costume, flight costume, or custom flight spritesheet (Similar to Azazel, where his wings are part of his spritesheet). Just extend the function as shown below. You can simply leave any one of these as "nil" without the quotations if don't want to include it.
```Lua
costumeProtector:AddPlayer(
    player,
    PLAYER_EEVEE,
    "gfx/characters/costumes/character_eevee.png",
    COSTUME_EEVEE_FLIGHT, --A separate costume that is added for all cases that you ever gain flight.
    "gfx/characters/costumes/character_eevee_flight.png", --Your character's spritesheet, but customized to have your flight costume.
    COSTUME_EEVEE --Your character's additional costume. Hair, ears, whatever.
)
```

***

## Updating the player
In the case that you want to update the player's attributes, you can call a unique function: "UpdatePlayer".

```Lua
costumeProtector:UpdatePlayer(
    EntityPlayer,
    PlayerType,
    Normal Spritesheet,
    Flight Costume,
    Flight Spritesheet,
    Extra Costume
)
```
All of these aside from the EntityPlayer and PlayerType are optional. The end of the function will trigger a costume reset.
