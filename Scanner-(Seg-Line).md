See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

## Description:

This effect creates a customizable set of "scanner" waves. Think like the classic Cylon visor eye. You have a lot of control over what the scanner waves look like, how they bounce, if/when the change colors, etc. It is a cross between the [Particles](https://github.com/AlbertGBarber/PixelSpork/wiki/Particles-(Seg-Line)) and [Larson Scanner](https://github.com/AlbertGBarber/PixelSpork/wiki/Larson-Scanner-(Seg-Line)) effects, being more focused than the former, but more general than the latter. 

The effect is adapted to work on segment lines for 2D use. The scanner wave colors will be copied along segment lines.

Supports [color modes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) for both the main and background colors.

Note that the effect requires an array of CRGB colors and a [particle set](https://github.com/AlbertGBarber/PixelSpork/wiki/Particle-Struct-Info#particle-sets) of length `numWaves`. These are allocated dynamically, so, to avoid memory fragmentation, when you create the effect, you should set `numWaves` to the maximum value you expect to use. See [Memory Management](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced#managing-dynamic-memory-and-fragmentation) for more details. 

## Inputs Guide:
The effect is designed to build a set of scanner waves (particles) for you. This allows you to create classic scanner types, like the Cylon and Kitt scanners, but also gives you access to more complex, custom, scanning patterns. The effect creates a set of evenly spaced waves, all with the same trail, speed, size, etc settings. The effect is unique in that it can cycle through wave colors automatically. Note that the waves use a pattern/palette combo for colors like in other effects.

### Wave Settings: 
* `trailType` -- The trail type of the waves (see Trail Types below).

* `trailSize` -- The length of the trails. Using 0 will turn off the trails for the waves, (must turn them back on manually by setting the `trailType` for all the waves).

* `size` -- The size of the main body of the waves (not the trails) (min value 1).

* `bounce` -- If true, the waves will reverse, "bounce back", at the end of the segment set. If false the waves will wrap back to the start at each segment set end.

### Trail Types:
There are various options for the wave trails, set by the `trailType` setting. You can also opt to have the trails chosen at random from a customizable group.

#### `trailType` (uint8_t):
* 0 -- no trails.
* 1 -- One trail facing away from the direction of motion (like a comet).
* 2 -- two trails, coming from both sides of the wave.
* 3 -- One trail facing towards the direction of motion.
* 4 -- Infinite trails that persist after the wave, and are not faded. 

For example, with a trail length of 4, and a body size of 1, the modes will produce:
(The trail head is *, - are the trail, wave is moving to the right ->)
* 0: `     *`
* 1: `----*`
* 2: `----*----`
* 3: `    *----`
* 4: `*****`
    
## Wave Colors:
* Wave colors are tied to the effect palette and pattern (you can set the palette as the pattern).

* Waves will either alternate colors every time they bounce/wrap, every other time they bounce, or never. (see Color Change Settings below).
        
* Colors can be set to be chosen at random (see `randModes` below).

* When/if waves cross, you can opt to have them blended together, or just overwrite each other. Controlled with the `blend` setting. Blending is not recommended for colored backgrounds. See "blending" entry in [Particles](https://github.com/AlbertGBarber/PixelSpork/wiki/Particles-(Seg-Line)#blending) for more.

### Color Change Settings:
Waves will either alternate colors every time they bounce/wrap, every other time they bounce, or never. This is controlled by the `bounceChange` setting:
* `bounceChange`: 
  * If `bounce` is _true_ and `bounceChange` is:
    * true, the waves will change colors every time they bounce.
    * If false then they will change every other time.
  * If `bounce` is _false_:
    * The waves will change colors every time they wrap to 0. (To lock wave colors use randMode 3).

### `randModes` (default 0):
Sets how wave colors will be chosen when they change.
* 0 -- Colors will be chosen in order from the pattern (not random).
* 1: Colors will be chosen randomly from the pattern.
* 2 -- Colors will be chosen at random from the pattern, but the same color won't be repeated in a row.
* 3 -- New colors will not be chosen, the wave colors will be locked to whatever they currently are.

### Bounce Behavior:
For a wave to bounce, it must reverse its direction once it hits either end of the segment set. However, how/when it bounces is a matter of opinion. 

I have opted for the following:
* The wave only bounces when its main body (not trail) reaches an end point.

* Both the front and rear trails wrap back on themselves as the wave bounces. Ie the head of the trail moves back down the strip, opposite the direction of the wave.

* The rear trail is always drawn last. In practice this means that particles with two trails mimic the classic "Cylon" scanner look, where the front of the trail disappears off the strip (it is actually wrapping back, but is over written by the rear trail, which is drawn after). While for particles with only a rear trail, it naturally fades as like it would for a physical streamer/flame/etc.
    
* For particles with only a front trail the trail also wraps back, but under the wave. This does look a little weird, but there's not a good real world approximation to this kind of wave, so w/e.

* For particles where the body size is larger than one, when a bounce happens, the entire body reverses direction at once. This is not visually noticeable, and makes coding easier. However, it does mean there's no "center" of a wave.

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
  void makeWaveSet( uint16_t numWaves, bool direction, bool alternate, bool makeEndWave );
  ```
  This function both creates and positions a set of waves evenly across the segment set. It is automatically called as part of the constructors, so you only need to call it manually if you want to make/adjust a new wave set.

  * numWaves -- How many scan waves will be created.

  * direction -- The starting direction for the waves (true = forward). The first wave will always use this direction.

  * alternate -- If true, the the wave starting directions will alternate with each wave ie, if direction is true, then the first wave will go forward, the next in reverse, etc

  * makeEndWave -- Sets how the waves are spaced. It is important for setting the starting positions of your waves so that they remain evenly spaced when moving, depending on if they wrap or bounce at each segment end. 

    * If you have a single wave, `makeEndWave` has no effect; the wave always starts at 0.

    * For multiple waves, if `makeEndWave` is true, the waves will be spaced such that one wave starts at the end of the segment set. (Note that if `makeEndWave` is true, you should also set `alternate` true, otherwise the end/start waves will overlap)
   
    * If `makeEndWave` is false, then the waves will be spaced evenly across the segment set, starting from 0.
                        
    * For example, lets say we have 9 LEDs, and want three waves with size 1, no trails:

      start -- -- -- -- -- -- -- -- -- (each -- is an LED).

      If we set `makeEndWave` true, then the initial setup will look like:

      start ** -- -- -- ** -- -- -- ** (each ** is an wave).

      Each wave is evenly spaced, but making sure that one wave starts at the end (doing `numLines / (numWaves - 1)` for spacing).

      If `makeEndWave` is false, then the initial setup will look like:

      start ** -- -- ** -- -- ** -- -- (each ** is an wave).
    
      Evenly spaced (doing `numLines / numWaves` for spacing).
        
  Note that `makeWaveSet()` only sets where the waves start and their directions. 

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