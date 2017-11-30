# Intelligent Mortar function
by Scooby

## Description:

Will take over an artilery unit (and create a crew if empty) then add a spotter unit.  When a defined unit side (Blufor, Opfor, etc) moves within range (1000m recommended) the spotter (if he can 'SEE' the target) will
enter 'spotting mode'.  It will pull out binoculars and transfer artillery coordinates to the artillery crew.

Coordinates sent to the gunner have a fixed AND a random error to stop the AI sniping the target.

The spotter will not be Zeus controllable while in spotting mode although can be remote controled.  After the currently observed target (by the spotter) gets within a defined distance (400m recommended), the script will
release control of the unit and allow the AI to return fire and runaway.

* If the AI successfully evades the target, it will return to spotting mode automatically.
* If the Spotter or the Artillery gunner is killed the script will self-terminate along with the remainder of either Gunner or Spotter.
* If the Spotter and the target are not in a clear line of sight, fire missions won't be called in.
* If the Target is unconscious, fire missions won't be called in.

***This script will auto throttle based on server performance and will self terminate if required***

## Syntax:
***Simplest method is to place down a 'Mortar (scripted) 160thSOR unit\artillery selections***

This will set up a spotter and artillery unit and begin sending grids when able.
***

**If placed in the Artillery Gun's init field:**

`nul= [this, Range_of_Spotter, Spotter_Flee_Distance ,'Class_to_hunt'] spawn SOPFOR_fnc_mortar;`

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

## Example:

`nul= [this, 1000, 400 ,'SoldierWB'] spawn SOPFOR_fnc_mortar;`

If placed in a MK6 Mortar or 2B14-1 'Podnos' init field, Blufor units will be hunted by a spotter and fire missions will be sent to the arti.

**Note: If the spotter is the same class as the uint hunted, the spotter will kill itself.**
***

The script can be PAUSED via ZEUS or console by using the global execution... 

`SOR_ARTI_PAUSE = true;`

***

The script can be DISABLED via ZEUS or console by using the global execution... 

`SOR_ARTI_STOP = true;`

