# Intelligent Mortar function
by Scooby

## Description:

This is optimised for both SP and MP gameplay.

Will take over an infantry unit (defined as a spotter), when a defined unit side (Blufor, Opfor, etc) moves within range (currently set to 1000m). 
Once the unit is controlled by the script (spotting mode), it will pull out binoculars and will transfer artillery coordinates to the closest defined artillery piece.

**Coordinates sent to the gunner have a fixed AND a random error to stop the AI sniping the target.**

The spotter will not be Zeus (waypoint) controllable but will be (remote) controllable while in spotting mode although after the currently selected target (the unit the spotter is watching) gets within a defined distance (Default is 400m), the script will release control of the unit and allow the AI to return fire runaway and follow waypoint commands:

* If the AI successfully evades the target, it will return to spotting mode automatically.
* If the Spotter or the Artillery gunner is killed the script will self-terminate along with the remainder of either Gunner or Spotter.
* If the Spotter and the target are not in a clear line of sight, fire missions won't be called in.
* If the Target is unconscious, fire missions won't be called in.

***This script will auto throttle based on server performance and will self terminate if required***

## Syntax:
**Simplest method is to place down a compatible artillery unit (2B14-1 'Podnos') and place down a premade Artillery Spotter Unit**

This will seek out the closest controllable unit (stop nearby additional artillery units from auto firing) and begin sending grids when able.
***

**If placed in the Spotter's init field:**

`nul= [this, Range_of_Spotter, Flee_Distance ,'Class_to_hunt', 'Arti_Unit_Class'] spawn SOR_fnc_mortar;`

***

**If placed in a trigger init field:**

`nul= [Name_of_Spotter, Range_of_Spotter, Flee_Distance ,'Class_to_hunt', 'Arti_Unit_Class'] spawn SOR_fnc_mortar;`

***

**Suggested classnames to set for target search criteria:**

`'Civilian'` (Civilian)

`'SoldierWB'` (Blufor)

`'SoldierEB'` (Opfor)

`'SoldierGB'` (Independent)


**Ammo Types Used:**

Opfor Mortars:

* MK6 Mortar uses `'8Rnd_82mm_Mo_shells'`

* 2B14-1 'Podnos' uses `'rhs_mag_3vo18_10'`

Opfor Artillery:

* 2A18M (D-30A)	uses `'rhs_mag_3of56_10'`

## Example:

`nul= [this, 1000, 400 ,'SoldierWB','SOR_FACTION_PMC_Mortar_D'] spawn SOR_fnc_mortar; `

If placed in the Spotter's init field, Blufor units will be hunted and fire missions will be sent to the closest valid mortar unit (SOR_FACTION_PMC_Mortar_D).


***


`nul= [spotter1, 1000, 400 ,'SoldierWB', 'SOR_FACTION_PMC_Mortar_D'] spawn SOR_fnc_mortar;`

If placed in a waypoint or a trigger 'on activation' field, will make **Spotter1** hunt Blufor units  and fire missions will be sent to the closest valid mortar unit (SOR_FACTION_PMC_Mortar_D).
***


**Note: If the spotter is the same class as the uint hunted, the spotter will kill itself.**

The script can be PAUSED via ZEUS or console by using the global execution... 

`SOR_ARTI_PAUSE = true;`

***

The script can be DISABLED via ZEUS or console by using the global execution... 

`SOR_ARTI_STOP = true;`

