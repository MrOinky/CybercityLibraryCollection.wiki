# City Signs Library

## Overview
The City Signs (`city_signs`) library provides recreations of the flickering neon screens and flashing signs found across the cyber city, in the form of events that can be placed inside of maps in Kristal.

![image](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/88cab7a4-b583-413d-b154-a5cf66f73f0c)
> (An example of the `city_screen` (top) and `bg_sign` (bottom) when inside of a map in Kristal.)


## Using the `city_screen` event
The `city_screen` event can be placed inside of maps by naming an object to `city_screen` - If the object is a point, the screen will form with its top-left at that point, or if it is a rectangle, its top-left corner will be at the top-left of that rectangle. By default, the screen will select a random screen sprite to use (from the standard set of screen sprites) every time it is created, unless otherwise specified (see Custom Properties below). 

In addition to the standard sprites, it is possible to add sprites to the random pool from `mod.lua` - if the function `Mod:getScreenSprites()` returns a string or table of strings, they will be added to the random sprite pool:
```lua
-- Excerpt of `mod.lua`:
function Mod:getScreenSprites()
    -- These sprites will be added to the random sprite pool.
    -- "mysprite" and "myothersprite" are sprites that exist inside of `world/events/screen`.
    return {"mysprite", "myothersprite"}
end
```

### Custom Properties:
The following properties can be added to `city_screen` objects in Tiled:
- `sprite` (string) - The name of the sprite for the screen to use, defaulting to `nil`, which will select a random sprite. Sprite paths start at `world/events/screen`.
- `sprite_speed` (number) - The duration, in seconds, between frames of the sprite, defaulting to `1/2`.

## Using the `bg_sign` event
The `bg_sign` event can be placed inside of maps by naming an object `bg_sign`. The `bg_sign` event should always be placed in the world as a rectangle that has a width and height that are multiples of 80 (80 pixels width/height = 2 tiles width/height).
> Tip: Use the "Snap to Grid/Fine Grid" options inside of Tiled (View > Snapping) when creating this event to always line up exactly with tiles.

### Custom Properties:
The following properties can be added to `bg_sign` objects in Tiled:
- `sprite` (string) - The name of the sprite for the sign to use, defaulting to `dog`. Sprite paths start at `world/events/bg_sign/`, and the prefix `cityad_` is expected in the sprite filename i.e. if the sprite property is set as `"dog"`, Kristal will look for the sprite at `world/events/bg_sign/cityad_dog.png`.