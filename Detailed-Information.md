Here you'll find all sorts of information on the Character Costume Protector library to help give a better understanding of its functionality.

## Costume Reset Triggers

Most of this library is built around having many specific checks for detecting cases in which a costume would be added to the player, and afterwards triggering a costume reset. 

Checks that immediately trigger a costume reset:
* Calling AddPlayer or UpdatePlayer.
* The player's collectible count changes.
* The player's number of TemporaryEffects change.
* Updating if the player has Tick, Red Patch, or Azazel's Stump active or not.
* Updating if the player has flight or not.
* Reviving from a co-op ghost.
* Entering a new level with MissingNo.

Checks that have a 1-frame delay before triggering a costume reset:
* Using an active item that would add a costume. These actives are: Razor Blade, Book of Belial, Mom's Bra, The Nail, My Little Unicorn, Gamekid, Shoop Da Whoop, A Pony, White Pony, D4, D100, Delirious, Larynx, Sulfur, and Lemegeton.
* Getting hit or clearing a room if the player has Astral Projection active.

Checks that only remove that specific item's costume directly:
* Entering a new room with Whore of Babylon or Empty Vessel active.
* Entering a new room.
* Obtaining invincibility via Taurus at 2.0 speed.
* Entering a new room with Modeling Clay, looking at the specific item that it mimics that room.

***

## Resetting Costumes

After any of the checks above trigger a costume reset, it calls a function that immediately starts by calling player:ClearCostumes(). After that, the following happens in order:

* The player's spritesheet is updated on layers 12, 4, 2, and 1 with the spritesheet path you gave the protected player. If the player has flight and a flight spritesheet was given to the player, that path is used instead.
* If you have a flight costume on your protected character and they have flight, it is added.
* If you have an extra null costume on your protected character, it is added.
* If the player has any whitelisted collectible costumes, those are added. Most of the active items that cause a costume reset are set to only be added if their effect is active before adding that item's costume.
*  If the player has any whitelisted NullItemID costumes, their costumes are added. These only work with the vanilla NullItemIDs, and if they can be detected as a TemporaryEffect (or transformation) and, if so, it's currently active. NullItemIDs that do not have a costume are blacklisted from going through this process.
* Specific situations with costumes that cannot be accounted for through the previous steps are dealt with at the end. Having Empty Vessel's effect active (the collectible's effect, not the NullItemID) and having its NullItemID whitelisted will add its NullItemID costume. Having NullItemID.ID_HOLY_CARD active will add Holy Mantle's costume. Having two of Brimstone, Guppy's Eye, or Glass Eye will add its unique "double" NullItemID costume.

***

## Costumes whitelisted by default

Some costumes retain information that will always be added to the player by default. You can set these to false through the costume whitelist functions provided by this library if you do not wish to have them active.

* Book of Shadows: So your shield is visible
* Holy Mantle: Knowing if you're able to take a hit for free.
* Dad's Ring: Seeing the radius around the player that enemies will be petrified.
* Spirit Shackles' Soul/Astral Projection/Lost's Curse: Identifying that the player is in a ghost form.
* Mars' NullItemID: Seeing if Mars is charged through the steam that emits from the player's nose.
* Tooth and Nail: Knowing when the invincibility effect activates and de-activates.
* Esau Jr: Technically being a different character, this helps to remember whether the player is Esau Jr. or your regular character.
* Spirit Shackles: Identifying if its effect can be triggered or not, the shackles being blue if it can save the player from death, and grey otherwise, returning to blue if a soul heart is obtained.