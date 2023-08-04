# City Lightset Library

## Overview
The `city_lightset` library recreates the many soundwave-like lightsets found across DELTARUNE's cyber city, including some (as far as i am aware) unused modes for the object! 

![lightset_overview](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/850ccb46-ae88-4bab-bf8c-ae124c35746d)
> (An example of a Lightset object when placed in a Kristal map.)

## Using the `city_lightset` event
The `city_lightset` event can be placed inside of maps through the Tiled map editor, using a rectangle object. The height of the object can be any value and will affect the maximum height of the light bars, whilst the width of the object will impact the number of bars drawn, with a new bar being added for each 40 pixels spanned in width, starting at 1 bar at a 1 pixel width. The width of the object also affects the hue of the bars when drawn.

This is a visual comparison of how the object dimensions in Tiled affect the bars being drawn:

![image](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/1a2d6f6e-569e-48d9-8a7f-b9f06bf9cb35)
> (Two lightsets inside of the map editor Tiled. The left bar has a 120 pixel width, whilst the right is smaller, at 88 pixels.)

![lightset_comparison](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/d9ad7265-de3e-4e05-82f5-e0a9071922a6)
> (The same two lightset events inside of Kristal. Note that the bars are drawn in different colors.)

### Directly mirroring a lightset from DELTARUNE
If you have UndertaleModTool, or any other way to see room data for DELTARUNE, and you want to fully copy a room from there into Kristal, you should be aware that the x and y scale of the object is used to determine the number of bars and their height there. This means that, when creating them in Kristal, the scales must be multiplied by their appropriate dimensions of the sprite to get the dimensions of the lightset object. These dimensions you will need are 40 pixels x 40 pixels. Hence, to recreate a lightset of x_scale 2.2 and y_scale 2 in DELTARUNE, you multiply both scales by 40, to get a width of 88, and height of 80 for the lightset object in Kristal.

### The `mode` custom property
Lightset objects have a single custom property, `mode` (integer). The mode should be either `0`, `1`, or `2`, and defaults to 2. Below is a preview of every lightset mode, side by side:

![lightset_mode_0](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/dd33b7c5-9d9b-48f0-9443-cc0508f5f2f8)
![lightset_mode_1](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/5a9772bf-30c5-42d1-b2a7-d9e3c30e4174)
![lightset_mode_2](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/e03eed35-e76d-4f98-bd93-ec9528fe444e)
> (Every mode value - from left to right, mode 0, mode 1, and mode 2.)
