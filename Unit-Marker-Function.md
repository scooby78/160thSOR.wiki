# Scripted markers for units and objects
By Scooby
## Description:
This function allows the mission maker to create a self tracking marker on any unit or object of their choosing.  It will also allow for variation in the update refresh times.

## Syntax:
(2 possible options)

***

Call the function by inserting into the unit's init..

nul = [this,"**enter_marker's_name_here**"] spawn SOR_fnc_markUnits;

(The default time is 5 secs)

***

Add custom time delay

nul = [this,"**enter_marker's_name_here**",**time_in_seconds**] spawn SOR_fnc_markUnits;" 

***

Markers can be disabled by a globally executing 

**MARKERS_OFF = true**