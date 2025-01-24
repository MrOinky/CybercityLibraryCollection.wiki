# City Traffic Library
## Overview
The City Traffic (`city_traffic`) library provides a faithful recreation of the traffic that must be crossed in the Cyber City in DELTARUNE. In addition to the recreated functionality, the library is designed so as to allow for a lot of extra free-form user customisation in the form of mod/library callback functions, as well as including unused/scrapped DELTARUNE content such as sideways traffic. There are a lot of moving parts to setting up a fully-fledged traffic event, but the end product should look something like this in a map editor:

![image](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/ec615c73-a1d0-475e-9b56-dc6b0c57961a)
> (An example of a fully set up traffic event for the library, viewed inside the Tiled map editor.)

This page will cover each of the component events of a traffic area, how they are used, and also the means provided to customise them.

To start, this is a description of how the traffic system works as a whole, which is based on the way it works in DELTARUNE:

Traffic cars are spawned by generator objects, which spawn cars on given intervals, and they may skip over generating a car per a given amount of generations. There are then the traffic switch objects which are responsible for controlling generators, as well as the swinging traffic lights that are found on the roads. Not all switches behave the same - as such there is a variable that specifies what type a switch is, and hence what its behavious should be (i.e. whether it will stop cars, or send them into walking mode). When there are multiple roads to cross in a single room, these objects are assigned group variables which are a single number that, when equal to each other, make an object affect another, so a traffic switch in group 0 will affect generators (and the cars they create) who also have their group set to 0. Additionally, there are two different regions which are integral to traffic areas, the traffic area, which covers the entirety of the road, and markers before all entrances to the road that are used to determine where the player entered from to therefore send them back when they collide with a car on the road.

Another important detail of this library is its usage of mod and library function calls to provide a means of extensibly customising and adding to this library without needing to modify it. The various event objects in this library make calls to `Kristal.callEvent(f, ...)`, passing in themselves and other relevant information, allowing for flexible custom code modifications to behaviour. Callbacks (the functions called by `Kristal.callEvent()`) are defined inside of `mod.lua`, or for any libraries, `lib.lua`, and will look something like this:
```lua
function Mod:onTrafficSwitchInit(switch)
    -- Custom code goes here
end
```
Some callbacks are responsible for returning values - a general, but not blanket rule is that any callback function that begins `before` can return `true` to override the normal behaviour of an object, for example, if a callback `Mod:beforeTrafficCarDraw()` returns `true`, the normal draw code for the car will not be run.

Assume the `before` rule to be true on callbacks below unless otherwise specified.

Additionally, all references to `obj` in the callbacks below refer to the object which called the callback.

With these details out of the way, here is a look into each of the objects, in-detail:

## Using the `traffic_car_generator` event
The `traffic_car_generator` event is responsible for creating cars on the roads. The object can be a point or a rectangle, though a rectangle is recommended as it is easier to visualise positioning that way. In terms of this, an 80x40 pixel rectangle is best, like the ones seen below:

![image](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/2d5d0f37-d484-49e2-ab3e-b581b2689838)
> (An example of three `traffic_car_generator` events placed as 80 pixel wide and 40 pixel tall rectangles inside of the map editor Tiled)

Regardless of shape, the top left of each car will be at the top left of the generator when created. As for DELTARUNE accurate positioning, there are no concrete rules as road sizes and shapes vary, but in the example provided above (8 tile width, 3 lanes), the centre generator is aligned with the road centre, and the left/right generators are each 8 pixels away from the road edge, creating a spacing between the leftmost part of each generator of 112 pixels.

