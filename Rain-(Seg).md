See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

## Description:

An effect for producing a random set of falling particles, like rain, or the classic "Matrix" code animation. Drops spawn at the start of each _segment_ in the segment set and "fall down" to the end of the segment. This effect uses particles as the rain drops. See [Particles](https://github.com/AlbertGBarber/PixelSpork/wiki/Particle-Struct-Info), and [Particle Utils page](https://github.com/AlbertGBarber/PixelSpork/wiki/Particle-Utils) for the full details on particles.

There are numerous options for customizing the rain drops, such as trail type, speed, size, etc. You can also configure each drop's properties to be chosen at random from set ranges. There are also more general settings for how often drops spawn, how the background is drawn, and if the drops should blend together if they pass over each other. The drop colors can either be a static color or picked randomly from a palette.

Supports [color modes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) for both the main and background colors.

Note that update rate of the effect is the base speed of the drops.
   
You can change the drop variables (speed, size, the ranges) on the fly. As drops spawn they will use the new values. 

Note that the effect requires an array of particles and a booleans of size `maxNumDrops * numSegs`. These are allocated dynamically, so, to avoid memory fragmentation, when you create the effect, you should set `maxNumDrops` to the maximum value you expect to use. See [Memory Management](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced#managing-dynamic-memory-and-fragmentation) for more details. 

## Inputs Guide:
Most of the effect inputs are focused on customizing the rain particles. The rain drops are spawned and then de-spawned as they move on/off the segments, so you don't have a fixed set of particles to work with. Instead, when a particle spawns, it becomes "active", and its settings are randomized based on the effect's particle settings. These settings correspond to the [particle struct](https://github.com/AlbertGBarber/PixelSpork/wiki/Particle-Struct-Info) settings. For example, the effect's `trailSize` setting corresponds to the particle's `trailSize`, so when a particle spawns, its `trailSize` is set to the effect's `trailSize`. I won't go over these base settings in detail, but I will discuss the randomization options below. 

### Trail Types:
There are various options for the rain drop's trails, set by the `trailType` setting. You can also opt to have the trails chosen at random from a customizable group.

#### `trailType` (uint8_t):
* 0 -- no trails.
* 1 -- One trail facing away from the direction of motion (like a comet).
* 2 -- two trails, coming from both sides of the particle.
* 3 -- One trail facing towards the direction of motion.
* 4 -- Infinite trails that persist after the particle, and are not faded. 

For example, with a trail length of 4, and a body size of 1, the modes will produce:
(The trail head is *, - are the trail, particle is moving to the right ->)
* 0: `     *`
* 1: `----*`
* 2: `----*----`
* 3: `    *----`
* 4: `*****`

#### Randomizing Trail Types:
You can have the rain drops chose a random trail type from a customizable selection. To access this feature set `trailType` to 6 (or use one of the trail customization constructors). There is a flag for each type of trail. Each drop's trail will be picked randomly from the flags set true. If no flags are set, drops will spawn with no trails.

Trail Flags:
* `noTrails` -- Allows drops with no trails.
* `oneTrail` -- Allows drops with one trailing trail.
* `twoTrail` -- Allows drops with two trails.
* `revTrail` -- Allows drops with one reversed trails.
* `infTrail` -- Allows drops with infinite trails.

For example, if `noTrails`, `twoTrail`, `infTrail` are true then drops can spawn with no trails, two trails or infinite trails.

### Randomizing Size Settings:
When a rain drop particle is spawned, it's speed, size, and trail size are set to the effect settings, `rate` (the effect update rate), `size`, and `trailSize`. You can opt to randomize these values for each rain drop by setting the following ranges:

* `speedRange` -- The amount the speed may vary up from the Rate ( ie `rate + random(speedRange)` ) (ms).

* `trailRange` -- The amount the `trailSize` can vary from the base size ( ie `trailSize + random(trailRange)` ).

* sizeRange -- The amount the size can vary from the base size ( ie `size + random(sizeRange)` ).

### Blending:
Due to the way the effect is programmed, particles at the end in the particle set will run "in front"
of those earlier in the set. This means that when two particles pass each other, the later one will be drawn over the earlier one.

You can adjust this behavior by turning on `blend`, which will add particle colors together as they pass by each other. However this does have a few draw backs:
1. Due to the way particle trails are drawn, this forces the background to be re-drawn each update cycle, which may have a performance impact depending on your strip length, update rate, etc.

2. For colored backgrounds, the particles colors are added to the background colors. This will in most cases significantly change the particle colors. For example, blue particles running on a red background will appear purple (blue +  red = purple). While this can be used to create some nice effects, (like ocean-ish of lava-ish looking things), overall I do not recommend using blend for colored backgrounds.

## Example Calls: 
```PHP

```

## Constructor Definitions:
```C++

```
## Constructor Inputs:

* SegmentSetPS* **[segSet]()** -- The Segment Set the effect will draw on. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `segSet` entry for more details.

* palettePS* **[palette]()** (optional, see constructors) -- The set of colors the effect will use. See [palettes](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics). It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect). See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `palette` entry for more details.

* patternPS* **[pattern]()** (optional, see constructors) -- The color pattern the effect will use. See [patterns](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Basics). It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect). See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `pattern` entry for more details.

* uint8_t **[numColors]()** (optional, see constructors) -- The number of randomly chosen colors for the effect. The colors will be placed into the effect's local palette, `paletteTemp` for use.

* CRGB **[color]()** (optional, see constructors) -- A single color for the effect. The color will be placed into the effect's local palette, `paletteTemp` for use.

* CRGB* **[bgColor]()** -- The color used for background pixels. Is a pointer, allowing you to bind it to an external color. By default it's bound the effect's local, `bgColorOrig` color. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `bgColor` entry for more details.

* uint16_t **[Var]()** -- Blah.

* uint16_t* **[rate]()** -- Update rate (ms). Is a pointer, allowing you to bind it to an external variable. By default it's bound the effect's local variable, `rateOrig`. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `rate` entry for more. 

## Other Settings:

* uint8_t **[colorMode]()** (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) use for the effect, also see [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `colorMode` entry for more details.

* uint8_t **[bgColorMode]()** (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) used for the background pixels, also see [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `colorMode` entry for more details.

* CRGB **[bgColorOrig]()** -- The default target of the effect's `bgColor` pointer. Will be set to the passed in `BgColor` from the constructor. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `bgColor` entry for more details.

* CRGB **[rateOrig]()** -- The default target of the effect's `rate` pointer. Will be set to the passed in `Rate` from the constructor. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `rate` entry for more details.

* bool **[fillBg]()** (default false) -- If true, then all pixels will be re-colored with each update(), rather than just drawing those that have changed. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `fillBg` entry for more details.

* uint8_t **[sat]()** and **[val]()** (both default 255) -- HSV saturation and "value" values for rainbow mode. See [Common Vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) "sat and hue" entry for more.

* bool **[showNow]()** (default true) -- Controls if the effect "draws" during each update cycle by calling `FastLED.show()`. Common to all effects. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `showNow` entry for more details.

* type **[var]()** (default 255) -- desc

## Class Functions:

* ```C++
  void someFunction( uint16_t someArg ); 
  ```
  blah

* ```C++
  void setPaletteAsPattern();
  ```
  Sets the effect pattern to match the current effect palette. See [Common Functions](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions#common-functions) for more. 

* ```C++
  void setPatternAsPattern(patternPS &inputPattern, uint8_t colorLength, uint8_t spacing);
  ```
  Takes an input pattern and creates a color pattern from with streamers of `colorLength` and `spacing` background spaces in-between. A short-hand for turning a short pattern into a full pattern for the effect. See [Common Functions](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions#common-functions) for more. 

* ```C++
  void reset();
  ```
  Restarts the effect from its initial state.

* ```C++
  void update();
  ```
  Updates the effect. 

## Reference Vars:

* uint16_t **[numCycles]()** -- Tracks how many full cycles the effect has completed.

* type **[var]()** -- desc

## Flags:

* bool **[var]()** -- desc