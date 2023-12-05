## Loading the library into your mod:
Get the "characterCostumeProtector.lua" file from this GitHub page or from subscribing to the workshop mod. Drop it anywhere inside your mod folder, make a main.lua file at the root of your mod folder if you hadn't already, and input this:
```Lua
local yourmodhere = RegisterMod("mymod", 1)
local costumeProtector = include("characterCostumeProtector")
costumeProtector:Init(yourmodhere)
```
"yourmodhere" and "mymod" are just placeholder examples that you can name whatever you want.
Inside the include function is where you would put the path to the lua file you downloaded. If it's right at the root of the mod folder, it stays just as displayed above. If it were say, in another folder named "luas", you would instead put:
```Lua
local costumeProtector = include("luas.characterCostumeProtector")
```
***

## Adding your character to the library:
Below is an example it utilize the very basics of setting up your character with the library. You need:
* A callback that passes EntityPlayer
* Your character's PlayerType
* The file path to your character's spritesheet
The first of which is pretty easy. MC_POST_PLAYER_INIT will ensure that you character is added the moment a player is initialized. Example below:
```Lua
local PLAYER_CHAR = Isaac.GetPlayerTypeByName("MyCharacter", false)

function yourmodhere:PlayerInit(player)
    costumeProtector:AddPlayer(
        player, --EntityPlayer provided by the MC_POST_PLAYER_INIT callback
        PLAYER_CHAR, --Your character's PlayerType
        "gfx/characters/costumes/character_mycharacter.png", --Your character's spritesheet
    )
end
yourmodhere:AddCallback(ModCallbacks.MC_POST_PLAYER_INIT, yourmodhere.PlayerInit)
```
Vanilla and modded characters alike may be added to the protector, this using a modded one as an example. These are the absolute requirements to call AddPlayer. You can also add a normal costume, flight costume, or custom flight spritesheet (Similar to Azazel, where his wings are part of his spritesheet). Just extend the function as shown below. You can simply leave any one of these as "nil" without the quotations if don't want to include it.
```Lua

local COSTUME_CHAR = Isaac.GetCostumeIdByPath("gfx/characters/costume_mycharacter.anm2")
local COSTUME_CHAR_FLIGHT = Isaac.GetCostumeIdByPath("gfx/characters/costume_mycharacter_flight.anm2")

function yourmodhere:PlayerInit(player)
    costumeProtector:AddPlayer(
        player,
        PLAYER_CHAR,
        "gfx/characters/costumes/character_mycharacter.png",
        COSTUME_CHAR_FLIGHT, --A separate costume that is added for all cases that you ever gain flight.
        "gfx/characters/costumes/character_mycharacter_flight.png", --Your character's spritesheet, but used for when you have flight.
        COSTUME_CHAR --Your character's additional costume. Hair, ears, whatever.
    )
end
```
An example of not wanting a flight spritesheet or costume
```Lua
costumeProtector:AddPlayer(
    player,
    PLAYER_CHAR,
    "gfx/characters/costumes/character_mycharacter.png",
    nil,
    nil,
    COSTUME_CHAR
)
```