### Custom Properties:
The `traffic_car_generator` has the following properties available:
* `gen_rate` (integer) - The interval at which cars are spawned (in frames, at 30fps), defaults to `30`
* `gen_speed` (integer) - The speed at which cars spawned will move (in pixels per frame, at 30fps), defaults to `20`
* `skip_every` (integer) - The interval at which car creation will be skipped, or 0 to never skip, defaulting to `0`
* `prepopulate` (boolean) - If true, cars will be generated on-road when entering the room, defaulting to `true`
* `walking` (boolean) - Whether cars spawned by the generator are walking, defaulting to `false`
* `always_walking` (boolean) - Whether cars spawned by this generator will always be walking, defaulting to `false`
* `walkdir` (string) - The direction cars created by this generator will walk in. Supports "down", as well as the unused "left" and "right" directions from DELTARUNE.
* `car_sprite` (string) - The sprite to use for cars, starting at `world/events/traffic`. Provided in the library are `traffic_car`, `traffic_car_blue`, and `traffic_car_yellow`. Defaults to `traffic_car`
> Note: Sprite dimensions not equal to the standard traffic car are not recommended. For custom sprite dimensions, you will need to manually alter sprite positioning, as well as the object hitbox and size of the `traffic_car` to fit your sprites.
* `group` (integer) - The group which this generator is part of. Defaults to `0`

### Callback Functions:
* `onTrafficCarGeneratorInit(obj)` - Called when this object initializes
* `beforeTrafficCarGeneratorUpdate(obj)` - Called before the object updates
* `onTrafficCarGeneratorUpdate(obj)` - Called after the object has updated
* `beforeTrafficCarGeneratorMakeCar(obj)` - Called before the object generates a car
* `onTrafficCarGeneratorMakeCar(obj, car: traffic_car)` - Called when the object generates a car. `car` - The `traffic_car` that was generated.

## Customising the `traffic_car` event
The `traffic_car` event is not involved in setting up traffic regions directly as it is created through generators and as such is not to be placed on the map directly, however it still has a number of important callbacks that may be used.

### Callback Functions:
* `onTrafficCarInit(obj)` - Called when this object initializes
* `beforeTrafficCarUpdate(obj)` - Called before this object updates
* `onTrafficCarUpdate(obj)` - Called when this object has updated
* `onTrafficCollision(obj)` - Called when the player collides with this object. **This function may return `true` to stop normal collision behaviour.**
* `beforeTrafficCarDraw(obj)` - Called before this object draws itself.
* `onTrafficCarDraw(obj)` - Called when this object has drawn itself.
* `onTrafficCarDirectionChange(obj, old, new)` - Called when the traffic car changes direction. `old` and `new` are the old and new directions of the car respectively.

## Using the `traffic_switch` event
The `traffic_switch` event is the event that provides control to the traffic cars on the road. It can be placed as a point or rectangle, with its topleft being at the topleft of the object. However, for the convenience of placement, using a rectangle is better - the exact dimensions of 40x102 match up to the actual size of the switch, and will make it better to position. Additionally, the switches in DELTARUNE do not have their bases aligned directly with tile and rather are a few (about 2) pixels above the tile. The traffic switch inside of tiled will end up looking something like this:

![image](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/a31d69b3-25de-4ff2-b8ab-4cca76ddad0d)
> (An example of a `traffic_switch` event placed in a map, inside the map editor Tiled.)

### Custom Properties:
* `group` (integer) - The group this switch is part of (and will control), defaulting to `0`
* `type` (integer) - A value that is used to determine the switch behaviour. `0` is used for standard car-stopping, `1` is used for car walk-mode, functionality for more types can be added through custom callbacks by accessing the `type` variable through them. Defaults to `0`
* `default_time` (number) - The number of seconds that the switch effect will last, defaulting to `5`
> Note: values above 9 will only display as 9 on the switch number display

