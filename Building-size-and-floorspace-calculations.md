**This page is for Realistic Population 2, currently in testing.  It does not apply to Realistic Population Revisited versions 1.x**

Realistic Population 2 bases its calculation of realistic population values based on the physical sizes of building models.

To calculate the size of a building, Realistic Population 2 takes the physical building model (NOT the lot size), and divides it into 256 segments (in a 16x16 grid).  For each segment, the maximum building height (in metres) for that segment is recorded, along with the area (in square metres) of that segment.

When calculating the floor area of the building, the number of floors for each segment is calculated separately, based on the recorded segment height and applying the floor height parameters of the active [floor calculation pack](Floor-calculation-packs); the area of the current segment is then added to the total area of that floor (e.g. first, second, third, etc.) for that building.

### Example
For simplicity, assume that our example building has only four segments.  Each segment is 64 square metres in size.

Using the building height for each segment and the current calculation pack, segment 1 is calculated to have 3 floors, segments 2 and 3 are calculated to have 2 floors, and segment 4 only one floor.

In this case, the total floor area for this example building will be calculated as follows:
* 1st floor: 256m<sup>2</sup> (4 segments)
* 2nd floor: 192m<sup>2</sup> (3 segments)
* 3rd floor: 64m<sup>2</sup> (1 segment)