Floor calculation packs provide the parameters that Realistic Population 2 uses to calculate the floorspace of a building prior to calculating its population (households, workplaces, or students) using a [population calculation pack](Population-calculation-packs).

![Floor pack options panel screenshot](images/FloorPack.png)

### Floor height calculations
A floor calculation pack provides four figures that are used to calculate floor space:
1.  **Floor height**: This is the basic height for each floor.  Realistic Population 2 will add an extra floor to each building segment for each multiple of this height above the first floor; there are no partial floors.
1. **First floor minimum**: This is the *minimum* height that a building section must be to be counted as having at least one floor; any section of the building with a height below this value will *not* be counted as part of the building for the purposes of determining population.  This is typically used to exclude outdoor areas such as pavement, carparks, or balconies that might be part of the building model but should not be counted as internal floor area.  Conversely, it could also be used to *include* such areas for specific cases (e.g. for an outdoor entertainment area).
1. **First floor extra height**: Once a building section has been determined to include at least one floor (i.e. by being higher than the set first floor minimum), Realistic Population then extends the height of the first floor up to the maximum additional height specified here.  This is used to accommodate buildings with high first floors, such as lobbies or warehouse bays.  To fix first-floor heights to a specific value, set the first floor minimum to the desired value and set the first floor maximum to zero.
1.  **Ignore first floor**: This figure tells Realistic Population 2 if the first floor should not be counted for the purposes of determining building population; for example, for lobbies of residential or office buildings where all the apartments or offices are above the first floor.

### Floor height example
A building section has a height of 14.5 metres.  First floor minimum is set to 3 metres, first floor maximum to five metres, and floor height to 3 metres.
1. The mod first looks at the first floor minimum height: the height of this building section (13m) is greater than the minimum (3m), so a first floor is added to this section.
1. The mod then sees that there's enough space to extend this first floor up to the set maximum height (5m), so it does so.
1. Next, the mod checks if there is enough space left over for a second floor (an additional 3m is required for this).  The building is tall enough for this, so a second floor is created (we're now up to 8m of allocated building height).
1. The mod then checks for a third floor (another 3m), and again there is still available space, so a third floor is created (now up to 11m).
1. The mod then checks for a fourth floor - although there is still space (2m) left over from allocating up to the third floor, there isn't enough building height remaining (we need at least 3m to add another floor), so the number of floors for this building segment is left at three.

The mod then adds the area of this building section to each floor and moves on to the next section.