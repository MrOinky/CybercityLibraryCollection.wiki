# Parallax Windows Library
## Overview
The Parallax Windows (`city_parallax_windows`) library provides a recreation of the animated windows found in the cyber city as events that can be placed into Kristal maps.

![parallax_windows](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/3202a9b8-5fa5-4a8c-b6e0-0e8ba1398007)
> (An example of the `parallax_window` object in action inside of Kristal)

## Using the `parallax_window` object
The `parallax_window` event can be used in a Kristal map by placing a point or rectangle object into a map when inside of Tiled, and naming it `parallax_window`. The dimensions of the object do not matter, although for easier visualisation, it may be useful to use an 80x80 rectangle as this is always the size that the window event takes up, starting from the top-left of the object. Note that the event does **NOT** include the window frames - these are seperate sprites that are not provided with the library (you can get these sprites using a tool like UndertaleModTool), any window frame sprites should then be placed on a layer higher than the window object (this can be best accomplished with a Tile Layer and adding the window sprites to an Image Tileset).

![image](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/c56adbfd-1038-4acd-8406-40459544ff46)
> (An example of two `parallax_window` objects inside of Tiled.)

### Custom Properties:
The following properties can be added to `parallax_window` objects in Tiled:
- `inverted` (boolean) - If true, this inverts the window colors, defaulting to false.
- `color` (string) - A hexadecimal value, excluding the "#" at the start, that represents a color to override the standard background with, or nil to use the default, defaulting to nil.

## Library Configuration
Rather than using the `color` property to modify the colors for single events, it is also possible to use the library configuration to change the window colors globally. The config options to use are:
- `windowBackgroundInverted` (string) - A hexadecimal value, excluding the "#" at the start, that represents the color of the inverted background, defaulting to `da5aff` (purple)
- `windowBackground` (string) - A hexadecimal value, excluding the "#" at the start, that represents the color of the normal background, defaulting to `ffff00` (yellow) 