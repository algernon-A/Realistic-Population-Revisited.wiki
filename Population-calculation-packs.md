Population calculation packs provide the parameters that Realistic Population 2 uses to assign a population (households, workplaces, or students) to a building, once that building's floor area has been calculated (using a [floor calculation pack)](Floor-calculation-packs).

![Population pack options panel screenshot](images/PopPack.png)

### Empty building area (fixed and/or %)
Two optional parameters that provide for 'empty space', which represents any building floorspace that is ignored for the purposes of calculating population.  This option makes it easier to implement real-world densities according to many publicly-available figures (for example, documents might describe the area per worker as something along the lines of '350m<sup>2</sup> plus 8.3m<sup>2</sup> per worker', or 'NFA is 60% of GFA').

Any empty area is first subtracted from the calculated area of the first occupied floor.  If there is any empty area left over to allocate (i.e. the specified empty area is greater than the calculated first floor area), the remainder is carried over to deduct from the second occupied floor area (and so on, applying against each floor in order until the required total empty space is allocated).

**NOTE**: If both figures are provided, then the percentage reduction will be applied *first* (so the percentage figure will always relate to the total gross floor area).

Set either (or both) figures to zero to ignore.

### Area-per-unit calculations
This is the area required for each unit (worker or household), after any empty space has been deducted.  There are no partial units (so for example, if an area calculation allows for 3.9 units, only 3 will be provided).

**Example**: if the population per unit is set to 50m<sup>2</sup> and the floor area is 210m<sup>2</sup>, then four population units (total 200m<sup>2</sup>) will be allocated (and the remaining 10m<sup>2</sup> will be ignored).

By default, this allocation of population to floor space is done individually **per floor**.  However, if the option for **multi-floor units** is set, then the population calculation will be done on the **total amount of floor space for the building**, ignoring the per-floor breakdown.  This is usually best reserved for buildings with comparatively large per-unit area requirements relative to their footprint.


### Fixed population

![Population pack fixed population options panel screenshot](images/PopPackFixed.png)

Selecting this option will ignore all area-based calculations, and allow you to specify a single, absolute, figure for all buildings of that type (enter that figure in the 'Units' column).  This is used by default to assign a single household to all low-density residential housing, by using a fixed population of 1.

