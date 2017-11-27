# 160th SOR Mission Making Guidelines

## Official Mission Guidelines

_From the official Mission Rules – “Missions must be fun, no laborious task”_

### Operation Order
If you wish to make operations for SOR, you must take on the responsibility of creating the briefing by the end of the preceding mission, as this is when the sign up for the mission is posted. This must include a briefing on enemy composition, disposition, and intent, as well as taskings and information for Havoc. 
**Requires:**
* Operation Name
* Environment (Map)
* Situation (A.K.A Background)
* Mission (Our tasking)
* Enemy threat levels (AA, Armour, Strength, etc)
* Additional notes (AO map, special occurrences/priorities etc)

### Framework
The official Framework must be used. This is available here: [Latest Framework Release](https://github.com/scooby78/160thSOR/releases/latest).
Use of the official framework is non-negotiable. It is required for misions to function.

Modifying the framework is allowed, as is porting the framework to another map, with the following conditions, which must be followed as Air and Armour rely on the stability of the framework to do their job. 

**Compositions are available in the framework release file to aid building on new maps.**
* All marker variable names preserved - take care with the respawn marker, and vehicle repair markers as some have more than one function
* Marker locations correct. The respawn marker is required for gear selection, so place it where infantry spawns. Please also make sure Blacksmith and Medevac markers are correct, this is often forgotten.
* All required assets able to be accessed, I.e helicopters have adequate room to take off, vehicles can be driven out easily. See [Base Starts](#base-starts) for more details on assets.
* Description.ext included - this is required for the mission to function. You are also required to fill in the mission name, and other informational fields.
* Additional equipment for the mission is placed in boxes.

### Base Starts
All regiments must start in the same location unless approved by battalion leads.
If structures are placed to build a base, they must be appropriately set up, as follows:
* All non-interactive static objects (i.e barriers, walls, buildings with no opening doors):
    - Simple object
* Buildings with doors: 
    - Simulation Disabled
* Non-enterable vehicles:
    - locked, and simulation disabled.

### Operational Regiments
When making a mission for Wednesday Official Operations you should include all regiments. Missions must also be designed so that the different regiments are required to cooperate and work in concert with each other.

You may exclude regiments with the explicit permission of the regiment leads as long as;
* it has been discussed and approved with the Head of Operations; _**and**_
* it has been discussed and approved by each battalion leader involved; _**and**_
* it does not occur on a regular basis.

### Assets/Supplies
You may delete or add vehicle assets to the framework for a specific mission; however, you must allow the appropriated numbers and types to achieve the mission. Added assets should be from the 160th SOR mod. 

### Scripts and Functions
**No unauthorised scripts.**
No exceptions. Any additional script must be cleared with the head of missions. This has led to abandoned missions and rank stripping in the past.

[Authorised 160th SOR functions can be seen here](https://github.com/scooby78/160thSOR/wiki)

### Night Missions

Night missions can be used provided the following;
* No cloud cover
* Change the date to June 10th, 2035 as it is a full moon.
* The gear selector is configured to allow NVG selection. (The block NVG module should be deleted from the framework)


### Weather
Changes in weather can be used provided the following;
- Mission is within daylight hours. 
- Limited fog as it can drop server/player FPS
- Light rain maximum to prevent FPS drop. 

### Enemy Indirect Fire Support
(Artillery and Mortars)
Never allow Enemy IDF to fire independently. You can place the units on the mission but Zeus must control their fire to prevent extremely high casualties. 

### Map markers
* Highlight the Area of Operation
* Place down a Frontline if required
* Keep writings short so to keep map clear.
If these are not followed, it increases the difficulty for players to operate and communicate effectively.


### Mission balance
When designing a mission avoid focusing on one element/unit of 160th SOR, balance the risk and reward for all participants.

### AI Count
The performance of the server is of absolute importance for mission stability and strict AI counts must be adhered to.

**The absolute upper limit of AI is 200 at once.**

**There is no limit to how many AI units are used over the entire span of a mission.**

By gauging off the mission sign up an estimate of the AI count can be ascertained from the following:
* 	With 40 - 50 players suspected of joining, limit AI to 150 at once.
* 	With 51 or more players suspected of joining, limit AI to 100 at once.
* 	This is a joint Operations lead, mission maker and Zeus responsibility.
* 	Excessive AI units, if detected after mission start, must be removed by Zeus.


### Spawning AI
When adding enemy units with Zeus they must be of the right faction, out of sight of most players, come from the right direction and not be spawned in previously cleared areas.  

With the addition of the Building populator and AI patrol spawner functions makers can afford to begin a mission with a very low AI count thus allowing for higher performing missions without any extra need to micro manage an entire battlefield.  This is the recommended way to spawn new AI to the battle field.  (This is still WIP)

**Note:** With the new addition of performance throttling for 160th spawn scripts, this problem can largely be managed automatically as spawn frequency will react to how the server is performing in real-time.

### Remote Controlling AI
Mission makers are not to remote control AI.
Exceptions include:
* If the AI will perform immersion breaking manoeuvres.
* If the AI must be stopped from attacking e.g Uncontrolled artillery pieces.
* If a storyline or immersive action is required.
* It is to avoid using a script or global code to perform the same animation.

Any unnecessary interference in the mission or inappropriate conduct toward players can be considered a breach of mission making rules.

### Working with Command
Mission makers / Godfather have the authority to give direct orders only in exceptional circumstances and are not to intervene in the Command flow of a mission unless it is for the following:
* it is to clarify on Op order tasks or reasonable enemy intel requests.
* it is to point players to mission required LZ’s.
* it is absolutely necessary for the mission flow.
* it is due to time constraints (2100 AEST finish).  

Any unnecessary interference in the mission or inappropriate conduct toward command can be considered a breach of mission making rules.

### Teleporting Players
Teleporting units is only permitted when a member has disconnected or died due to glitches.

### Missionmaker Ranks

* Green lightning bolt - Mission Support:
    * Complete Godfather Training + Friday Night Zeus Op
    * Can play as godfather on a Sunday mission, supervised by a gold mission maker.

* Silver lightning bolt - Mission Maker:
    * Complete 3 successful Sunday missions
    * Can play as godfather independently on a Sunday Mission
    * Can play as godfather on a Wednesday mission, but must be supervised by a gold mission maker.

* Gold lightning bolt - Senior Mission Maker:
    * Apponted by Head of Missions according to documented criteria
    * Gold Mission makers are expected to know and follow all mission making rules and guide junior mission makers.
    * Wednesday missions should always be checked by one other Senior Mission Maker for redundancy's sake.

* Any mission makers disregarding the rules above could have their mission making level reduced.
* Supervision includes checking the mission file thoroughly to ensure compliance with 160th rules
