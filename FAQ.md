# Installation and configuration

## Where do I download this fantastic script ?

Download from the link on the original thread : https://forums.bohemia.net/forums/topic/221659-tactical-combat-link-typex/?tab=comments#comment-3337513

## How do I install T.C.L. TypeX ?
See [Installing and configuring](https://github.com/Arma-TCL-TypeX/TCL-TypeX/wiki/Installing-and-configuring) section.

# Usage

## How do I use T.C.L. TypeX ?

In Eden :
1. Create a player or a group of playable units.
2. Create an enemy unit or a group of enemy units.

That's it !

To use advanced initializion, see [T.C.L. group types](https://github.com/Arma-TCL-TypeX/TCL-TypeX/wiki/TCL-group-types)

## Will T.C.L. A.I. controlled groups fight against other A.I. or players ?

* T.C.L. A.I. will fight against player units and playable (or switchable in Single Player game mode) units. In this case, T.C.L. will use all features.
* T.C.L. A.I. will fight against other T.C.L. A.I. controlled groups using T.C.L. most features. This can be disabled in the `TCL_System.sqf` settings. 
```sqf
// T.C.L. Combat System: ( Initialize )
    // ﻿------------------------------------------------------------
    // Choose ( False ) to initialize the A.I. combat system for player(s) and playableUnit(s) only.
    // True / False, default is True
      // TCL_System set [2, Tru﻿e];
```
On A.I. vs A.I. T.C.L. system, "A.I. react to weapon fire" and "A.I. react to suppressive fire" features are not used, for performance reasons. 

## How to exclude a group from T.C.L. control ?

* Create a trigger,
* In its text field, insert `TCL_Disabled`,
* Synchronize any unit of the group you want to exclude with the trigger.

# Could T.C.L. be used with other AI mods like ASR or VCOM AI ?

snkman said : *"So far I did not try any combination with other none official AddOns / Mods to prevent any kind of conflict."*

But to go further, see those posts :

* https://forums.bohemia.net/forums/topic/221659-tactical-combat-link-typex/?do=findComment&comment=3338619
* https://forums.bohemia.net/forums/topic/221659-tactical-combat-link-typex/?page=2&tab=comments#comment-3337878
* https://forums.bohemia.net/forums/topic/221659-tactical-combat-link-typex/?do=findComment&comment=3338408
* https://forums.bohemia.net/forums/topic/221659-tactical-combat-link-typex/?do=findComment&comment=3338418

# Problems

## My units don't use empty static weapons. Why ?

A.I. group needs at least 3 alive unit(s) and need to be within 100 meters to the static weapon

(source : https://forums.bohemia.net/forums/topic/221659-tactical-combat-link-typex/?do=findComment&comment=3340242)

