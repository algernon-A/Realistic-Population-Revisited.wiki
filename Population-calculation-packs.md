Population calculation packs provide the parameters that Realistic Population 2 uses to assign a population (households, workplaces, or students) to a building, once that building's floor area has been calculated (using a [floor calculation pack)](Floor-calculation-packs).

![Population pack options panel screenshot](images/PopPack.png)

### Empty building area
A optional parameter that provides for the option of 'empty space', which represents any building floorspace that is ignored for the purposes of calculating population; this option makes it easier to implement real-world densities according to many publicly-available figures (for example, documents might described area per worker as something along the lines of '350m<sup>2</sup>plus 8.3m<sup>2</sup> per worker').

Any empty area is first subtracted from the calculated area of the first occupied floor.  If there is any empty area left over to allocate (i.e. the specified empty area is greater than the calculated first floor area), the remainder is carried over to deduct from the second occupied floor area (and so on, applying against each floor in order until the required total empty space is allocated).

Set this figure to zero to ignore.

### Area-per-unit calculations
Once the number of floors (and the total area of each floor in square metres) is calculated (and any empty area has been deducted from the total), population is then allocated to that area according to the calculation pack's measure of how much floor area is required for each unit of population (household or worker).  Similarly to floor heights, there are no partial units, so the population per floor will be the largest multiple of the area required per population unit that fits within the total.  For example, if the population per unit is set to 50m<sup>2</sup> and the floor area is 210m<sup>2</sup>, then four population units (total 200m<sup>2</sup>) will be allocated (and the remaining 10m<sup>2</sup> will be ignored).

By default, this allocation of population to floor space is done individually **per floor**.  However, if the option for **multi-floor units** is set, then the population calculation will be done on the **total amount of floor space for the building**, ignoring the per-floor breakdown.