**This page is for Realistic Population 2, currently in testing.  It does not apply to Realistic Population Revisited versions 1.x**

When determining the population of a building, Realistic Population 2 first [calculates the shape and size](Building-size-and-floorspace-calculations) of the building.  It then converts this information into population data using a calculation pack (if no pack has been specified for a given building, a [default pack](Default-calculation-packs) will be used).

A calculation pack is a collection of values that tell Realistic Population 2 how to convert the building's size into population.  This is done in two steps, using figures provided by the calculation pack:
1. The building's shape is converted into **floor area**, by using the **floor height data** provided by the calculation pack.
1. The floor area is then converted into a **population** figure, by using the **floorspace-per-unit** (household or worker) data provided by the calculation pack. 

Realistic Population 2 comes with a number of inbuilt calculation packs.  Additional calculation packs can be created and edited through the mod's options panel.  The [default calculation pack](Default-calculation-packs) for each service type can also be set in the options panel, and specific calculation packs can also be assigned to each different building asset through the building settings editor.

In addition to the new-style calculation packs, a [Legacy option](Legacy-calculations) is also available.  This option enables calculations according to the method used by Whitefang Greytail's original Realistic Population and Consumption mod and versions 1.x of Realistic Population Revisited.

A calculation pack can only be applied to one particular service (Residential/Industrial/Commercial/Office/School), due to the different nature of these services.  This means that if you create a calculation pack for, say, Commercial, you won't be able to apply it to your factories (and vice-versa).  However, you can easily use the options panel to create a duplicate of an existing pack and change the service (so although you do need to create another pack, you won't need to re-enter all your figures).

For clarity, this document (and the mod generally) use the American style of floor counting, commencing with the first floor (where British English 'ground floor' is equal to American 'first floor').

### Floor height calculations
A calculation pack provides four figures that are used to calculate floor space:
1. **First floor minimum**: This is the *minimum* height that a building section must be to be counted as having at least one floor; any section of the building with a height below this value will *not* be counted as part of the building for the purposes of determining population.  This is typically used to exclude outdoor areas such as pavement, carparks, or balconies that might be part of the building model but should not be counted as internal floor area.  Conversely, it could also be used to *include* such areas for specific cases (e.g. for an outdoor entertainment area).
1. **First floor extra height**: Once a building section has been determined to include at least one floor (i.e. by being higher than the set first floor minimum), Realistic Population then extends the height of the first floor up to the maximum additional height specified here.  This is used to accommodate buildings with high first floors, such as lobbies or warehouse bays.  To fix first-floor heights to a specific value, set the first floor minimum to the desired value and set the first floor maximum to zero.
1.  **Floor height**: This is the height for each additional floor above the first.  Realistic Population 2 will add an extra floor to each building segment for each multiple of this height above the first floor; there are no partial floors.
1.  **Ignore first floor**: This figure tells Realistic Population 2 if the first floor should not be counted for the purposes of determining building population; for example, for lobbies of residential or office buildings where all the apartments or offices are above the first floor.

### Floor height example
A building section has a height of 14.5 metres.  First floor minimum is set to 3 metres, first floor maximum to five metres, and floor height to 3 metres.
The mod first looks at the first floor minimum height: the height of this building section (13m) is greater than the minimum (3m), so a first floor is added to this section.  The mod then extends this first floor up to the set maximum height (5m), and sees if there is enough space left over for a second floor (an additional 3m is required for this).  The building is tall enough for this, so a second floor is created (we're now up to 8m of allocated building height).  The mod then checks for a third floor (another 3m), and again there is still available space, so a third floor is created (now up to 11m).  The mod then checks for a fourth floor - although there is still space (2m) left over from allocating up to the third floor, there isn't enough building height remaining (we need at least 3m to add another floor), so the number of floors for this building segment is left at three.  The mod then adds the area of this building section to each floor and moves on to the next section.

### Empty building area
An additional parameter in each calculation pack provides for the option of 'empty space', which represents any building floorspace that is ignored for the purposes of calculating population; this option makes it easier to implement real-world densities according to many publicly-available figures (for example, documents might described area per worker as something along the lines of '350m<sup>2</sup>plus 8.3m<sup>2</sup> per worker').

Any empty area is first subtracted from the calculated area of the first occupied floor.  If there is any empty area left over to allocate (i.e. the specified empty area is greater than the calculated first floor area), the remainder is carried over to deduct from the second occupied floor area (and so on, applying against each floor in order until the required total empty space is allocated).

Set this figure to zero to ignore.

### Area-per-unit calculations
Once the number of floors (and the total area of each floor in square metres) is calculated (and any empty area has been deducted from the total), population is then allocated to that area according to the calculation pack's measure of how much floor area is required for each unit of population (household or worker).  Similarly to floor heights, there are no partial units, so the population per floor will be the largest multiple of the area required per population unit that fits within the total.  For example, if the population per unit is set to 50m<sup>2</sup> and the floor area is 210m<sup>2</sup>, then four population units (total 200m<sup>2</sup>) will be allocated (and the remaining 10m<sup>2</sup> will be ignored).

By default, this allocation of population to floor space is done individually **per floor**.  However, if the option for **multi-floor units** is set, then the population calculation will be done on the *total amount of floor space for the building**, ignoring the per-floor breakdown.