### Callback Functions:
* `onTrafficSwitchInit(obj)` - Called when this object initializes
* `beforeTrafficSwitchUpdate(obj)` - Called before this object updates
* `onTrafficSwitchUpdate(obj)` - Called when this object has updated
* `beforeTrafficSwitchDeactivate(obj, reason)` - Called before the traffic switch de-activates. `reason` (string) - why the switch de-activated (can be `fromOther`, `fromInteract`, or `timerExpire`)
* `onTrafficSwitchDeactivate(obj, reason)` - Called when the traffic switch de-activates. (`reason` will be in the same form as above)
* `beforeTrafficSwitchInteract(obj)` - Called before interact code is run on this object
* `onTrafficSwitchInteract(obj)` - Called when interact code is run on this object
* `beforeTrafficSwitchDraw(obj)` - Called before this object is drawn
* `onTrafficSwitchDraw(obj)` - Called when this object has been drawn
* `getTrafficSwitchColor(obj, color)` - Should return the color the display of the traffic switch should be. `color` - The current color that will be used for drawing. Returns a value in the form of a string equating to a table in `COLORS` or an `rgb`/`rgba` color value table
* `getTrafficSwitchSymbol(obj)` - Returns the sprite index to use for the traffic switch's lower display. Defaults to the type value + 1. (New sprites can be added in `world/events/traffic`, followed by naming a sprite `trafficswitch_symbol_index`, replacing `index` with a number (values `1` through `3` are taken by the library)

