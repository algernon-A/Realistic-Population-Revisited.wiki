So, your suburbs are growing nicely, with the mod's default setting of one household per building:
![Suburbia](https://steamuserimages-a.akamaihd.net/ugc/1597044073912655560/FFC67D073375C4395B5E870E0983259208B84797/)

Let's say that you have a nice low-density residential building model for your city, like this one:

![Cleveland Double by EvametryE](https://steamuserimages-a.akamaihd.net/ugc/1648839813995557188/EF409C37BF0F60138A49ABD07884AF9AB834F452/)

In this case, a Cleveland Double - a building that fits two families (one upstairs and one downstairs).

But, you load your city and see this:

The Cleveland Double only has one houshold.  That's Realistic Population 2's default settings at work; by default, all low-residential housing will be treated as having only one household per building.  That's all well and good for detached suburban housing, but what about our Cleveland Double?  It should have *two* households, not one!

Fortunately, Realistic Population 2 has a setting that does exactly that - the "Duplex" calculation pack will assign *two* households to each low-density residential building.  Great - let's use that!  But we don't want to change the settings for other residential buildings.  So, how can we apply it to these Cleveland Doubles, while leaving all our other residential buildings untouched?

What we need to do here is change the default calculation pack for the Cleveland Double.  To do this, we need to bring up the Realistic Population 2 building settings for that building.  Find the a copy of this building on the map and click on it to bring up the building information panel.  On the right of the panel you'll see a button labelled "Realistic Population" - press this to enter the settings panel for that building.

(Another way to get to the building settings is to press the Realistic Population 2 editor keycode (by default, it's Alt-E) and then select the building from the list on the left).

If we look to the right of the settings panel, here we can see the calculations the mod is using for this building.  Above this is the "Population density" dropdown menu, which contains all the available calculation packs for this category of building (in this case, Residential).  All we need to do is change this selection to "Duplexes", and then press "Save and apply".

And there we go!  Our Cleveland Doubles will now have two households per building, not just one.



