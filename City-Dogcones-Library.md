# City Dogcones Library
## Overview
The City Dogcones (`city_dogcones`) library provides a recreation of the dogcones from the cyber city as an event that can be placed inside of a map in Kristal.

![image](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/615d6ef8-a2dd-48f2-befc-b06d9b688574)
> (An example of the `dogconegroup` event placed inside of a Kristal map.)

## Using the `dogconegroup` event
The `dogconegroup` event can be placed inside of maps by naming an object `dogconegroup`. The event object should always be a rectangle of 40 pixels (1 tile) in height and can be any width that is a multiple of 40. (i.e. exactly 1, 2, 3, ... tiles).
> Tip: Use the "Snap to Grid/Fine Grid" options inside of Tiled (View > Snapping) when creating this event to always line up exactly with tiles.

### Custom Properties:
The following properties can be added to `dogconegroup` objects in Tiled:
* `transition_speed` (integer) - The number of frames that will be spent transitioning between states (at 30fps). Defaults to `20`.
* `cone_origin` (string) - The side from which the cones will originate. Must be either left or right, defaulting to `left`.
* `flag` (string) - The name of a flag that is checked on room load to determine the state of the dogcones. Defaults to `nil`, which does not check a flag.
* `invert_flag` (boolean) - Use to invert the flag check, e.g. if the flag defined in `flag` is `false`, the cones will be active rather than inactive.
* `default_state` (boolean) - The state that the dogcones will be in the first time they are loaded, if `flag` is not set. Defaults to `false`.

### Controlling cones within code
While the `dogconegroup` event can be controlled by setting custom properties (see above), it also has a function that allows it to be controlled through code; this function is the `DogConeGroup:setConesState(state, options)` function. State changes made by this function will be remembered by the dogcones and hence leaving and returning to the room will preserve their state, except when the property `flag` is set, as it takes priority. This example shows a script file that activates a set of dogcones when walked into by using the `setConesState()` function:
```lua
return function(script, character)
    local dogconegroup = Game.world:getEvent("dogconegroup")
    dogconegroup:setConesState(true)
end
```
The example above shows the usage of the function with only the argument `true` passed as the `state`, however there is also a second parameter, `options`; The options parameter takes in a table that may define values for any of the keys `instant`, `frames`, and `origin`:
* `instant` (boolean) - If true, the dogcones will not animate their transition and instead will immediately snap to their new position.
* `frames` (integer) - The number of frames it will take for the dogcones to shift to their new position. When not set, the default value defined by the `frames` property on the event is used.
* `origin` (string) - The side from which the cones both appear from and disappear to. When not set, the default value defined by the `cone_origin` property on the event is used.
This is an example of the options table in use, to deactivate a dogconegroup and make it disappear to the right side over 60 frames (2 seconds):
```lua
return function(script, character)
    local dogconegroup = Game.world:getEvent("dogconegroup")
    dogconegroup:setConesState(false, {frames = 60, origin = "right"}) 
end
```
In addition to this, the first argument into `setConesState()` can also be a string value of `"on"`, `"off"`, `"active"`, or `"inactive"`, which will then be converted to their appropriate boolean equivalents. (There are no extra benefits to using a string value versus a boolean value or vice versa.)


