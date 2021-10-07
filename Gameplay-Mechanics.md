
# Gathering Mechanics

**THIS IS A WORK IN PROGRESS!!!**

**This page will be more and more completed as development goes on. So potentially more gameplay elements will be affected by gathering, but they aren't known yet!**

## Gavania Prequel Trilogy:

### Mages of Gavania:

Mages of Gavania is the only game that has the full mechanics of Gathering, while the other 2 games do stuff differently.

WARNING: May contain advanced headaches, if you aren't big brain later down the wiki.

Gathering is a mechanic in the trilogy, and all types of gathering
	(Mining, Logging, Fishing, etc.) are all based on the Gathering social stat.

Resources can be gathered from Resource Nodes. This can be anything from fishing spots,
piles of rock to mine into, or trees to chop down. These resource nodes are reset every in-game day.

The higher your Gathering level, the more resources that can be gathered from
the same gathering node, and the more different types of resources that can be found
from the same gathering nodes, as well as being able to harvest higher leveled Resource Nodes.

On interacting with a Gathering Node, distinct sound effects play for about 2.5 seconds before the
Resource Node breaks, and the resources from it are gathered. When the Resource Node breaks,
the game rolls for what resource pool to take from based on Gathering Level,
Protag's Dice Stat, and Karma Social stat level. After this is done, Gathering XP is gained.
The amount of XP gained for the Gathering social stat depends on what was interacted with.
XP gained is only based on the specific node interacted with and never changes.
For example, interacting with a Stone Pile will always result in 3 XP and logging a tree
will always result in 2 XP, regardless of what loot comes out of it. 

Gathering xp requirement for each level is linear. Base xp requirement is 6, and increases by
6 on each level up.
Going from level 1 to level 2 requires 6 xp, going from level 2 to level 3 requires 12 xp, etc.

1 -> 2 = 6 XP Required,

2 -> 3 = 12 XP Required,

3 -> 4 = 18 XP Required,

4 -> 5 = 24 XP Required, etc.


Gathering Social Stat has no upper limit cap to level.

Gathering Nodes have separate Pools to draw from, based on the roll number given.
Each Resource Node type has their own pool. For example, Stone Pile has a completely different
pool of items to roll compared to an Iron Ore Pile or a Tree or a Fishing Spot.
The amount of pools varies per node, with each having a cap to where having a high enough gathering roll
only rolls the best pool of that node type. Lower tier pools roll you fewer and more basic materials where
as higher tier pools roll you more resources, as well as more advanced resources. Rolls never fail, so you
will always gain resources regardless of your Gathering level.

Gathering Nodes calculates using the below formula. Karma related calculations
are ignored if Karma is below 1.
 
Exact formula listed below, step by step, with explanation in English below that:

Gathering Roll Number =
(GatheringNumb(Math.rand(1..70)) + GatheringPermBonus + GatheringTempBonus + GatheringLevel)
	+(GatheringMainCharDiceBonus / GatheringDiceDivideBy)
	+(GatheringKarmaBonus / GatheringKarmaDivideBy)

-Base value, randomly generated from 1 to 70. This value ultimately determines what pool is rolled.
	GatheringNumb Rand 1...70

-Perm stat boost bonus calc. This could be increased from books or something.
	GatheringNumb + GatheringPermBonus

-Temp stat boost bonus calc. This could be increased from potions or something.
	GatheringNumb + GatheringTempBonus

-Gathering Level stat boost bonus calc. Growth from leveling the Gathering Stat.
	GatheringNumb + GatheringLevel


From here, if for whatever reason GatheringNumb calculates below 0, it will be set to 1.

-Dice Bonus, divided by the hard coded variable; of which is 10. Basically add 10% of the Dice Stat.
	(GatheringMainCharDiceBonus / GatheringDiceDivideBy)

-Karma Bonus, divided by the hard coded variable; of which is 10. Basically add 10% of the Karma Level.
	(GatheringKarmaBonus / GatheringKarmaDivideBy)

Because of constant fluctuating variables, there is no real examples of your odds are of getting a specific pool. The only thing that is certain is the odds of getting fewer and worst materials is high at low gathering levels, low dice, and low karma... where as the odds of getting more, and better materials are higher with higher gathering levels, higher dice, and higher karma. Instead, the Gathering Nodes list below will show which pool tier is needed to be drawn for the material to be obtained, down to the specific value. To find your min and max roll gathering number, take the formula, plug in your stats with 1 base roll used for your minimum, and 70 base roll for your maximum. 

The Trilogy comes with an app to calculate your roll value built into the main game, but in October 7th 2021, a web version was uploaded to [Indiexpo.net](https://www.indiexpo.net/en/games/gavania-trilogy-res-calc), and this version was made by Zicerite himself.

Gathering Nodes:

** Tree:
* 	Min Gathering Level Req: 1
* 	XP Gained: 2
* 	Pools: ???
* 	Potential Resources: Wood, Bio Crystal
* 	Locations: Nearly everywhere.

** Stone Pile:
* 	Min Gathering Level Req: 1
* 	XP Gained: 2
* 	Pools: ???
* 	Potential Resources: Stone, Iron Ore, Raw Generic Gemstone, Terra Crystal
* 	Locations: All rocky areas. (Tallside Mountain, Any Cave, etc.)

** Iron Vein:
* 	Min Gathering Level Req: 1
* 	XP Gained: 3
* 	Pools: ???
* 	Potential Resources: Stone, Iron Ore, Raw Generic Gemstone, Terra Crystal, Metallic Crystal
* 	Locations: Most rocky areas. (Tallside Mountain, Most Cave, etc.)

** Mossy Stone Pile:
* 	Min Gathering Level Req: 1
* 	XP Gained: 4
* 	Pools: ???
* 	Potential Resources: Stone, Raw Generic Gemstone, Terra Crystal, Aqueous Crystal, Bio Crystal
* 	Locations: Soggy caves, and marsh like areas.
