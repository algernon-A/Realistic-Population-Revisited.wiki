So, your suburbs are growing nicely, with the mod's default setting of one household per building:
![Suburbia](https://steamuserimages-a.akamaihd.net/ugc/1597044073912655560/FFC67D073375C4395B5E870E0983259208B84797/)

But let's say that you have a nice low-density residential building model for your city that could do with more than one household per building, like this one:

![Cleveland Double by EvametryE](https://steamuserimages-a.akamaihd.net/ugc/1648839813995557188/EF409C37BF0F60138A49ABD07884AF9AB834F452/)

In this case, a Cleveland Double - a building that fits two families (one upstairs and one downstairs).

But you load your city, place/grow the building, and see this:
![Single household](images/ResLowInfoPanel.png)

The Cleveland Double only has one houshold.  That's Realistic Population 2's default settings at work; **by default, all low-residential housing will have only one household per building**.  That's all well and good for detached suburban housing, but what about our Cleveland Double?  It should have *two* households, not one!

Fortunately, Realistic Population 2 has a setting that does exactly that - the **"Duplex" calculation pack** will assign *two* households to each low-density residential building.  Great, let's use that - but we don't want to change the settings for other residential buildings (we're still quite happy with our detached suburban paradise/wasteland, thank you very much).  So, how can we apply it to these Cleveland Doubles, while leaving all our other residential buildings untouched?

What we need to do here is **change the calculation pack** for the Cleveland Double.  To do this, we need to bring up the Realistic Population 2 building settings for that building.  Find the a copy of this building on the map and click on it to bring up the **building information panel**.  On the right of the panel you'll see a **button labelled "Realistic Population"** - press this to enter the settings panel for that building:

![Realistic population button](images/InfoPanelButton.png)

(Another way to get to the building settings is to press the Realistic Population 2 editor keycode (by default, it's **Alt-E**) and then select the building from the list on the left).

Either way, you should now seethe Realistic Population 2 building settings panel with the correct building selected:

![Cleveland double building selected](images/SettingsClevelandDouble.png)

If we look to the right of the settings panel, here we can see the calculations the mod is using for this building.  Above this is the "**Population density" dropdown menu**, which contains all the available calculation packs for this category of building (in this case, Residential).

![Population pack selection menu](images/PopPackMenu.png)

**Change this selection to "Duplexes"**.  Note that when you do so, the calculations in the panel below change to reflect the selection.  In this case, the calculations are set to two households per building:
![Duplex calculations](images/DuplexPop.png)

Note that at this point, the new settings have not been saved.  This is to allow you to preview calculations without having them affect your city until you're ready to apply the new calculations.

To apply the new calculations, simply press "**Save and apply**":

![Save and apply](images/PackSAA.png)

And there we go!  Our Cleveland Doubles will now have two households per building, not just one.

It's a good idea to **save your game at this point** to make sure that the existing buildings on the map are saved with the new population figures.  If you exit without saving, all your existing Cleveland Doubles will retain the old number of households when you reload (household counts are **NOT** automatically reset on load, as a safety mechanism).  If this happens, simply bring up the Realistic Population 2 building settings for that building (as above) and press 'Save and apply' again; this will update all the existing instances of that building to the new settings.  Again, make sure you **save your game at this point** to keep those new settings, otherwise you're back to square one!


