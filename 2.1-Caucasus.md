### Mission Narrative

Blah blah blah

Map orientation: South at the top corner, north at the bottom corner.

---
Configuration for the **SINGLE PLAYER** _Caucasus_ mission
### Players
- Plr 1; (MP:Germans - ignore, because this is not a multi-player mission) - **Player** controlled
    - Name: Player
    - Color: Green
    - Country: Germans
    - Team: #1
    - Direction of off-map airfield: aircraft appear from the _bottom right_ edge of the map diamond, which is the NW taking the map orientation into account.
- Plr 2; (MP:Japanese - ignore, because this is not a multi-player mission) - **Computer** controlled
    - Name: Enemy
    - Color: Red
    - Country: Russians
    - Team: #2
    - Direction of off-map airfield: aircraft appear from the _top right_ edge of the map diamond, which is the SW taking the map orientation into account. There is an on-map airfield at this edge of the map.
- Plr 3; NOT USED
- Plr 4; NOT USED

### Objectives

### Groups
Grp|Plr   |Init Loc|Total|Reinforce?|AI Behavior        |Opt1             |Opt2         |Opt3         |Opt4|Opt5
---|---   |---     |---  |---       |---             |---              |---          |---          |--- |---
Z0 |Player| 00     |0000 |automatic |Infantry - Guard| Spread Randomly | If friendly | If no enemy |    |  
Z1 |Enemy | 00     |0000 |no        |Infantry - Guard| Spread Randomly | If friendly | If no enemy |    |  

### Automatic Reinforcements
Grp|At most once in|If lost at least|At least once in|Gate|To target|delay|HP |XP |Ammo|Morale
---|---            |---             |---             |--- |---      |---     |---|---|---|---
Z0 |00:00:00       |0000            |00:00:00        |Z9  |00       |00:00:00|000|000|000|000

### Reinforcements
### Scripts
### Messages
### Locations
### Markers
