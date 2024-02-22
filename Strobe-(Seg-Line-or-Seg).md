See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

## Description:

An effect to strobe segment sets in various patterns, while switching between palette colors automatically. You have a lot of options for customizing the strobe cycle, especially for 2D segment sets, and can set the effect to alternate through multiple strobe types. No matter the configuration, the strobe follows a color pattern, taking colors from a palette. You have the option of supplying a specific pattern, or having the effect generate one for you to match a palette. There are also a few options for randomizing the colors. 

The effect is adapted for 2D use with multiple segments. Different strobe modes will draw the strobes across whole segments or segment lines.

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

### Color Options and Strobe Cycle Behavior (controlled with `newColor` setting):

The strobe of each segment will continue for a set number of on/off cycles (ie making the strobe). A full cycle is complete when each of the segments or segment lines has been strobed _at least one time_. A mode is finished when a full strobe cycle in complete. 

How the strobe colors are set, and how long each strobe cycle is depends on the strobeColorMode setting.

For example, for a pattern of 3 colors with a segment set having 5 segments, doing strobe mode 0:

* If `newColor` true, 1 full strobe cycle (5 sets of pulses, one for each segment) will be done with each segment pulsing a new color from the pattern. However if the pattern was length 6, then two full strobe cycles would happen so that all the colors in the pattern showed up.

* If `newColor` is false, then the number of full strobe cycles is the pattern length (number of colors) so that the all the segments are pulsed in each color one time. ie for 5 colors, and mode 0, all the segments will be pulsed in one color before switching to the next. After all the colors have been pulsed, the strobe cycle is over. 
    
    If you have a pattern of multiple colors, and want to multiple strobe modes, but go through all the colors before switching colors
    It's best to have a single color palette and pattern, and switch the colors depending on totalCycles.

randModes (default 0):
Sets how colors are chosen from the palette
    0: Colors will be chosen from the palette in order (not random).
    1: Colors will be chosen completely at random (not using the palette).
    2: Colors will be chosen randomly from the pattern, same color will not be chosen in a row.

!!The number of cycles is full dependent on the pattern length, even if colors are chosen at random

See the code of setCycleCountMax() to work out how many strobe cycles will happen based on your pattern
cycleCountMax is the value you want.

After a strobe cycle is finished there is a user configurable pause time between cycles
after which, the next mode will start.

Pausing:
    We pause for a set time (ms) after each full strobe cycle (or after every set of pulses of pauseEvery is set)

Backgrounds:
    By default the background is filled in after the end of every pulse set and during a pause
    Both these can be disabled with the fillBg and fillBGOnPause flags respectively
    This causes the last pulse color to persist after the pulse set is done
    which can be used for some neat effects, like a sci-fi charging cycle "filling up" segments one at a time

This effect is fully compatible with color modes, and the bgColor is a pointer, so you can bind it
to an external color variable (see segDrawUtils::setPixelColor)

There are quite a lot of extra configuration options to help make more dynamic strobes


These are allocated dynamically, so, to avoid memory fragmentation, when you create the effect, you should set `numTwinkles` to the maximum value you expect to use. See [Memory Management](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced#managing-dynamic-memory-and-fragmentation) for more details. 

Warning, this effect uses dynamic memory allocation related to <<X>>. If you plan changing <<X>> during runtime you should set its length to the maximum expected value when you create the effect. This helps prevent memory fragmentation while ensuring that you have enough memory to run the effect. You can read more about memory management [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced#managing-dynamic-memory-and-fragmentation). Also note that if you create this effect without a pattern (ie using your palette as the pattern), a pattern will be created dynamically. This is also true if you call `setPaletteAsPattern()` later.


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