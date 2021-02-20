**This page is for Realistic Population 2, currently in testing.  It does not apply to Realistic Population Revisited versions 1.x**

Realistic Population 2 bases its calculation of realistic population values based on the physical sizes of building models.

To calculate the size of a building, Realistic Population 2 takes the physical building model (NOT the lot size), and divides it into 256 segments (in a 16x16 grid).  For each segment, the maximum building height (in metres) for that segment is recorded, along with the area (in square metres) of that segment.

When calculating the floor area of the building, the number of floors for each segment is calculated separately, based on the recorded segment height and applying the floor height parameters of the active [floor calculation pack](Floor-calculation-packs); the area of the current segment is then added to the total area of that floor (e.g. first, second, third, etc.) for that building.

### Example 1
For simplicity, assume that our example building has only four segments.  Each segment is 64 square metres in size.

Using the building height for each segment and the current calculation pack, segment 1 is calculated to have 3 floors, segments 2 and 3 are calculated to have 2 floors, and segment 4 only one floor.

In this case, the total floor area for this example building will be calculated as follows:
* 1st floor: 256m<sup>2</sup> (4 segments)
* 2nd floor: 192m<sup>2</sup> (3 segments)
* 3rd floor: 64m<sup>2</sup> (1 segment)

### Example 2
![Default calculation pack selection options panel screenshot](images/Segmentation.png)
For this case we will use a 5x4 building grid, with each square being 20m x 20m in size, and each floor will be 3 meters above the previous floor.
Let’s start building floors. For example, looking at three random segments:
* In segment 1, the building is 70m high and covers about half the segment, so it contributes 200m<sup>2</sup> (10m x 20m) to each floor that fits within its height.
* In segment 8, the building is 35m high and covers the full segment, so it contributes 400m<sup>2</sup> (20m x 20m) to the floor that fits within its height.
* Segment 14 is mostly empty and contributes very little to the floors within its height; let’s say only 100m<sup>2</sup> (5m x 20m).

So, at ground level, the area each segment contributes to the floor (schematically, in the 5x4 building grid) in square meters is:
10,20,20,20,20
10,20,20,20,20
10,20,15,5,20
10,20,15,5,20
Summing the above numbers we have that the space of the first floor is 320 square meters.
We then work up to the next floor - this floor is the same size and shape as the first floor, so it too is 320m<sup>2</sup>.  We've now calculated our first two floors, and the total building floorspace so far is 640m<sup>2</sup> (320<sup>2</sup> on each of the first two floors).  This continues for the next 11 floors.

However, when we reach the 12th floor, there is a change - we are now close to the roof of the building for some segments.  For example, Segment 8 is 35m high. We have already allocated 11 floors to it, or a total of 33 metres of allocated height (3 meters per floor x 11 floors).  After this allocation, only 2 meters are left above the previous floor - NOT ENOUGH TO PROVIDE THE NEXT FLOOR!  So, segment 8's floorspace allocation stops at the 11th floor.

In fact, only segments 1, 2, 6, 7, 11, 12, 16 and 17 extend to the 12th floor and beyond.  From now on, the floors are calculated with these numbers:

10,20,0,0,0
10,20,0,0,0
10,20,0,0,0
10,20,0,0,0

To a total of 120 square meters per floor.  After an additional 11 floors are added, the top of these segments is reached (at 70 meters); and that's it for this building.

We have calculated a total of 22 floors for this building, some smaller than others, as you would expect from the building’s shape.
