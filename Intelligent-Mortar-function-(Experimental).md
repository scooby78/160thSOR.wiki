# Intelligent Mortar function
by Scooby

## Description:

This is optimised for both SP and MP gameplay.

Will take over an infantry unit (defined as a spotter) when a defined unit side (Blufor, Opfor, etc) moves within range (currently set to 1000m). Once the unit is controlled by the script (spotting mode), it will pull out binoculars and will transfer artillery coordinates to a singular artillery gunner (not the hardware).

**Coordinates sent to the gunner have a fixed AND a random error to stop the AI sniping the target.**

The spotter will not be Zeus controllable while in spotting mode although after the currently selected target (the unit the spotter is watching) gets within 100m, the script will release control of the unit and allow the AI to return fire and runaway:

* If the AI successfully evades the target, it will return to spotting mode automatically.
* If the Spotter or the Artillery gunner is killed the script will self-terminate.  

## Syntax:

**If placed in the Spotter's init field:**

`nul= [this, Name_of_Mortar_unit,'Class_to_hunt'] spawn SOR_fnc_mortar;`

***

**If placed in a trigger init field:**

`nul= [Name_of_Spotter, Name_of_Mortar_unit,'Class_to_hunt'] spawn SOR_fnc_mortar;`

***

**Suggested classnames to set for target search criteria:**

`'Civilian'` (Civilian)

`'SoldierWB'` (Blufor)

`'SoldierEB'` (Opfor)

`'SoldierGB'` (Independent)


**Ammo Types Used:**

Opfor Mortars:

* MK6 Mortar 		(O_Mortar_01_F) 	uses `'8Rnd_82mm_Mo_shells'`

* 2B14-1 'Podnos'	(rhs_2b14_82mm_vdv) uses `'rhs_mag_3vo18_10'`

Opfor Artillery:

* 2A18M (D-30A)	(rhs_D30_vdv)		uses `'rhs_mag_3of56_10'`

## Example:

`nul= [this, mortar1 ,'SoldierWB'] spawn SOR_fnc_mortar; `

If placed in the Spotter's init field, Blufor units will be hunted and fire missions will be sent to `mortar1` (the gunner).


***


`nul= [spotter1, mortar1 ,'SoldierWB'] spawn SOR_fnc_mortar; `

If placed in a waypoint or a trigger 'on activation' field, will make `spotter1` hunt Blufor units  and fire missions will be sent to `mortar1` (the gunner).
***




**Note: If the spotter is the same class as the uint hunted, the spotter will kill itself.**

The script can be PAUSED via ZEUS or console by using the global execution... 

`SOR_ARTI_PAUSE = true;`

***

The script can be DISABLED via ZEUS or console by using the global execution... 

`SOR_ARTI_STOP = true;`

