# Suicide Bomber function
by Scooby

## Description:

This is optimised for both SP and MP gameplay.

Will control a unit to wait for a pre-defined unit to move within range, it will then hunt and attempt to kill the unit.  
If the unit escapes the bomber, then the bomber will return to it's original starting position and await another unit to move within range.
If whilst returning to "home" the bomber finds another victim, it will re-engage and re-attempt to kill it's new target.

* The script will self-terminate once the bomber is dead.

## Syntax:

**Place in the bomber's init field:**

`nul= [this,'Class_to_hunt'] spawn SOR_fnc_bomber;`

***

**If placed in a trigger init field:**

`nul= [Name_of_Spotter, Name_of_Mortar_unit,'Class_to_hunt'] spawn SOR_fnc_mortar;`

***

Suggested classnames to set for target search criteria:

`'Civilian'` (Civilian)

`'SoldierWB'` (Blufor)

`'SoldierEB'` (Opfor);

`'SoldierGB'` (Independent)

## Example:

`nul= [this,'SoldierWB'] spawn SOR_fnc_bomber;` 

Will hunt hunt Blufor units.

**Note: Do not use the same class of unit as the bomber as the class to be hunted of the bomber will kill itself.**

Note: The script can do disabled via ZEUS or console by using the global execution... `SOR_BOMBER_ACTIVE = false;` 

(This will kill the bomber.)