### Extra Notes:
Using custom callbacks, it is possible to change the object behaviours by modifying certain variables. The following is a list of potentially important variables for use in custom callbacks on the traffic switch event:
* `obj.group` (integer) - The group the switch is in
* `obj.type` (integer) - The type of switch this is (`0` - default start/stop, `1` - walk mode), reference this across custom code to create new types of switch.
* `obj._active` (boolean) - Whether the switch is currently active (i.e. it's effects are working and timer is counting down)
* `obj.numberdisplay` (boolean) - Whether the timer number should be visible. When set to false on init, the number text is not created.
* `obj.timer` (number) - the number of frames (at 30fps) before the switch deactivates, or, when inactive, the full amount of time remaining.
* `obj.default_time` (number) and `obj.timefactor` (integer) - Multiplied together to get the initial value of `obj.timer`.

## Using the `trafficarea` event
The `trafficarea` event is used to mark all the area that is considered "on road" and hence activate certain effects. It should be a rectangle that covers every road tile, like so:

![image](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/9c23d881-facf-49d7-9e46-0a07c05622c1)
> (An example of a `trafficarea` event placed inside a map, in the map editor Tiled.)

When the player steps on any part of the trafficarea, the library will trigger default DELTARUNE effects including hiding the player party, and sending noelle into her "cowering" mode if she is a present follower. Then, when the player leaves the region, these effects are reversed.

### Custom Properties:
* `noelle_clamp_y` (number) - The y-value at which cowering noelle cannot cross, when specified. (this is usually about 8 pixels above the bottom crossing tile for roads that are a direct crossing, or unset for roads where the player has to move up or down to reach the other exit(s).)

### Callback Functions:
* `onEnterTraffic(obj, follower)` - Called for each follower in the player's party when the player steps into the traffic region. This function may return a value of `true` to stop normal effects on entering traffic from happening here.
* `onExitTraffic(obj, follower)` - Called for each follower in the player's party when the player steps out of the traffic region.

### Extra Notes:
Even though the trafficarea defines only one custom property, it is possible to define extra custom ones i.e. for a custom party member with a different effect on the road as all custom properties defined will be stored in the `obj.properties` table for the traffic area, which can then be accessed within its callbacks.

## Using the `traffic_marker` event
The `traffic_marker` event (Important: this is an **event** object that is on the **objects** layer, even though it has "marker" in its name.) is used to track player movement and determine where to return them to when they get struck by a traffic car. The event should always be placed on every entrance to the road as a rectangle object, like so:

![image](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/5e3b5246-ea07-42e4-83a4-a6e197d52588)
> (An example of a traffic region set up in a map, with a `traffic_marker` object on the left and right entrances to the road, in the map editor Tiled.)

The player's most recently stepped on marker is what will be used to determine where they are sent back to. By default, 10 pixels above the bottom-middle of the marker is the position used, however custom properties can be set to modify this position.

### Custom Properties:
* `marker` (string) - The name of a position marker that marks the point the player will be sent to.
* `target_x` (number) - The x-value that the player will be sent to.
* `target_y` (number) - The y-value that the player will be sent to.
> Priority order: `marker` -> `target_x` and/or `target_y` -> object default position

## Using the `traffic_light` event
The `traffic_light` event is the normal swinging traffic light found over road crossings. The event can be placed as either a point or a rectangle, though a rectangle of size 40 pixels by 80 pixels may help with visualising placement. The lights should be on an object layer ABOVE other objects, and should be offset 18 pixels into a tile on the y-axis (x-axis positioning varies across DELTARUNE). Note that the bar they hang on is part of the standard city tileset. When placed they should end up something like below when:

![image](https://github.com/MrOinky/CybercityLibraryCollection/assets/61294271/f2ee0605-9966-4696-b382-57f255f268d7)
> (An example of three `traffic_light` objects placed into a map, viewed in Tiled. They do not lie directly on the tile grid, and their boxes are a different shade indicating they are on a different object layer.)

## Using the `car_turner` event
The `car_turner` event is a recreation of an unused object from DELTARUNE, `obj_car_turner`. It can change the direction of cars that collide with it. Place it as a rectangle on the map in Tiled and it will rotate cars when their hitbox touches it's own.

### Custom Properties:
* `walkdir` (string) - The direction cars will turn to face when they hit this turner.
* `speedadjust` (boolean) - Whether to use a special speed adjusting formula based on player distance when this car is turned. Defaults to `false` (unused mechanic from DELTARUNE)

### Custom Properties - Speedadjust Mechanic
The "speedadjust" mechanic is an unused part of traffic cars from DELTARUNE that would slow the car down when it is near the player, activated by car turners. This library implements this mechanic with additional customisation, but turns it off on turners by default.

The unimplemented speedadjust mechanic from DELTARUNE would calculate the speed of the car as the highest value between `(distance between player and car)/16` and `10` if the distance was `200` or less, and otherwise set the car speed to `24`. At the maximum distance where the car is slowed down (200 pixels), the car slows to a speed of `12.5` (about half of it's normal speed). These values will be used as the default if speedadjust is enabled on a turner in this library, however turners have variables that can configure each of these values as well:
* `speedadjust_min` (number) - The minimum value the car can slow down to.
* `speedadjust_max` (number) - The maximum/standard speed of the car when out of the `speedadjust_proximity` range.
* `speedadjust_proximity` (number) - The maximum linear distance between the player and the car for the car to start adjusting its speed.
* `speedadjust_divisor` (number) - The divisor of the distance used to get the car's speed when in speedadjust proximity.
The formula for speed when the car and player are in proximity of each other in this library is therefore as follows:
`math.max(chardist/speedadjust_divisor, speedadjust_min)`

## Using the `car_killer` event
The `car_killer` event destroys cars that touch it. Pretty simple! Place it as a rectangle on the map in Tiled and it will destroy cars when their hitbox touches it's own.

### Custom Properties:
* `explode` (boolean) - If `true`, cars will explode when hitting this.
* `explode_quieter` (boolean) - If `explode` and this are both `true`, the explosion noise will be played at a lower volume.

## Library Configuration
The City Traffic Library also provides some extra configuration options that can be changed inside of a mod's `mod.json`:
* `allowInvalidCarDirection` (boolean) - Whether the game will permit directions other than `"down"`, `"left"`, and `"right"` in `setDirection()` without crashing. Defaults to `false`
* `doNoelleScaredInTraffic` (boolean) - Whether Noelle should attach to the player in fear when crossing traffic, defaulting to `true`
* `fixPlayerSpinning` (boolean) - Whether to restore a piece of seemingly broken DELTARUNE functionality where the player should spin when hit by a car, based on code present in `obj_traffic_car` in DELTARUNE.

