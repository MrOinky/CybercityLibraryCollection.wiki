# City Carbridges Library

## Overview
The City Carbridges (`city_carbridges`) library is a library that provides a recreation of the small overhanging bridges in DELTARUNE's cyber city that have cars walking along them as a world event for Kristal.

![carbridge](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/c03a9830-b9d2-4553-bdc3-02f24cf003ed)
> (An example of a `carbridge` event inside of a map.)

## Using the `carbridge` event
The `carbridge` event can be placed inside of a map as either a Point object, or a Rectangle object, however it is recommended to use a Rectangle object of size 200 pixels by 80 pixels as this is the size the event will actually occupy (and therefore it is easier to visualise the event in the world when designing the map. Additionally, the entire bridge is always drawn, therefore meaning that something must be placed over it to cover up areas of it that shouldn't be visible - this can usually be achieved by using tiles placed on a layer above the objects layer that the bridge is placed on. The below image shows how it should look when set up:

![image](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/3a068f7b-aeb6-42b0-8211-61ba5cf55152)
> (An example setup for a `carbridge` event inside of Tiled. Note that the edges of the object are covered by tiles)

### Custom Properties
The `carbridge` event has a few custom properties which can be adjusted:
- `type` (integer) - An integer that takes the value 0 or 1, determining the behaviour of the bridge. Type `0` = slightly more bunched together cars, always travelling right; Type `1` = slightly more spaced out cars, can travel right or left depending on property value, defaulting to `1`
- `direction` (string) - Either `"right"` or `"left"`, controls the direction the cars move in. Only takes effect if the bridge type is set to `1`, defaults to `"right"`