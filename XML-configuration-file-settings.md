This page describes the settings in the WG_RealisticCity.xml file and what they do. Any of these settings can be changed in your favourite XML or text editor.

The game will auto-generate a replacement settings file (with the mod default settings) if this file is missing or damaged. If you want to reset to the defaults, simply delete the file.

# Population
Firstly, the total floor space for a building (approximately shown as the scaffolding during construction) is calculated as:
* floor space = (building width) x (building length) x (floor(building height divided by level_height) plus ground_mult)

* calc set to "plot" changes the floor space calculation to ...
floor space = (width in cells) x (length in cells) x 64 (each cell is 8m by 8m) x (floor(building height divided by level_height) plus ground_mult)

* - The number of households in a residential buildings is calculated as: 
number of household = floor space / (space_pp x 5)

Then the minimum of 2, 90% of the number of floors calculated or the above number is taken for high density, or a minimum of 1 for low density

* The total number of workers for a building of employment.
total number of workers = floor space / space_pp

* ground_mult is to add a constant number of floors (on top of the calculation involving level_height) to a building type. This is valid only for non residential buildings.

* strictCapacity at the population root node enables forcing people out of their homes or workplaces if the building volume is reduced after levelling up. Default is true.

Attempts to set space_pp or level_height to 0, or negative numbers will cause them to be set to 100 and 10 respectively. Setting ground_mult to less than 0 will result in a value of 0 being used.

Employment (workers) are then broken down proportionally by education level.
lvl_0, lvl_1, lvl_2 and lvl_3 (uneducated, educated, well educated, highly educated)

Override households
The child elements of bonusHouseHold contain the name of the asset and the value of the override. This override will always set the total number of households to this value. An example is below.

<meshName value="1">asset name</meshName>

To find out the mesh name of a building, you can either use the developerUI, or use Building Themes and open up it's XML file after activating the assets and exit from a city.


printResNames - This option is to add buildings not in the bonus segment with a value of 0
mergeResNames - Setting this option to true will enable all future bonus household updates. It will not over ride any user added buildings.

Override workers
Same as override households.

What these values would affect
Traffic (especially commercial buildings where large buildings will draw more people towards it)
Demand (via population numbers. But no detrimental effect)

What these values should not affect
Production (except for offices)

Consumption

The power, water, sewage, garbage and wealth (income) values in the XML are multiplied by the number of households, or production units for the building.

Wealth will affect how much income will be received from those buildings. This value is supplemented by the land value of the building.

I do not anticipate any other flow on effects than what is obvious. 

Visitors
The value of visitors is for commercial only and is measured in one hundredths of a person per land cell.

What these values would affect
Customer count for a building and the pull of customers to the shops. 

Production

The value of production for industry is measured in one hundredths of a production unit per land cell. This will affect extraction and deleption of non renewable resources, where the default value of the game is 100.

For offices, this is the number of employees required to make one production unit.

What these values would affect
Depletion of non renewable resources (oil, ore)
Comsumption values for the building producing resources (all except commercial)

Pollution

The noise and ground values in the XML are multiplied by the number of households, or production units for the building.

Residential and commercial do not have ground pollution.

I do not anticipate any other flow on effects than what is obvious. 