See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

## Description:

An effect to strobe segment sets in various patterns, while switching between palette colors automatically. You have a lot of options for customizing the strobe cycle, especially for 2D segment sets, and can set the effect to alternate through multiple strobe types. No matter the configuration, the strobe follows a color pattern, taking colors from a palette. You have the option of supplying a specific pattern, or having the effect generate one for you to match a palette. There are also a few options for randomizing the colors. 

The effect is adapted for 2D use with multiple segments. Different strobe modes will draw the strobes across whole segments or segment lines.

There's quite a lengthy set of notes on effect settings below, but it may be easier to understand just by trying the differed strobe and strobe color modes out.

Supports [color modes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) for both the main and background colors.

For a more specific, bu slightly easier to use strobe effect, see [Police Strobe](https://github.com/AlbertGBarber/PixelSpork/wiki/Police-Strobe-(Seg-Line-or-Seg)).

## Inputs Guide & Notes:

### Strobe Modes:
Strobe modes control how strobes are drawn. You can have multiple modes active at once, they will be drawn one after another. 
* 0 -- Strobe each segment in the set one at a time, the direction can be set, and can be set to reverse after each cycle.
* 1 -- Strobe every other segment, alternating with each cycle.
* 2 -- Strobe each segment line one at a time, the direction can be set, and can be set to reverse after each cycle.
* 3 -- Strobe every other segment line, alternating with each cycle.
* 4 -- Strobe all segments at once.

You can configure any combination of the modes to fire one after another. Each mode is controlled by a specific boolean setting (`segEach`, `segDual`, etc, see Constructor Inputs below). If the mode's boolean is true, the mode will be used. Each active mode will trigger after the previous mode has finished (with a pause in between). The effect will loop, so once the last mode has finished, the effect will start again with the first mode. You can change which modes appear on the fly by changing the mode flags.

### Color Options and Strobe Cycle Behavior:

The strobe of each segment will continue for a set number of on/off cycle/pulses (ie creating the strobe). How the strobe colors are set, and how long each strobe cycle is depends on the `strobeColorMode` setting. **A full cycle is complete when each of the segments or segment lines has been strobed _at least one time_, while an individual strobe is one set of pulses only.** The number of full cycles before a strobe mode is finished depends on the `strobeColorMode`.

#### `strobeColorMode`:
I'll describe each of the strobe color modes below, and give an example. For all the examples, suppose we have a pattern of 3 colors with a segment set having 5 segments, and we want to use strobe mode 0. 

You can change the `strobeColorMode` during runtime using `setStrobeColorMode()`.

* 0 -- Each set of pulses will be a different color, with the strobe mode looping until all colors have been done. For the example above, 1 full strobe cycle (5 sets of pulses, one for each segment) will be done with each segment pulsing a new color from the pattern. Because the pattern is only 3 colors long, each segment is only strob'd once. However if the pattern was length 6, then two full strobe cycles would occur, so that all the colors in the pattern were used.

* 1 -- The strobe goes through a full cycle for each pattern color. In other words the number of full strobe cycles is the pattern length, so that the all the segments are pulsed in each color one time. For the example above, the segments will be go through 3 full cycles, with the segments pulsing one color at a time. 
    
* 2 -- The strobe will do exactly 1 full cycle using 1 color from the pattern. For the example above, the segments will be pulsed in 1 color for only 1 full cycle, like a slice of color mode 1. This mode is most useful when using multiple strobe modes, so each will use a different color from the pattern.

#### `randMode`'s (uint8_t) (default 0):
Sets how colors are chosen from the pattern:
* 0 -- Colors will be chosen from the pattern in order (not random).
* 1 -- Colors will be chosen completely at random (not using the pattern or palette).
* 2 -- Colors will be chosen randomly from the pattern, same color will not be chosen in a row.
* 3 -- Colors will be chosen randomly from the pattern, allowing repeats.

Note that the number of full cycles is dependent on the pattern length, even if colors are chosen at random, see `strobeColorMode` above.

You can also check `setCycleCountMax()` in the code to determine how many strobe cycles there will based on your pattern, strobe mode, and strobe color mode.

### Strobe Mode directions and Some Quirks:

Strobe modes 0 and 2 have a configurable direction (`direct`, default true), and can be set to `alternate` with each full strobe cycle. If `direct` is true, the strobe pulses will move from the first segment or segment line to the last, the opposite if `direct` is false. Note that these two modes share the same settings, so if you use both modes together, with alternate on, they will cancel each other out. Coding to fix this is a bit of a pain (you need separate settings for both modes), but you can circumvent it manually by toggling `direct` whenever the `pulseMode` changes (see Reference Vars below).

Strobe modes 1 and 3 use an internal flag, `firstHalf`, to track what half of the segment set is being pulsed. To make coding easier, this flag is toggled whenever a new pulse cycle starts. However, this can cause a flip-flop of the initial half to be pulsed depending on if you are using multiple pulse modes, the number of strobe/full cycles is uneven, etc. In other words, one full cycle may start with pulsing the first half of the segment set, while the next will start with the other half. Overall, I don't think it's that noticeable/important, so I'm not going to fix it.

### Pausing:

The effect can be set to pause for a set time (`pauseTime`) between full strobe cycles or individual strobes, controlled by `pauseEvery`.

* If `pauseEvery` is true, the effect will pause after each individual strobe cycle. For example, if our full strobe cycle consists of 3 individual strobes, one for each segment in set, the effect will pause after each strobe. 

* If `pauseEvery` is false (default), the effect will pause after each full strobe cycle. 

### Background Color Setting: 
By default the background is filled after the end of every strobe cycle, and during a pause, to clear the final strobe pulse. You can control this behavior with the `fillBg` and `fillBGOnPause` flags respectively (both default true). 

* `fillBg` -- If true, the background will be filled after each set of strobe pulses, and at the end of a full strobe cycle.
* `fillBGOnPause` -- If true, the background will be filled whenever the effect pauses (see Pausing above).

Disabling these causes the last pulse color to persist after a strobe is done, which can be used for some neat effects, like a sci-fi charging cycle "filling up" segments one at a time.

Note that the effect always enters a pause, even if the pause time is 0, so if `pauseEvery` is true, `fillBGOnPause` will control the fill after every strobe cycle. 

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
  void setPatternAsPattern(patternPS &inputPattern, uint16_t colorLength, uint16_t spacing);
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