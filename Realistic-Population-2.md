Realistic Population 2 is the latest generation of the series of mods that began with Kundnan's PopBalanceMod, though Whitefang Greytail's Realistic Population and Consumption mod, to Realistic Population Revisited.  Specifically, Realistic Population 2 is the 2.0 branch of Realistic Population Revisited.

### Key new features
* A new algorithm that **[more realistically calculates the true sizes of buildings and the amount of realistic floorspace for that building](Building-size-and-floorspace-calculations)** and determines the population (households or workplaces, as appropriate) based on (configurable) real-world values.
* Modifiable **[calculation packs](Calculation-packs)**, settable for each building prefab (and with [customizable default selections](Default-calculation-packs)), which apply calculations for different classes of building.  So, for example, you can easily change an industrial building's workplace calculations from 'light industry' to 'heavy factory' to 'high-bay warehousing' simply by changing a single drop-down menu selection.
* Optional calculations for **[realistic school capacities](School-options)** based on building size, again based on (configurable) real-world values.
* Configurable [sales rates for commercial buildings](Commercial-sales-options), and production rates for [offices](Office-production-settings) and [industry](Industrial-production-settings) buildings.
* Configurable **[crime rates](Crime-options)**.
* **Pollution**, **noise**, **mail**, and **industrial/office production** values are also now [all customizable](Consumption-and-production).
* The [legacy calculation method](Legacy-calculations) is still available for backwards-compatibility.

### Notes for new users
* If you're coming from the vanilla game, you might see some [different demand patterns](https://github.com/algernon-A/Realistic-Population-Revisited/wiki/Impacts-on-demand) than you're used to.

### Applying to an existing game
Due to the significant changes to the base game, this mod is best used for **new games only**. You _can _use it on an existing game, but be warned that it will significantly affect the balance of your city - most likely you'll see significant abandonment of factories, shops and offices (due to their more realistic job numbers), your transport infrastructure may be overloaded in high-density areas, and you may have land value issues. Your city can be rebalanced with appropriate zoning and transportation adjustments - exactly what's needed will depend on your specific city and playstyle, but a common thread is that you'll most likely need to demolish commercial, office and industrial buildings, and build more residential buildings.

### Using vanilla game unlocking progression
This mod is best used alongside the 'unlock all' game option to allow a more natural and realistic progression of city development.

It is certainly possible to use this mod with the vanilla game's unlocking progression, but there are some issues you need to be aware of due to the 'game tutorial' focus of this progression (as opposed to a focus on realism).  In particular, you may need to carefully manage your use of space through the early stages, as the average city density when starting out with this mod will be lower than in the base game and the game's pace of unlocking new areas does not match up with this.  It's still quite possible to work within these restrictions (even without the assistance of other mods) - simple techniques such as zoning residential blocks in small indivdidual parcels (e.g. 1x4, 2x4) to force the growth of smaller-footprint yards (instead of larger 3x4 and 4x4 buildings that take up much more space) can help (and also makes for development and growth patterns that better mimic the history of many real-life cities).  If you're using the Building Themes mod, custom building themes can also be used to limit early building yard size without the need for manual intervention. 

You'll probably also want to hold off zoning much high-density until after you've got some decent transportation infrastructure in place (typically unlocked later in the game than the high-density zoning itself).

### Quick How-To guides
* HOW TO (and an example of why you would want to) [change calculation packs for individual building prefabs](HOW-TO---change-calculation-packs-for-individual-building-prefabs)
* HOW TO (and an example of why you would want to) [create a manual population override for individual building prefabs](HOW-TO-create-a-manual-population-override-for-individual-building-prefabs)

### Modding info
* This mod uses [Harmony 2.0](https://github.com/pardeike/Harmony) (via boformer's [CitiesHarmony](https://github.com/boformer/CitiesHarmony)) to apply multiple Harmony patches.  Refer to the mod's source for more information.

