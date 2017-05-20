# Scripted markers for units and objects
By Scooby
## Description:
This function creates predetermined markers on mission specific units or objects.  It will assertain the correct marker type and name based on the list below.  It can also allow for variation in the update refresh times.

***

## Possible Marker Names:

Battalion Lead:
`"G","H1","T","J"`

***

Infantry Elements:
`"AA","A1","A2","BA","B1","B2","CA","C1","C2","DA","D1","D2","V"`

***

Medical Elements:
`"HM","PJ1","PJ2","PJ3","PJ4","TPJ1","TPJ2","TPJ3","TPJ4"`

***

Air Elements:
`"AG1","AG2","AG3","AG4","P1","P2","P3","P4","MEV","E1","E2","E3","E4"`

***

Mech Elements:
`"S1","S2","R1","R2","R3","O1","O2","O3"`

***

Support Elements:
`"BS1","BS2","BS3","BS4"`

***

Support Supplies:
`"FUEL1","FUEL2","FUEL3","AMMO1","AMMO2","AMMO3","REPAIR1","REPAIR2","REPAIR3"`

***

Ammo Crates:
`"AC","AC2","AC3"`

***

Ammo and Medical Crates:
`"AMC","AMC2","AMC3"`

***

Heavy Weapons Crates:
`"HM1","HM2","HM3"`

***


## Syntax:
(2 possible options)

***

Call the function by inserting into the unit's init..

`nul = [this,"**enter_marker's_name_here**"] spawn SOR_fnc_markUnits;`

(The default time is 5 secs)

***

Add custom time delay

`nul = [this,"**enter_marker's_name_here**",**time_in_seconds**] spawn SOR_fnc_markUnits;" `

***

Markers can be disabled by a globally executing either at mission start or mid mission.

`MARKERS_OFF = true;`

***
