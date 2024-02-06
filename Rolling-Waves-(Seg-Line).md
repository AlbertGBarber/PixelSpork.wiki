See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

## Description:

Repeats a set of waves along the segment set according to the input pattern and palette. Each wave is a gradient that shifts towards a set background color. The waves are configured to rise and fall across a set length, `gradLength`. They can be set to only have a rise, fall, or both using "trailMode" (see info below). For waves with both a rise and fall, odd numbered `gradLength`'s work best. A spacing length can be added between the waves.

The effect is adapted to work on segment lines for 2D use. The wave colors are copied along segment lines. 

Supports [color modes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) for both the main and background colors.

There is an alternate, "fast" version of this effect, 
It has a few restrictions, but should run faster than this effect.

## Inputs Guide & Notes:

### Trail Modes:
The waves can be drawn with a lead or trailing tail or both. The `gradLength` sets how long the waves will be. The same `gradLength` will be used for each wave type, so for double waves the wave lengths will be half the `gradLength`.

#### `trailMode` (uint8_t):
* 0 -- One trail facing away from the direction of motion (like a comet).
* 1 -- Two trails, coming from both sides of the particle.
* 2 -- One trail facing towards the direction of motion.

For example, with a `gradLength` of 7, the modes will produce:
(The wave front is *, - are the trail, particle is moving to the right ->)
* 0: `------*`
* 1: `---*---`
* 2: `*------`

### Wave Dimming:

By default, the waves dim quickly in a non-linear fashion. This makes the wave "heads" brighter and standout more compared to the rest of the wave, which, in my opinion, looks better then just using a linear fade. You can control the linearity of the wave fades using the `dimPow` setting. A default of 120 is used in this effect. `dimPow` is borrowed from the particle based effects; you can read the `dimPow` notes in [Particle Utils](https://github.com/AlbertGBarber/PixelSpork/wiki/Particle-Utils#dimpow-int8_t)) for more.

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
